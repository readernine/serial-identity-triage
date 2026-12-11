---
name: serial-identity-triage
description: Use when several same-model USB-serial adapters (CH340/CP210x/FT232) are attached to one machine and device names keep swapping, or when a RS485/serial bus shows all devices offline after software causes seem exhausted. Trigger words - 串口身份, CH340, 同型号串口, 设备名漂移, udev, ID_PATH, 全部离线, RS485 排查, 总线空, 波特率扫描.
---

# 串口身份鉴别与物理层定位

## 使用条件

- 多台同型号 USB 转串口。符号链接指向错设备。
- 设备全部离线。服务心跳正常。设备名存在。
- 换 USB 口后固定名消失或指错。

## 1. 数设备，看标识

```bash
lsusb | grep -iE '1a86|10c4|0403'   # CH340 / CP210x / FT232
for n in /dev/ttyUSB*; do
  echo "== $n"
  udevadm info -q property -n "$n" | grep -E 'ID_PATH|ID_SERIAL|ID_SERIAL_SHORT|ID_VENDOR_ID|ID_MODEL_ID'
done
```

判断：

- `ID_SERIAL_SHORT` 非空且互不相同。按 SN 绑定。
- SN 空或重复。按 `ID_PATH` 绑定。
- 仅 VID/PID 相同。禁止绑定多台。

## 2. udev 规则

有唯一 SN：

```udev
SUBSYSTEM=="tty", KERNEL=="ttyUSB*", ENV{ID_SERIAL_SHORT}=="ABCDE1234", \
  SYMLINK+="sensor485", MODE="0666"
```

无 SN，按物理口：

```udev
SUBSYSTEM=="tty", KERNEL=="ttyUSB*", \
  ENV{ID_VENDOR_ID}=="1a86", ENV{ID_MODEL_ID}=="7523", \
  ENV{ID_PATH}=="pci-0000:00:14.0-usb-0:1:1.0", \
  SYMLINK+="actuator485", MODE="0666"
```

生效：

```bash
sudo udevadm control --reload-rules
sudo udevadm trigger --action=add --subsystem-match=tty
ls -l /dev/actuator485 /dev/sensor485
```

注意：

- `KERNELS=="1-8:1.0"` 在 hub 级联时失配。
- `udevadm trigger --attr-match=idVendor` 匹配不到 tty。idVendor 在父设备。
- 用 `ENV{ID_PATH}` 加 `--subsystem-match=tty`。

按物理口绑定的预期结果：换口即失联。`open()` 失败是可见故障。名字还在、指向别人是静默故障。前者优先。

## 3. 免拆机确认

```bash
sudo systemctl stop <your-service>
stty -F /dev/ttyUSB1 115200 raw
timeout 2 dd if=/dev/ttyUSB1 bs=1 count=24 2>/dev/null | xxd
```

判读：

- 首字节匹配协议帧头。身份确定。
- 两种波特率零字节。触发才应答的设备。
- 满屏乱码。扫波特率。

身份线索排序：帧头与最小查询帧应答。拔掉一台看 dmesg。物理口拓扑。tty 编号不用。

## 4. 全部离线：先排软件侧

- [ ] 符号链接指向对。`ls -l /dev/xxx`
- [ ] 串口可打开，无权限问题。
- [ ] 帧格式来自设备文档或驱动源码。
- [ ] 扫过常见波特率。9600 至 230400。
- [ ] 扫过全部站号。RS485 Modbus 为 0~247，含广播 0。
- [ ] RTS→DE 时序对。`tcdrain()` 后留一帧传输延时。
- [ ] 读超时合理。N×(超时+余量) < 心跳周期。

零应答不等于没电。用错寄存器地址轮询，得到同样的零应答。

## 5. 证明物理层状态

```bash
# 1. 全站号 + 全波特率轮询：零应答
# 2. 纯监听，不发字节：每档 6 秒，全静默
# 3. 两端各发 N 帧，看 RX/TX 灯：哪颗模块闪
```

前两条证明无回应。第三条判定模块死活。Modbus 无应答分不清模块死与总线断。

RS485 自检：

- 禁止单模块短接 A/B。差分归零。
- 两模块 A↔A、B↔B 对接，自发自收。
- 发送时量 A/B 差分电压。几百 mV 至数 V 为正常。

供电不足假设：

- CH340 功耗低。弱供电下仍可枚举，`ttyUSBn` 存在，TX 灯闪。
- MAX485 驱动总线需更大电流。供电不足时推不出差分信号。
- 现象：全站号零应答，纯监听零字节，换口无效，两模块表现一致。

排除顺序：直插主板 USB 口。换短粗线。用有源 hub。模块独立 5V。

## 收尾

- 排障工具放持久化目录。`/tmp` 重启清空。
- 回滚到上次可用状态。逐项加回。
- 改 udev 前读本地 `deploy/` 约定。按约定插线，不按临时口改规则。
