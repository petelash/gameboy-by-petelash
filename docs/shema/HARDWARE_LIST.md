# Gameboy by petelash – hardware list (v0.2)

🇭🇷 [Hrvatska verzija](POPIS_HARDVERA.md)

Wiring diagram: [shema_spajanja_en.png](shema_spajanja_en.png). The pins match firmware v0.2.

**Status** column:
- ✅ means the part is wired on the prototype and works.
- 🟡 means agreed, but not yet built or tested.

## Main parts

| # | Part | Qty | Notes | Status |
|---|------|-----|-------|--------|
| 1 | **ESP32-S3-DevKitC-1 N16R8** (16 MB flash, 8 MB PSRAM) | 1 | Without soldered pin headers. Must be N16R8: the emulator needs PSRAM, and games are stored in 12 MB of flash. Its USB-C port (native USB) is used for flashing, serial and charging. | ✅ |
| 2 | **ST7789 2.4" IPS display, 320×240, SPI** | 1 | Pins GND VCC SCL SDA RES DC CS BLK, 3.3 V supply. The module has its own backlight driver, so BLK goes straight to GPIO13. | ✅ |
| 3 | **SNES controller (clone), board SNES-01-V1.2** | 1 | Take the controller apart and use its board with the rubber pads and the L/R boards. Cut the cable and wire it to the ESP32. | ✅ |
| 4 | **MAX98357A I2S amplifier** (breakout) | 1 | Leave GAIN and SD unconnected (9 dB, mono). | ✅ |
| 5 | **Speaker 28 mm, 8 Ω, 0.5–1 W** | 1 | | ✅ |
| 6 | **microSD module, 3.3 V version** | 1 | Optional. The module must not have a 5 V regulator or level shifter. | ✅ |

## Power (agreed, not yet built)

| # | Part | Qty | Notes | Status |
|---|------|-----|-------|--------|
| 7 | **Li-Po battery 103450**, 3.7 V, ~2000 mAh | 1 | 10 × 34 × 50 mm | 🟡 |
| 8 | **TP4056 charger with DW01 protection** (module with IN+/IN−, B+/B−, OUT+/OUT− pins) | 1 | IN+ goes to the DevKit 5V pin (VBUS from USB-C), so the battery charges while USB-C is plugged in. Charge current up to 1 A. | 🟡 |
| 9 | **TPS63020 buck-boost module, 3.3 V output** | 1 | Gives a stable 3.3 V across the whole battery range (3.0–4.2 V). Goes to the DevKit 3V3 pin. | 🟡 |
| 10 | **Slide switch** (e.g. SS12D00) | 1 | Breaks OUT+ to VSYS (power on/off). | 🟡 |

## Small parts

| # | Part | Qty | Purpose | Status |
|---|------|-----|---------|--------|
| 11 | Resistor 100 kΩ | 2 | Battery voltage divider (GPIO8) | 🟡 |
| 12 | Capacitor 100 nF | 1 | Filter on the ADC input (GPIO8) | 🟡 |
| 13 | Capacitor 220–470 µF / 10 V (recommended) | 1 | On the MAX98357A VIN, against pops | 🟡 |
| 14 | Thin silicone wire (AWG 26–28), heat shrink | – | Wiring the modules | ✅ |

## Pinout

| ESP32-S3 | Connects to | Notes |
|----------|-------------|-------|
| GPIO12 | Display SCL | SPI SCK |
| GPIO11 | Display SDA | SPI MOSI |
| GPIO10 | Display CS | |
| GPIO9 | Display DC | |
| GPIO14 | Display RES | |
| GPIO13 | Display BLK | backlight (PWM) |
| GPIO15 | MAX98357A BCLK | I2S |
| GPIO16 | MAX98357A LRC | I2S |
| GPIO17 | MAX98357A DIN | I2S |
| GPIO1 | SNES CLOCK (blue wire) | |
| GPIO2 | SNES LATCH (yellow wire) | |
| GPIO42 | SNES DATA (red wire) | internal pull-up |
| GPIO4 | microSD CS | separate SPI bus |
| GPIO5 | microSD MISO | |
| GPIO6 | microSD MOSI | |
| GPIO7 | microSD SCK | |
| GPIO8 | Battery divider (R1/R2) | ADC1 |
| 5V | TP4056 IN+ | VBUS from the DevKit USB-C port |
| 3V3 | TPS63020 output; display, SNES and microSD VCC | |
| GND | Common ground | |

The DevKit USB-C port uses GPIO19 (D−) and GPIO20 (D+), so those two pins stay reserved for USB.

The SNES controller is powered from 3.3 V (white wire) and GND (brown wire). The wire colours on the clone differ from the original Nintendo controller: the clone uses blue for CLOCK and yellow for LATCH.

## Open items

- The power section (items 7–10) is not built yet. The prototype is currently powered through the DevKit USB-C port.
- With USB-C plugged in and the switch on, both the DevKit regulator and the TPS63020 drive 3V3. This needs to be checked on the prototype.
- Battery measurement is agreed on GPIO8 (2 × 100 kΩ + 100 nF), but it is not active in the firmware yet, so the "About" screen shows "no battery".
