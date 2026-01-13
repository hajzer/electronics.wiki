# Introduction
Seeed Studio XIAO ESP32C6 is powered by the highly-integrated ESP32-C6 SoC, built on two 32-bit RISC-V processors, with a high-performance (HP) processor with running up to 160 MHz, and a low-power (LP) 32-bit RISC-V processor, which can be clocked up to 20 MHz. There are 512KB SRAM and 4 MB Flash on the chip, allowing for more programming space, and binging more possibilities to the IoT control scenarios.

XIAO ESP32C6 is Matter native thanks to its enhanced wireless connectivity. The wireless stack supports 2.4 GHz WiFi 6, Bluetooth® 5.3, Zigbee, and Thread (802.15.4). As the first XIAO member compatible with Thread, it's a perfect fit for building Matter-compliant projects, thus achieving interoperability in smart-home.

## Specification

| Category                         | Detail                    | **XIAO ESP32C6**                                                                            | XIAO ESP32C3                                                  | XIAO ESP32S3                                                                        |
| -------------------------------- | ------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| Products                         |                           | **XIAO ESP32C6**                                                                            | XIAO ESP32C3                                                  | XIAO ESP32S3                                                                        |
| Processor                        | SoC                       | Espressif ESP32‑C6 SoC                                                                      | Espressif ESP32‑C3 SoC                                        | Espressif ESP32‑S3R8                                                                |
| Processor                        | CPU                       | Two 32‑bit RISC‑V processors; high‑performance up to 160 MHz, low‑power up to 20 MHz        | RISC‑V single‑core 32‑bit, four‑stage pipeline, up to 160 MHz | Xtensa LX7 dual‑core 32‑bit, up to 240 MHz                                          |
| Wireless                         | Wi‑Fi                     | Complete 2.4 GHz **Wi‑Fi 6** subsystem                                                      | Complete 2.4 GHz Wi‑Fi subsystem                              | Complete 2.4 GHz Wi‑Fi subsystem                                                    |
| Wireless                         | BLE                       | Bluetooth 5.0, Bluetooth Mesh                                                               | Bluetooth 5.0, Bluetooth Mesh                                 | Bluetooth 5.0, Bluetooth Mesh                                                       |
| Wireless                         | Other                     | **Zigbee, Thread, IEEE 802.15.4**                                                           | /                                                             | /                                                                                   |
| On‑chip Memory                   |                           | 512 KB SRAM & 4 MB Flash                                                                    | 400 KB SRAM & 4 MB Flash                                      | 8 MB PSRAM & 8 MB Flash                                                             |
| Interface                        | IO                        | 1× UART, 1× LP\_UART, 1× IIC, 1× LP\_IIC, 1× SPI, 11× GPIO (PWM), 7× ADC, 1× SDIO 2.0 Slave | 1× UART, 1× IIC, 1× SPI, 11× GPIO (PWM), 4× ADC               | 1× UART, 1× IIC, 1× IIS, 1× SPI, 11× GPIO (PWM), 9× ADC, 1× User LED, 1× Charge LED |
| Interface                        | Buttons                   | 1× Reset button, 1× Boot button                                                             | 1× Reset button, 1× Boot button                               | 1× Reset button, 1× Boot button                                                     |
| Dimensions                       | Size                      | 21 × 17.8 mm                                                                                | 21 × 17.8 mm                                                  | 21 × 17.8 mm                                                                        |
| Power                            | Input voltage             | Type‑C: 5 V; BAT: 4.2 V                                                                     | Type‑C: 5 V; BAT: 4.2 V                                       | Type‑C: 5 V; BAT: 4.2 V                                                             |
| Power                            | Circuit operating (ready) | USB: 5 V @ 9 mA; BAT: 3.8 V @ 9 mA                                                          | USB: 5 V @ 9 mA; BAT: 3.8 V @ 9 mA                            | Type‑C: 5 V @ 19 mA; BAT: 3.8 V @ 22 mA                                             |
| Power                            | Charging current          | 100 mA                                                                                      | 350 mA                                                        | 100 mA                                                                              |
| Power Consumption (3.8 V supply) | Modem‑sleep               | \~ 30 mA                                                                                    | \~ 24 mA                                                      | \~ 25 mA                                                                            |
| Power Consumption (3.8 V supply) | Light‑sleep               | \~ 2.5 mA                                                                                   | \~ 3 mA                                                       | \~ 2 mA                                                                             |
| Power Consumption (3.8 V supply) | Deep‑sleep                | \~ 15 µA                                                                                    | \~ 44 µA                                                      | \~ 14 µA                                                                            |
| Working Temperature              | Range                     | −40 °C \~ 85 °C                                                                             | −40 °C \~ 85 °C                                               | −40 °C \~ 65 °C                                                                     |

## Features
- **Enhanced Connectivity:** Integrates 2.4 GHz Wi-Fi 6 (802.11ax), Bluetooth 5(LE), and IEEE 802.15.4 radio connectivity, allowing for the application of Thread and Zigbee protocols.
- **Matter Native:** Supports the building of Matter-compliant smart home projects, ensuring interoperability among different smart devices.
- **Security Encrypted on Chip:** Utilizes the ESP32-C6 to provide secure boot, encryption, and Trusted Execution Environment (TEE) features, enhancing the security of smart home projects.
- **Outstanding RF Performance:** Features an on-board antenna with up to 80m BLE/Wi-Fi range and offers an interface for connecting an external UFL antenna, ensuring reliable connectivity.
- **Leveraging Power Consumption:** Offers four working modes, including a deep sleep mode with consumption as low as 15 μA, along with support for lithium battery charge management.
- **Dual RISC-V Processors:** Incorporates two 32-bit RISC-V processors, with the high-performance processor capable of running up to 160 MHz and the low-power processor up to 20 MHz.
- **Classic XIAO Designs:** Maintains the thumb-size form factor of 21 x 17.8mm and single-sided mount design, ideal for space-limited projects like wearable devices.

## Hardware

### XIAO ESP32C6 indication diagram
<img width="800" height="297" alt="image" src="https://github.com/user-attachments/assets/10e88b30-81fe-49de-9d7c-f6921d49f594" />

### XIAO ESP32C6 Pin List
<img width="800" height="645" alt="image" src="https://github.com/user-attachments/assets/03bae384-2a72-42ca-b77b-fb2cdaf8202a" />


***

# Basic info
* [Espressif ESP32-C6](https://www.espressif.com/en/products/socs/esp32-c6)
* [Getting Started with Seeed Studio XIAO ESP32-C6](https://wiki.seeedstudio.com/xiao_esp32c6_getting_started/)
* [Arduino Programming with Seeed Studio XIAO ESP32C6](https://wiki.seeedstudio.com/xiao_pin_multiplexing_esp32c6/)

***

# NuttX
* [Seeed Studio XIAO ESP32C6 with NuttX(RTOS)](https://wiki.seeedstudio.com/xiao_esp32c6_nuttx/)
* [NuttX supported platforms - Seeed Studio XIAO ESP32C6](https://nuttx.apache.org/docs/latest/platforms/risc-v/esp32c6/boards/esp32c6-xiao/index.html)

***







