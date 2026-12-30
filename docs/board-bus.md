# Board bus

The 2x20, 2.54 mm connector that links the stacked boards. **The pinout must be identical on every board.**

| Pin | Signal | Signal | Pin |
|---:|---|---|:---|
| 1 | VBUS | VBUS | 2 |
| 3 | GND | GND | 4 |
| 5 | +3V3 | +3V3 | 6 |
| 7 | 3V3_CAM | 3V3_CAM | 8 |
| 9 | GND | GND | 10 |
| 11 | SDA | SCL | 12 |
| 13 | BAT_TEMP | CAM_EN | 14 |
| 15 | CAM_TX | CAM_RX | 16 |
| 17 | CAM_RST | spare | 18 |
| 19 | GND | spare | 20 |
| 21 | SCK | GND | 22 |
| 23 | MISO | MOSI | 24 |
| 25 | BNO_CS | BNO_INT | 26 |
| 27 | BNO_RST | BNO_WAKE | 28 |
| 29 | RTD_CS | RTD_DRDY | 30 |
| 31 | GND | GND | 32 |
| 33 | keep empty | keep empty | 34 |
| 35 | +3V3 | +3V3 | 36 |
| 37 | GND | GND | 38 |
| 39 | keep empty | keep empty | 40 |

## Signals

| Signal | From | To | Use |
|---|---|---|---|
| VBUS | Brain | Heart | 5 V from the USB-C connector |
| +3V3 | Heart | all | main supply |
| 3V3_CAM | Heart | Eyes | switched camera supply |
| SDA, SCL | shared | shared | I2C, pull-ups on Brain |
| BAT_TEMP | Heart | Brain | battery temperature (analog) |
| CAM_EN | Brain | Heart | turns 3V3_CAM on when high |
| CAM_TX | camera ESP32 | Brain | serial, camera sends |
| CAM_RX | Brain | camera ESP32 | serial, camera receives |
| CAM_RST | Brain | camera ESP32 | reset |
| SCK, MISO, MOSI | shared | shared | SPI between Brain and Eyes |
| BNO_* | Brain / Eyes | Eyes / Brain | BNO086 motion sensor |
| RTD_* | Brain / Eyes | Eyes / Brain | MAX31865 temperature converter |

## Why this order

If a board is stacked turned by 180 degrees, pin `n` meets pin `41 - n`. With this pinout, +3V3 then meets +3V3, GND meets GND, and VBUS and 3V3_CAM meet empty pins. **Pins 33, 34, 39 and 40 must therefore stay unconnected on every board.**
