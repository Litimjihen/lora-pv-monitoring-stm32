# LoRa Photovoltaic Monitoring on STM32

Long-range wireless monitoring of a solar installation: a sensor node measures the panel's voltage and current and sends them over LoRa to a receiver node, which forwards them for cloud visualization on ThingSpeak.

*End-of-studies internship project, CIPEM (Tunis), January–June 2023.*

## Architecture

```
 PV panel
    │  voltage / current sensing
    ▼
┌──────────────────────┐   LoRa 433 MHz   ┌──────────────────────┐   UART   ┌────────────┐
│ Transmitter node      │ ───────────────► │ Receiver node         │ ───────► │ ThingSpeak │
│ STM32F407 + SX1278    │                  │ STM32F407 + SX1278    │          │ dashboard  │
│ TIM6 → ADC1 (2 ch)    │                  │ register-level driver │          └────────────┘
└──────────────────────┘                  └──────────────────────┘
```

## Transmitter node (`transmitter/`)

- **Timer-driven acquisition:** TIM6 raises an interrupt every 3 s (16 MHz HSI, prescaler 15999, period 2999)
- **ADC:** each interrupt starts ADC1 in scan mode on 2 channels (PA0, PA1, 12-bit), one for voltage and one for current; conversions are handled in the ADC completion callback
- **LoRa transmission:** the main loop formats the readings (`VOLTAGE=… CURRENT=…`) and sends them through the SX1278
- **Debug output:** readings are also printed over USART2 at 115200 baud

## Receiver node (`receiver/`)

- **Bare-metal SPI:** SPI1 is configured by writing directly to the GPIO and SPI registers instead of the HAL
- **Register-level SX1278 driver:** initialization, RX entry and packet reading (`SX1278_begin1`, `SX1278_LoRaEntryRx1`, `SX1278_LoRaRxPacket1`, `SX1278_read1`) access the radio's registers directly over SPI
- **Output:** each received packet is forwarded over UART at 9600 baud, to be pushed to ThingSpeak (the upload step is not included in this repository)

## Radio configuration

| Parameter | Value |
|---|---|
| Frequency | 433 MHz |
| Spreading factor | SF8 |
| Bandwidth | 20.8 kHz |
| Coding rate | 4/5 |
| TX power | 17 dBm |

## Pinout (both nodes)

| STM32F407 pin | Function |
|---|---|
| PA5 / PA6 / PA7 | SPI1 SCK / MISO / MOSI → SX1278 |
| PA4 | SX1278 NSS (chip select) |
| PB0 | SX1278 DIO0 |
| PB1 | SX1278 RESET |
| PA0 / PA1 | ADC inputs: voltage / current (transmitter only) |
| PA2 / PA3 | USART2 TX / RX |

## Build

- **MCU:** STM32F407VG
- **Tools:** STM32CubeMX + Keil MDK-ARM
- The STM32 HAL and CMSIS drivers are not included. Open the `.ioc` file of each node in STM32CubeMX and generate the project to restore them, then add `Lib/SX1278.c` to the build.

## Possible improvements

- Use DMA for ADC transfers and convert raw ADC values to volts and amps on the node
- Put the transmitter in low-power sleep between measurements to save energy
- Add a node ID and sequence number to each packet to detect losses

## Credits

The SX1278 driver is based on the library by [Wojciech Domski](https://github.com/wdomski/SX1278), itself based on DORJI sample code and [realspinner/SX1278_LoRa](https://github.com/realspinner/SX1278_LoRa).
