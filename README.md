# FieldLog-06｜六层便携记录仪

一块 78 × 52 mm 的六层板，用 STM32G0B1 记录 8 路低压模拟量、8 路数字状态，以及 CAN 和 RS-485 总线数据。设计上，离线记录写入 microSD，回到电脑旁再从 USB-C 读出。

**当前版本：R04-D7-J9A。** 仓库提供硬件设计和 KiCad 检查报告，不含固件或生产包。这版只做设计验证，不安排样机实测。

[![FieldLog-06 装配渲染](docs/assembly-r03.png)](docs/assembly-r03.png)

*上图是 R03 装配渲染，用来展示板形、接口和 OLED 的位置，不代表当前版本的元件摆放。屏幕内容为示意。*

## 设计文件

| 文件 | 当前版本 |
| --- | --- |
| KiCad 10 | [工程](Hardware/FieldLog-06-S01.kicad_pro) · [原理图](Hardware/FieldLog-06-S01.kicad_sch) · [PCB](Hardware/FieldLog-06-S01.kicad_pcb) |
| 阅读与选料 | [A2 原理图 PDF](docs/schematic-r04-d7-j9.pdf) · [BOM CSV](docs/bom-r04-d7-j9.csv) |
| 检查报告 | [ERC](docs/ERC-r04-d7-j9.json) · [DRC](docs/DRC-r04-d7-j9.json) |
| 旧版图纸 | [R03 原理图 PDF](docs/schematic-r03.pdf) · [R03 顶层走线](docs/pcb-r03.svg) · [R03 3D 渲染](docs/assembly-r03.png) |

## 硬件和接口

| 功能 | 设计方式 |
| --- | --- |
| 模拟输入 | AI0–AI7，0–3.3 V，共地，带 RC 滤波。由同一个 ADC 逐路扫描。 |
| 数字输入 | DI0–DI7，3.3 V 逻辑，板上默认下拉。 |
| CAN / RS-485 | 两路独立接收，不驱动总线；默认不装 120 Ω 终端电阻 R21/R22。 |
| 存储与时钟 | microSD 供电可由主控开关；CR1220 只为 RTC 备份供电。 |
| 操作与调试 | REC 键、PWR / REC 指示灯、4 针 I²C OLED、USB-C、SWD。 |
| 供电 | USB-C 或 J9 输入 5 V，经电源选择器和降压电路生成 3.3 V。 |

## 接线与预期用法

下面按**原理图针号**列出接线，不按照片上的左右位置。模拟、数字输入只接规定范围内的低压共地信号，不能直接接 5 V、24 V PLC 信号或市电。

| 接口 | 针脚 |
| --- | --- |
| J3 / J4 · 模拟输入 | 1–4：AI0–AI3 / AI4–AI7；5：GND |
| J5 / J6 · 数字输入 | 1–4：DI0–DI3 / DI4–DI7；5：GND |
| J7 · CAN | 1：CAN_H；2：CAN_L；3：GND |
| J8 · RS-485 | 1：RS485_A；2：RS485_B；3：GND。接线前核对对端的 A/B 定义。 |
| J9 · 外部供电 | 1：稳压 +5 V；2：GND |
| J10 · OLED（2.54 mm） | 1：GND；2：3V3；3：SCL；4：SDA |
| J11 · SWD | 1：3V3（电平参考）；2：SWDIO；3：SWCLK；4：NRST；5：GND |

CAN 只做旁路监听，不发送 ACK，总线上要有其他正常通信的节点。RS-485 不发送数据，也不提供额外偏置。

固件设计流程是：插卡并校时 → 设置采样率和总线速率 → 按 REC 开始记录 → 停止写卡后通过 USB-C 读出。仓库还没有实现这套固件，插上 USB-C 不会自动出现盘符。

## 这版改了什么

R04-D7-J9A 针对 J9 外部 5 V 入口：给 U12 增加独立的欠压分压网络，调整过压分压，并把 F1 换成 1.1 A 保持电流的自恢复保险丝。[电路改动与阈值计算](docs/j9-input-protection.md)

KiCad 10.0.8 报告中，ERC 违规、DRC 违规、未连接项和原理图/PCB 不一致项均为 0。DRC 没有忽略项；ERC 有 4 项检查未启用，详见上面的 JSON。

在仓库根目录复查：

```sh
kicad-cli sch erc --severity-all --exit-code-violations Hardware/FieldLog-06-S01.kicad_sch
kicad-cli pcb drc --schematic-parity --severity-all --exit-code-violations Hardware/FieldLog-06-S01.kicad_pcb
```

## 来源与授权

绘图流程参考 [kicad-ai-skills](https://github.com/QiGai77/kicad-ai-skills)。器件符号及部分封装来自 KiCad 标准库，所用库素材遵循 [KiCad Libraries 授权](https://www.kicad.org/libraries/license/)。整套硬件未另外指定许可证。
