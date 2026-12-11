# 01 · 同型号串口的身份危机

## 现象

一台机器上挂两颗同型号 USB 转串口（都是 `1a86:7523`，CH340）：一颗接执行器总线，
一颗接传感器解算板。原本按 VID/PID 给它们起固定名（`/dev/act485`、`/dev/sensor`），
一直正常。某天**所有执行器一起"消失"**。

## 为什么 VID/PID 不够

把两颗设备的 udev 属性全打出来对比：

```bash
for n in /dev/ttyUSB*; do
  echo "== $n"
  udevadm info -q property -n "$n" | grep -E 'ID_PATH|ID_SERIAL|ID_SERIAL_SHORT|ID_VENDOR_ID|ID_MODEL_ID'
done
```

山寨 CH340 的典型结果是**三种标识全相同**：

| 属性 | 第一颗 | 第二颗 | 能区分吗 |
| --- | --- | --- | --- |
| `ID_VENDOR_ID` / `ID_MODEL_ID` | `1a86` / `7523` | `1a86` / `7523` | ❌ |
| `ID_SERIAL` | `1a86_USB_Serial` | `1a86_USB_Serial` | ❌ |
| `ATTRS{serial}` | `0000:00:14.0` | `0000:00:14.0` | ❌ |
| `ID_PATH` | `...-usb-0:8:1.0` | `...-usb-0:2:1.0` | ✅ |

内核枚举顺序不保证稳定：一次暖启动、一次拔插顺序变化、一次供电时序差异，
都可能让两颗设备互换名字。而按 VID/PID 写的两条规则条件完全一样，**谁后加载谁抢到名字**。

后果不是报错，而是程序**安静地打开了错误的串口**：照样发指令、照样读超时，只是没人应答。
表面现象是"所有设备离线"，实际是"程序接错了线"。

## 三种绑定方案，按优先级

### 首选：芯片唯一序列号（SN）

FT232 等正规芯片带唯一 SN：

```udev
SUBSYSTEM=="tty", KERNEL=="ttyUSB*", ENV{ID_SERIAL_SHORT}=="ABCDE1234", \
  SYMLINK+="sensor485", MODE="0666"
```

换 USB 口也不漂。CH340 可用厂商工具烧录 SN 后再用此法。

### 次选：物理路径 `ID_PATH`

无 SN 的设备只能绑物理口。注意 `lu`：

```udev
SUBSYSTEM=="tty", KERNEL=="ttyUSB*", \
  ENV{ID_VENDOR_ID}=="1a86", ENV{ID_MODEL_ID}=="7523", \
  ENV{ID_PATH}=="pci-0000:00:14.0-usb-0:8:1.0", \
  SYMLINK+="actuator485", MODE="0666"
```

`ENV{ID_PATH}` 由 udev 内置规则算好，包含完整拓扑（总线-口-hub 级联），比手写
`KERNELS=="1-8:1.0"` 可靠——后者在 hub 级联时匹配到接口层路径，对不上。

### 不要这样写

```udev
# ❌ 只按 VID/PID：两颗同时匹配，抢名
ATTRS{idVendor}=="1a86", ATTRS{idProduct}=="7523", SYMLINK+="act485"

# ❌ KERNELS 写法遇 hub 级联失效
KERNELS=="1-8:1.0", SYMLINK+="act485"
```

另外 `udevadm trigger --attr-match=idVendor=1a86` 也不生效：tty 节点的 idVendor
在父设备上，不在 tty 自身。要用 `--sysname-match=ttyUSB1` 或 `udevadm trigger --action=add`。

## 为什么"换口即失联"是刻意设计的

按物理口绑定意味着：**拔下来插到另一个口，这个设备名就消失**。这是好事。

- 名字不存在 → `open()` 立即失败 → 一眼可见的故障
- 名字还在但指向别人 → 程序照常运行，静默地把命令发到错误设备

**设计原则：失败模式要显式，不要静默。**

## 生效与验收

```bash
sudo udevadm control --reload-rules && sudo udevadm trigger --action=add --subsystem-match=tty
ls -l /dev/act485 /dev/sensor485        # 链接指向的 ttyUSBn 要对
```

改完远程规则后记得**同步回本地 `deploy/` 源文件**，否则下次一键部署会把线上规则覆盖回去。

## 一个反复出现的教训

曾多次照着"设备当前插在哪个口"去改 udev 规则，走了弯路。正确顺序是：
**先读本地 `deploy/*.rules` 里写好的物理口约定，把线插回约定口**，而不是改规则去迁就临时插口。
