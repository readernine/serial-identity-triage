# serial-identity-triage

多台**同型号** USB 转串口设备（CH340、CP210x、FT232）挂在同一台机器上时，怎么分清谁是谁；
以及当总线另一端"全部离线"时，怎么判断问题在协议、配置还是物理接线。

这不是教程，是**两棵诊断树**：
1. **身份树** —— 哪个 tty 是哪台设备？名字为什么会串？
2. **链路树** —— 软件侧全排除后，怎么证明总线是空的、模块是坏的、线是断的？

Field notes from bringing up a multi-serial embedded system. Two decision trees:
which `ttyUSB*` is which device when they share the same chip, and how to prove a
bus is physically dead after software causes are exhausted.

---

## 目录

| 文档 | 症状 | 一句话结论 |
| --- | --- | --- |
| [01 同型号串口的身份](docs/01-usb-serial-identity.md) | 两台同型号芯片，名字互换、执行器"消失" | VID/PID、序列号、KERNELS 都可能相同，只有 ID_PATH 可靠；有 SN 的芯片优先绑 SN |
| [02 免拆机判身份](docs/02-identify-by-frame.md) | 不知道哪个口接了哪台设备，不方便拆线 | 停服务后抓原始字节看帧头 / 看谁应答，比猜 tty 编号可靠 |
| [03 物理层定位](docs/03-physical-layer-triage.md) | 全部离线、协议/波特率/站号扫遍都无应答 | 三种独立手段证"总线空"，RX/TX 灯判活，RS485 不能短接 A/B 自检 |

---

## 最值得先记的五条

1. **同型号芯片的 VID/PID 必然相同，序列号常常为空或重复。** 按 `1a86:7523`
   绑两台 CH340，等于让它们抢同一个符号链接。谁先枚举谁拿到名字，程序就安静地
   打开错误的口。
2. **有唯一序列号的芯片（多数 FT232）优先按 `ID_SERIAL_SHORT` 绑**，换 USB 口也不漂；
   没 SN 的才退而求其次按 `ID_PATH` 绑物理口。
3. **"探测零应答"不等于"设备没电"。** 用错功能码/寄存器去轮询，一样零应答。
   先用设备文档确认真实帧格式，再下"物理层坏了"的结论。
4. **RS485 不能短接 A/B 做回环自检**——短接后差分电压归零，必然收不到。
   自发自收的正解是**两颗模块 A↔A、B↔B 对接**。短接 TX/RX 那套只适用于 TTL 串口。
5. **软件侧全排除后不要继续加改动，回滚到上次已知可工作的状态再逐项加回。**
   一路往上叠新改动，只会让"到底哪一步有效"永远说不清。

---

## 许可

MIT。
