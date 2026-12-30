## Pinout

### ESP32-P4 GPIO
| GPIO    | Note |
| ------- | ---- |
| GND     |      |
| 3.3V    |      |
| 5V      |      |
| GPIO1   | Main Light |
| GPIO2   | Fan |
| GPIO3   |      |
| GPIO4   | Steamer |
| GPIO5   | Oven |
| GPIO20  |      |
| GPIO32  | SHT41 Temp-Sensor I²C SCL |
| GPIO33  | SHT41 Temp-Sensor I²C SDA |
| GPIO45  | LED-Strip Data |
| GPIO46  | Door-Sensor |
| GPIO47  |      |




--- 

### ESP32-P4 internal Pins
| GPIO      | Connected to     | Note |
| --------- | ---------------- | ---- |
| GPIO0     | LCD_Reset        | LCD Display Reset |
| GPIO6     | C6_IO2           |      |
| GPIO7     | ES_I2C_SDA       | Onboard I²C Bus; connected to: Mic, CN3 ([No.12](ref-docs\S2877a8f56ddd44ca91f5e6b38be0c90fe.avif)), Camera, Expand-IO |
| GPIO8     | ES_I2C_SCL       | Onboard I²C Bus; connected to: Mic, CN3 ([No.12](ref-docs\S2877a8f56ddd44ca91f5e6b38be0c90fe.avif)), Camera, Expand-IO |
| GPIO9     | CODEC_I2S0_DSDIN | Microphone |
| GPIO10    | CODEC_I2S0_LRCK  | Microphone |
| GPIO11    | PA_CTRL          | Speaker |
| GPIO12    | CODEC_I2S0_SCLK  | Microphone |
| GPIO13    | CODEC_I2S0_MCLK  | Microphone |
| GPIO14-19 |                  | _not documented in schematics_ |
| GPIO21    | TOUCH_INT        | Touchscreen Interrupt |
| GPIO22    | TOUCH_RST        | Touchscreen Reset |
| GPIO23    | LCD_PWM          | Display Backlight (PWM dimmable) |
| GPIO24-25 |                  | _not documented in schematics_ |
| GPIO26    | TX1              | J5 on the device PCB; No.8 on the [overview picture](ref-docs\S2877a8f56ddd44ca91f5e6b38be0c90fe.avif) |
| GPIO27    | RX1              | J5 on the device PCB; No.8 on the [overview picture](ref-docs\S2877a8f56ddd44ca91f5e6b38be0c90fe.avif) |
| GPIO28    | RMII_RXDV        | Ethernet |
| GPIO29    | RMII_RXD0        | Ethernet |
| GPIO30    | RMII_RXD1        | Ethernet |
| GPIO30    | MCD              | Ethernet |
| GPIO34    | RMII_TXD0        | Ethernet |
| GPIO35    | RMII_TXD1        | Ethernet |
| GPIO36    |                  | internal 10k Pullup to 3V3 |
| GPIO37    | UART0_TXD        | CN2 on the device PCB; No.10 on the [overview picture](ref-docs\S2877a8f56ddd44ca91f5e6b38be0c90fe.avif) |
| GPIO38    | UART0_RXD        | CN2 on the device PCB; No.10 on the [overview picture](ref-docs\S2877a8f56ddd44ca91f5e6b38be0c90fe.avif) |
| GPIO39    | SD_DATA0         | TF_Card |
| GPIO40    | SD_DATA1         | TF_Card |
| GPIO41    | SD_DATA2         | TF_Card |
| GPIO42    | SD_DATA3         | TF_Card |
| GPIO43    | SD_CLK           | TF_Card |
| GPIO44    | SD_CMD           | TF_Card |
| GPIO48    | ES7210_SDOUT     | Microphone |
| GPIO49    | RMII_TXEN        | Ethernet |
| GPIO50    | RMII_CLK         | Ethernet |
| GPIO51    | PHY_RSTN         | Ethernet |
| GPIO52    | MDIO             | Ethernet |
| GPIO53    |                  | measures BAT+ |
| GPIO54    | C6_CHIP_PU       |      |