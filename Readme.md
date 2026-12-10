**RDK S600 debug 说明**
# 1. 关于boardid
S600 Board ID 是一个 28-bit 无符号整数，由 ADC0、ADC1、ADC2、ADC4、ADC5、ADC6 六个通道共同决定。
| Board ID 位域 | ADC 通道 | 功能说明 | 可配置性 | 档位范围 |
|---|---|---|---|---|
| [27:24] | ADC0 | 地瓜硬件区分 | 用户不可更改 | 0x0～0x7 |
| [23:20] | ADC1 | 地瓜硬件区分 | 用户不可更改 | 0x0～0x7 |
| [19:16] | ADC2 | 地瓜硬件区分 | 用户不可更改 | 0x0～0x7 |
| [15:12] | ADC4 | Module 底板区分/BOARD_ID4 | 用户可更改 | 0x0～0x6 |
| [11:8] | ADC5 | 底板版本区分/BOARD_ID5 | 用户可更改 | 0x0～0x6 |
| [7:4] | ADC6 | 预留，固定为 0x1/BOARD_ID6 | 用户不可更改 | 0x1 |
| [3:0] | — | 保留位，默认为 0x0 | — | 0x0 |

RDK S600 EVM 的 boardid 是一个28bit 的无符号整形，例如0x5131310，其中 boardid[27:24]对应 ADC0，为0x5；boardid[23:20]对应 ADC1，为0x1；boardid[19:16]对应 ADC2，为0x3；boardid[15:12]对应 ADC4，为0x1；boardid[11:8]对应 ADC5，为0x3；boardid[7:4]对应 ADC6，为0x1；boardid[3:0]默认为0x0

# 2. 关于RDK S600 的MCU 
地瓜机器人将它们划分为 MCU0 和 MCU1 两个逻辑单元，各自承担不同的职责：
- MCU0（管理/系统域）：通常运行闭源的系统固件，负责启动、电源管理、OTA 升级等底层基础功能。它拥有独立的 ICU、RTC、部分 I2C 和 IPC 实例。日常开发中一般不直接修改它。
- MCU1（应用/实时域）：这是用户主要进行开发的核心域。它运行开源的 FreeRTOS 系统，专门用于执行硬实时任务，例如电机 PID 控制环、IMU 数据预处理、CAN 总线通信（如 CAN1-4, CAN10）以及以太网初始化等。

细节请参考：https://sdk.d-robotics.cc/sdk_release/rdk_doc/Advanced_development/mcu_development/basic_information



