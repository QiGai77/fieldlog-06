# FieldLog-06 · 六层便携现场记录仪

**8 路低压模拟 · 8 路数字 · CAN / RS-485 只读监听**

一块 78 × 52 mm 的 STM32G0B1 六层板。设计目标是在没有电脑的现场记录信号，再通过 USB-C 取回日志。**这是硬件设计，不是开箱即用的记录仪：固件、样机和台架验证尚未完成。**

![FieldLog-06 R03 装配预览](docs/assembly-r03.png)

*KiCad 装配预览。左侧 Type-C 下方是从板边插拔的 microSD；OLED 和卡座是尺寸示意，屏幕文字不是实机输出。*

> **R04-D7-J9A 工程修订（未实测）**：[J9 改动与验证边界](docs/j9-input-protection.md) · [A2 原理图](docs/schematic-r04-d7-j9.pdf) · [BOM](docs/bom-r04-d7-j9.csv) · [ERC](docs/ERC-r04-d7-j9.json) · [DRC](docs/DRC-r04-d7-j9.json)。下方 R03 图片与报告仅供历史对照。

## 板子能做什么

| 功能 | R03 硬件 |
| --- | --- |
| 模拟输入 | AI0–AI7，0–3.3 V 标称共地输入，RC 滤波；一个 ADC 逐路扫描，并非八路同步采样 |
| 数字输入 | DI0–DI7，3.3 V 逻辑，板上默认下拉 |
| 总线监听 | CAN 与 RS-485 接收通道独立；硬件不驱动总线。默认不装两路 120 Ω 终端 |
| 存储和时钟 | 可控供电的 microSD、板载 RTC；CR1220 只保持时钟 |
| 人机接口 | REC 键、PWR/REC 指示、4 针 I²C OLED、USB-C 和 SWD |
| 供电 | USB-C 5 V 或独立外部 5 V；两路经选择器进入 3.3 V 降压电源 |

## 原理图、PCB 与 3D（R03 历史预览）

| 看什么 | 文件 |
| --- | --- |
| 原理图 | [PDF，可放大](docs/schematic-r03.pdf) · [KiCad 源文件](Hardware/FieldLog-06-S01.kicad_sch) |
| PCB | [顶层走线和器件位置](docs/pcb-r03.svg) · [KiCad 源文件](Hardware/FieldLog-06-S01.kicad_pcb) |
| 装配 3D | [全尺寸 PNG](docs/assembly-r03.png) |
| 物料与验证 | [CSV BOM](docs/bom-r03.csv) · [ERC](docs/ERC.json) · [DRC](docs/DRC.json) |

[![FieldLog-06 R03 原理图缩览](docs/schematic-r03.png)](docs/schematic-r03.pdf)

![FieldLog-06 R03 顶层 PCB](docs/pcb-r03.svg)

## 怎么接、怎么用

### 现在可以做的：接线与样机上电准备

1. **先核对板子版本和装配。** 在 KiCad 10 打开 [工程](Hardware/FieldLog-06-S01.kicad_pro)。按 BOM 和封装核对已装元件、短路、极性；默认不装 R21/R22。不要把本版作为已验证的量产文件。
2. **先单路供电。** J1 接 5 V USB；或者在 J9 接稳压 5 V 和 GND。建议首次上电使用限流电源，确认电源灯和 3.3 V 正常后再接外设。CR1220 不能给整板供电。
3. **接输入与总线。** 先确认被测设备与记录仪可以共地。按下表接线；**不能直接接 5 V/24 V PLC 信号、市电或不同地电位的设备**。接线先断电。
4. **插外设和烧录。** microSD 从左板边插；OLED 插之前先核对引脚顺序。用 J11 的 SWD 接口和合适的调试器烧录自备固件；J11 的 3V3 应作电平参考，不默认拿调试器给板子供电。

| 位号 | 顺序或作用（按原理图针号，别从照片猜左右） |
| --- | --- |
| J3 / J4 | AI0–AI3 / AI4–AI7，各组第 5 脚 GND |
| J5 / J6 | DI0–DI3 / DI4–DI7，各组第 5 脚 GND |
| J7 | 1 CAN_H · 2 CAN_L · 3 GND |
| J8 | 1 RS485_A · 2 RS485_B · 3 GND；设备端 A/B 命名要另核 |
| J9 | 1 外部 +5 V · 2 GND |
| J10 | 1 GND · 2 3V3 · 3 SCL · 4 SDA（2.54 mm） |
| J11 | 1 3V3 · 2 SWDIO · 3 SWCLK · 4 NRST · 5 GND |

**CAN 注意：** 这块板不发送 ACK，旁路监听时现有网络需要其他正常节点。不要把它当作总线的唯一接收节点。RS-485 不向线路发数据，也不额外注入偏置。

### 固件完成后的预期使用流程

插入 microSD，校时，设置采样率和总线速率。按 REC 开始记录；结束时先停止写卡，再拔卡或断电。固件应在 PC 连接后停止写卡，再开放 USB 读出，避免主机和 MCU 同写文件系统。**目前按 REC 不会自动记录，插 USB-C 也不会自动出现盘符。**

## 如何复查

在仓库根目录，使用 KiCad 10：

```sh
kicad-cli sch erc --severity-all --exit-code-violations Hardware/FieldLog-06-S01.kicad_sch
kicad-cli pcb drc --schematic-parity --severity-all --exit-code-violations Hardware/FieldLog-06-S01.kicad_pcb
```

R03 有 168 个过孔，L2 和 L5 作主地参考。在 **KiCad 10.0.8** 和仓库项目规则下，ERC、DRC、未连通、图板差异均为 0。仓库保留原始 JSON，包括未启用的规则。**规则检查通过不等于实物合格。**

打样前仍要处理：USB-C 入口扇出、ADC 参考去耦、板厂阻抗参数、采购封装和外壳插卡净空。打样后要测电源切换、采样精度、总线记录、掉电数据完整性和 USB 读出。未提供固件、不含可直接下单的生产包。

## 来源

硬件设计流程参考 [QiGai77/kicad-ai-skills](https://github.com/QiGai77/kicad-ai-skills)。器件符号和封装来自 KiCad 标准库；工程内的 USB4105 本地封装是其修改版，库素材适用 [KiCad Libraries 授权](https://www.kicad.org/libraries/license/)。本仓库公开可查看；未为整套硬件另外指定授权。
