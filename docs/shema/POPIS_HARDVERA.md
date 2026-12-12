# Gameboy by petelash – popis hardvera (v0.2)

🇬🇧 [English version](HARDWARE_LIST.md)

Shema spajanja: [shema_spajanja.png](shema_spajanja.png). Pinovi odgovaraju firmwareu v0.2.

Stupac **Stanje**:
- ✅ znači da je dio spojen na prototipu i radi.
- 🟡 znači dogovoreno, ali još nije sastavljeno ni testirano.

## Glavni dijelovi

| # | Dio | Kom. | Napomena | Stanje |
|---|-----|------|----------|--------|
| 1 | **ESP32-S3-DevKitC-1 N16R8** (16 MB flash, 8 MB PSRAM) | 1 | Bez zalemljenih pinova (header). Mora biti N16R8: emulator treba PSRAM, a igre stoje u 12 MB flasha. Njegov USB-C priključak (ugrađeni USB) služi za flashanje, serijski i punjenje. | ✅ |
| 2 | **Ekran ST7789 2,4" IPS 320×240, SPI** | 1 | Pinovi GND VCC SCL SDA RES DC CS BLK, napajanje 3,3 V. Pozadinsko svjetlo ima vlastiti sklop na modulu, BLK ide izravno na GPIO13. | ✅ |
| 3 | **SNES kontroler (klon), pločica SNES-01-V1.2** | 1 | Kontroler se rastavi pa se koristi njegova pločica s gumicama i L/R pločicama. Kabel se odreže, a žice se spajaju na ESP32. | ✅ |
| 4 | **MAX98357A I2S pojačalo** (breakout) | 1 | Pinovi GAIN i SD ostaju nespojeni (9 dB, mono). | ✅ |
| 5 | **Zvučnik 28 mm, 8 Ω, 0,5–1 W** | 1 | | ✅ |
| 6 | **microSD modul, 3,3 V izvedba** | 1 | Neobavezno. Modul ne smije imati 5 V regulator ni pretvarač razina. | ✅ |

## Napajanje (dogovoreno, još nije sastavljeno)

| # | Dio | Kom. | Napomena | Stanje |
|---|-----|------|----------|--------|
| 7 | **Li-Po baterija 103450**, 3,7 V, ~2000 mAh | 1 | 10 × 34 × 50 mm | 🟡 |
| 8 | **TP4056 punjač sa zaštitom DW01** (modul s pinovima IN+/IN−, B+/B−, OUT+/OUT−) | 1 | IN+ se spaja na 5V pin DevKita (VBUS s USB-C), pa se baterija puni kad je USB-C spojen. Struja punjenja do 1 A. | 🟡 |
| 9 | **TPS63020 buck-boost modul, 3,3 V izlaz** | 1 | Daje stabilnih 3,3 V u cijelom rasponu napona baterije (3,0–4,2 V). Ide na 3V3 pin DevKita. | 🟡 |
| 10 | **Klizni prekidač** (npr. SS12D00) | 1 | Prekida OUT+ prema VSYS (uključivanje/isključivanje). | 🟡 |

## Sitni dijelovi

| # | Dio | Kom. | Namjena | Stanje |
|---|-----|------|---------|--------|
| 11 | Otpornik 100 kΩ | 2 | Djelitelj za mjerenje baterije (GPIO8) | 🟡 |
| 12 | Kondenzator 100 nF | 1 | Filtar na ADC ulazu (GPIO8) | 🟡 |
| 13 | Kondenzator 220–470 µF / 10 V (preporuka) | 1 | Na VIN pojačala MAX98357A, protiv pucketanja | 🟡 |
| 14 | Tanke silikonske žice (AWG 26–28), termo bužir | – | Spajanje modula | ✅ |

## Raspored pinova

| ESP32-S3 | Spaja se na | Napomena |
|----------|-------------|----------|
| GPIO12 | Ekran SCL | SPI SCK |
| GPIO11 | Ekran SDA | SPI MOSI |
| GPIO10 | Ekran CS | |
| GPIO9 | Ekran DC | |
| GPIO14 | Ekran RES | |
| GPIO13 | Ekran BLK | pozadinsko svjetlo (PWM) |
| GPIO15 | MAX98357A BCLK | I2S |
| GPIO16 | MAX98357A LRC | I2S |
| GPIO17 | MAX98357A DIN | I2S |
| GPIO1 | SNES CLOCK (plava žica) | |
| GPIO2 | SNES LATCH (žuta žica) | |
| GPIO42 | SNES DATA (crvena žica) | interni pull-up |
| GPIO4 | microSD CS | vlastita SPI sabirnica |
| GPIO5 | microSD MISO | |
| GPIO6 | microSD MOSI | |
| GPIO7 | microSD SCK | |
| GPIO8 | Djelitelj baterije (R1/R2) | ADC1 |
| 5V | TP4056 IN+ | VBUS s USB-C priključka DevKita |
| 3V3 | Izlaz TPS63020; ekran, SNES i microSD VCC | |
| GND | Zajednička masa | |

USB-C priključak na DevKitu koristi GPIO19 (D−) i GPIO20 (D+), pa ta dva pina ostaju slobodna za USB.

Napajanje SNES kontrolera dolazi s 3,3 V (bijela žica), a masa sa GND (smeđa žica). Boje žica na klonu nisu iste kao na originalnom Nintendovom kontroleru: klon ima plavu za CLOCK i žutu za LATCH.

## Otvorena pitanja

- Napajanje (stavke 7–10) još nije sastavljeno. Prototip se sada napaja preko USB-C priključka DevKita.
- Kad je USB-C spojen, a prekidač uključen, 3V3 daju i regulator na DevKitu i TPS63020. To treba provjeriti na prototipu.
- Mjerenje baterije dogovoreno je na GPIO8 (2 × 100 kΩ + 100 nF), ali u firmwareu još nije aktivno. Na ekranu "O uređaju" zato piše "nema baterije".
