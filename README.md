# CNFX Dev DC Driver 1

*2026-04-11 - 2026-04-13*

Dual 5V 1.5A DC motor driver for the cnfx series

## IC List

- STM32F103C8T6 (Main MCU)
- HT7533 (MCU 3v3 LDO)
- SN65HVD230DR (CAN transceiver)
- WS2812B (RGB addressable led)
- TPS259472 (+5V input efuse)
- DRV8837 (Integrated H-Bridge)

## Related repositories

- [Galacs/cnfx-dc-drv](https://github.com/Galacs/cnfx-dc-drv) (firmware for this board)
- [Valrobotik/cnfx-motor-lib](https://github.com/Valrobotik/cnfx-motor-lib) (CNFX motor firmware/library)

## Top preview

![Board top preview](docs/preview_top.png)

## Preview 3d render

![Board 3D preview](docs/preview_iso.png)

![Board bottom preview](docs/preview_bottom.png)

## Pin definitions

```c

#define CAN_TX_PIN PA12
#define CAN_RX_PIN PA11
#define CAN_STATUS_PIN PA15

#define RGB_PIN PB13
#define ILM_PIN PB0
#define BTN_PIN PB12

#define SEL_0_PIN PB5
#define SEL_1_PIN PB6
#define SEL_2_PIN PB7

#define DC_1_SLEEP PA5
#define DC_1_IN1 PA6
#define DC_1_IN2 PA7

#define DC_1_SLEEP PA0
#define DC_1_IN1 PA1
#define DC_1_IN2 PA2
```
