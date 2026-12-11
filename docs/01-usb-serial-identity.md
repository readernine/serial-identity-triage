# 01 同型号串口的身份

## 现象

两颗 CH340，同为 `1a86:7523`。一颗接执行器总线，一颗接传感器板。按 VID/PID 命名 `/dev/act485`、`/dev/sensor`。运行正常一段时间后，全部执行器离线。

## VID/PID 失效原因

导出两颗设备的属性对比：

```bash
for n in /dev/ttyUSB*; do
  echo "== $n"
  udevadm info -q property -n "$n" | grep -E 'ID_PATH|ID_SERIAL|ID_SERIAL_SHORT|ID_VENDOR_ID|ID_MODEL_ID'
done
```

山寨 CH340 常见结果：

| 属性 | 第一颗 | 第二颗 | 可区分 |
| --- | --- | --- | --- |
| `ID_VENDOR_ID` / `ID_MODEL_ID` | `1a86` / `7523` | `1a86` / `7523` | 否 |
| `ID_SERIAL` | `1a86_USB_Serial` | `1a86_USB_Serial` | 否 |
| `ATTRS{serial}` | `0000:00:14.0` | `0000:00:14.0` | 否 |
| `ID_PATH` | `...-usb-0:8:1.0` | `...-usb-0:2:1.0` | 是 |

内核枚举顺序不稳定。暖启动、拔插顺序、供电时序均能改变顺序。两条 VID/PID 规则条件相同。后加载者抢到名字。

程序无报错。打开错口。照常发指令，照常收超时。表面现象为设备离线。实际为接错线。

## 绑定方案

### 首选：唯一序列号

FT232 等正规芯片带唯一 SN：

```udev
SUBSYSTEM=="tty", KERNEL=="ttyUSB*", ENV{ID_SERIAL_SHORT}=="ABCDE1234", \
  SYMLINK+="sensor485", MODE="0666"
```

换 USB 口不漂。CH340 可用厂商工具烧录 SN 后使用此方案。

### 次选：物理路径

无 SN 的设备按物理口绑定：

```udev
SUBSYSTEM=="tty", KERNEL=="ttyUSB*", \
  ENV{ID_VENDOR_ID}=="1a86", ENV{ID_MODEL_ID}=="7523", \
  ENV{ID_PATH}=="pci-0000:00:14.0-usb-0:8:1.0", \
  SYMLINK+="actuator485", MODE="0666"
```

`ENV{ID_PATH}` 由 udev 内置规则生成。含总线、口、hub 级联完整拓扑。`KERNELS=="1-8:1.0"` 在 hub 级联时匹配接口层路径，失配。

### 错误写法

```udev
# 只按 VID/PID：两颗同时匹配，抢名
ATTRS{idVendor}=="1a86", ATTRS{idProduct}=="7523", SYMLINK+="act485"

# hub 级联失效
KERNELS=="1-8:1.0", SYMLINK+="act485"
```

`udevadm trigger --attr-match=idVendor=1a86` 无效。idVendor 在父设备，不在 tty 节点。用 `--sysname-match=ttyUSB1` 或 `udevadm trigger --action=add`。

## 换口即失联是设计结果

按物理口绑定：拔下插到另一口，设备名消失。`open()` 立即失败。故障可见。

名字还在、指向别人：程序照常运行。指令静默发往错误设备。

失败模式须显式。

## 生效与验收

```bash
sudo udevadm control --reload-rules && sudo udevadm trigger --action=add --subsystem-match=tty
ls -l /dev/act485 /dev/sensor485        # 链接指向的 ttyUSBn 要对
```

远程改规则后同步回本地 `deploy/` 源文件。下次部署会覆盖线上规则。

## 插线顺序

曾多次按设备当前插口改 udev 规则。正确顺序：读本地 `deploy/*.rules` 里的物理口约定。把线插回约定口。规则不迁就临时插口。
