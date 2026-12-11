---
name: serial-identity-triage
description: Use when several same-model USB-serial adapters (CH340/CP210x/FT232) are attached to one machine and device names keep swapping, or when a RS485/serial bus shows all devices offline after software causes seem exhausted. Trigger words - 串口身份, CH340, 同型号串口, 设备名漂移, udev, ID_PATH, 全部离线, RS485 排查, 总线空, 波特率扫描.
---

# 串口身份鉴别与物理层定位

## 什么时候用

- 机器上有两颗以上同型号 USB 转串口，符号链接指向错设备
- 执行器/传感器"全部离线"，但服务心跳正常、设备名也"存在"
- 换个 USB 口，固定设备名就消失或指错

## 第一步：数设备、看标识

```bash
lsusb | grep -iE '1a86|10c4|0403'   # CH340 / CP210x / FT232
for n in /dev/ttyUSB*; do
  echo "== $n"
  udevadm info -q property -n "$n" | grep -E 'ID_PATH|ID_SERIAL|ID_SERIAL_SHORT|ID_VENDOR_ID|ID_MODEL_ID'
done
```

**判断**：三种标识里哪个是唯一的？
- `ID_SERIAL_SHORT` 非空且互不相同 → 按 SN 绑（最稳，换口不漂）
- SN 为空/重复（常见于山寨 CH340）→ 只能按 `ID_PATH` 绑物理口
- 只有 VID/PID 相同 → 绝不能只用这两个字段绑多台

## 第二步：写 udev 规则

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

**坑**：`KERNELS=="1-8:1.0"` 在 hub 级联时对不上；`udevadm trigger --attr-match=idVendor`
匹配不到 tty（idVendor 在父设备，不在 tty 自身）。用 `ENV{ID_PATH}` + `--subsystem-match=tty`。

**刻意选的失败模式**：按物理口绑意味着换口即失联——这是好事。相比"换个口还活着但指向别人"，
"名字不存在"是立刻可见的故障，程序 `open()` 失败就能发现。

## 第三步：免拆机确认谁是谁

停掉占用串口的服务，抓原始字节看帧头：

```bash
sudo systemctl stop <your-service>
stty -F /dev/ttyUSB1 115200 raw
timeout 2 dd if=/dev/ttyUSB1 bs=1 count=24 2>/dev/null | xxd
```

- 首字节是产品协议帧头 → 对上文档里的帧类型就是它
- 两种波特率都**零字节静默** → 多半是"触发才应答"的设备（声呐/测距仪）

判身份靠**间接线索**：物理口位置、拔掉一台看谁消失、谁应答最小查询帧。
不要靠 tty 编号猜。

## 第四步：全部离线时，先排除软件侧

按顺序确认，每一项都要有证据：

- [ ] 符号链接指向对（`ls -l /dev/xxx`）
- [ ] 串口能打开、无权限问题
- [ ] 帧格式抄自设备文档/驱动源码，不是自己猜的
- [ ] 波特率扫过常见档（9600/19200/38400/57600/115200/230400...）
- [ ] 站号/地址扫过全范围（RS485 Modbus 是 0~247，含广播 0）
- [ ] 半双工方向控制（RTS→DE）时序对，`tcdrain()` 后要留一帧传输延时再切回接收
- [ ] 读超时别盲目加大：N 台 ×(超时+余量) 不能超过一个心跳周期

**关键教训**：探测零应答 ≠ 设备没电。曾把"用错寄存器地址去轮询"误判成"总线没电"，
换了协议帧后才发现设备在。

## 第五步：证明物理层状态（三种独立手段）

```bash
# ① 全站号 + 全波特率轮询：零应答
# ② 纯监听（一个字节都不发）：各波特率各听 6 秒，全静默
# ③ 两端各发 N 帧，现场看 RX/TX 灯：哪颗模块灯闪
```

三者都指向"总线空"，才能下物理层结论。**Modbus 轮询无应答只能证明"没回应"，
分不清是模块死还是总线断**；RX/TX 灯对照能直接判定哪颗转换器还活着。

### RS485 自检的正确做法

- ❌ 单颗模块短接 A/B —— 差分电压归零，必然收不到（TTL 串口短接 TX/RX 那套不适用）
- ✅ 两颗模块 A↔A、B↔B 对接，做自发自收
- ✅ 万用表量发送时 A/B 端子间差分电压（几百 mV~几 V = 模块好，问题在线）

### 一个能解释所有怪象的假设：供电不足

CH340 功耗极低，弱供电下也能被 USB 枚举成功、`/dev/ttyUSBn` 一直在、TTL 侧 TX 灯会闪；
但 MAX485 收发器驱动总线需要大得多的电流，供电不足时**推不出差分信号** → 全站号零应答、
纯监听零字节。换哪个口都一样、两颗模块表现一致。

解法按顺序试：① 转换器直插主板 USB 口（绕开 hub）② 换短而粗的线 ③ 有源 hub
④ 给模块独立 5V 供电。

## 收尾纪律

- 排障工具放**持久化目录**，别放 `/tmp`（重启会清空）
- 遇到"改半天不好使"，先把配置**全部回滚到上次可工作状态**，再逐项加回
- 改 udev 规则前先读项目里 `deploy/` 的约定文件，别照着临时插口改线上配置
