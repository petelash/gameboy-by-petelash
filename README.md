# Gameboy by petelash

Ručna konzola s ESP32-S3 koja pokreće originalne GameBoy (DMG) igre.
*A handheld built on the ESP32-S3 that runs original GameBoy (DMG) games.*

> **⚠️ Firmware je još u razvoju (v0.2).**
> Ovdje se objavljuje samo gotov firmware za flashanje; izvorni kod se ne objavljuje.
> [Shema spajanja](#-shema-spajanja--wiring-diagram) je objavljena; STL datoteke kućišta i detaljne upute bit će objavljene nakon završetka projekta.
>
> **⚠️ The firmware is still in development (v0.2).**
> Only the ready-to-flash firmware is published here; the source code is not.
> The [wiring diagram](#-shema-spajanja--wiring-diagram) is published; the enclosure STL files and detailed instructions will be published when the project is finished.

## 🎬 Demo

**▶ [Videi sa zvukom i svi ekrani / Videos with sound and all screens](https://petelash.github.io/gameboy-by-petelash/)**

| Uključivanje / Power on (🔊 [video sa zvukom](https://petelash.github.io/gameboy-by-petelash/)) | WiFi prijenos igara / WiFi game transfer |
|:---:|:---:|
| [<img src="docs/media/ukljucivanje.gif" width="400">](https://petelash.github.io/gameboy-by-petelash/) | [<img src="docs/media/wifi_prijenos_poster.jpg" width="400">](https://petelash.github.io/gameboy-by-petelash/) |

| | | |
|:---:|:---:|:---:|
| <img src="docs/media/konzola_1_popis.png" width="260"><br>Popis igara / Game list | <img src="docs/media/konzola_3_izbornik.png" width="260"><br>Izbornik u igri / In-game menu | <img src="docs/media/konzola_4_pozicije.png" width="260"><br>Pozicije / Save slots |
| <img src="docs/media/konzola_5_postavke.png" width="260"><br>Postavke / Settings | <img src="docs/media/konzola_7_wifi_qr.png" width="260"><br>WiFi: QR kod | <img src="docs/media/konzola_8_wifi_prima.png" width="260"><br>WiFi: primanje igre / receiving |

| Web stranica na mobitelu / Web page on the phone | | | |
|:---:|:---:|:---:|:---:|
| <img src="docs/media/web_1_igre.png" width="190"> | <img src="docs/media/web_2_slanje.png" width="190"> | <img src="docs/media/web_3_spremanja.png" width="190"> | <img src="docs/media/web_4_uredaj.png" width="190"> |

*Ekrani prikazuju sučelje firmwarea; igre na snimkama su besplatne homebrew igre.*
*The screens show the firmware UI; the games shown are free homebrew titles.*

## 🔌 Shema spajanja / Wiring diagram

[<img src="docs/shema/shema_spajanja.png" width="900">](docs/shema/shema_spajanja.png)

Svi moduli rade na 3,3 V. Pinovi odgovaraju firmwareu v0.2. Dio za napajanje (TP4056 + DW01, prekidač, TPS63020, Li-Po 103450) još nije sastavljen ni testiran, a mjerenje baterije (GPIO8) bit će uključeno u sljedećoj verziji firmwarea.
*All modules run at 3.3 V. The pins match firmware v0.2. The power section (TP4056 + DW01, switch, TPS63020, Li-Po 103450) has not been built or tested yet; battery measurement (GPIO8) will be enabled in the next firmware version.*

🇬🇧 [Wiring diagram in English](docs/shema/shema_spajanja_en.png)

📋 **Popis hardvera i raspored pinova:** [hrvatski](docs/shema/POPIS_HARDVERA.md) · **Hardware list and pinout:** [English](docs/shema/HARDWARE_LIST.md)

---

## Što radi (v0.2)

- GameBoy (DMG) emulacija punom brzinom (~59,7 FPS) sa zvukom
- Izbornik na hrvatskom, engleskom i njemačkom, 5 tema izbornika
- Popis igara po abecedi, favoriti, oznaka za igre za 2 igrača
- 3 pozicije za spremanje po igri (sa sličicom), automatsko spremanje igre (.sav)
- Palete boja igre, 3 načina prikaza (cijeli zaslon, pravi omjer, original ×1.5)
- Turbo tipke, ubrzanje ×3, glasnoća i svjetlina tijekom igre
- **WiFi prijenos igara**: uređaj otvori vlastitu WiFi mrežu i web stranicu za dodavanje igara (.gb ili .zip), brisanje, preimenovanje te backup spremanja
- Igre u unutarnjoj memoriji, a po želji i na microSD kartici

## Features (v0.2)

- Full-speed GameBoy (DMG) emulation (~59.7 FPS) with sound
- Menus in Croatian, English and German, 5 menu themes
- Alphabetical game list, favourites, 2-player marking
- 3 save slots per game (with thumbnail), automatic battery saves (.sav)
- Game colour palettes, 3 view modes (full screen, correct ratio, original ×1.5)
- Turbo buttons, ×3 fast-forward, volume and brightness in game
- **WiFi game transfer**: the device opens its own WiFi network and a web page to add games (.gb or .zip), delete, rename and back up saves
- Games stored in internal flash, optionally on a microSD card

## Flashanje / Flashing

Firmware je za **ESP32-S3 sa 16 MB flasha i 8 MB PSRAM-a (N16R8)**. Spoji sklopovlje prema [shemi](#-shema-spajanja--wiring-diagram).
*The firmware is for an **ESP32-S3 with 16 MB flash and 8 MB PSRAM (N16R8)**. Wire the hardware according to the [wiring diagram](#-shema-spajanja--wiring-diagram).*

Preuzmi `gameboy-by-petelash-v0.2_merged.bin` iz [Releases](../../releases) i flashaj ga na adresu `0x0`:
*Download `gameboy-by-petelash-v0.2_merged.bin` from [Releases](../../releases) and flash it at address `0x0`:*

```bash
esptool --chip esp32s3 --port COMx write-flash 0x0 gameboy-by-petelash-v0.2_merged.bin
```

Za nadogradnju bez brisanja igara možeš flashati samo `gameboy-by-petelash-v0.2_app.bin` na `0x10000`.
*To update without erasing your games, you can flash only `gameboy-by-petelash-v0.2_app.bin` at `0x10000`.*

## Igre / Games

Firmware **ne sadrži nikakve igre**. Koristi samo igre koje legalno posjeduješ i dodaj ih preko WiFi prijenosa (Postavke → Prijenos igara).
*The firmware **contains no games**. Use only games you legally own and add them via WiFi transfer (Settings → Game transfer).*

## Pravna napomena / Legal

Ovo je neovisan hobi projekt, nije povezan s Nintendom niti ga Nintendo podržava. Game Boy je zaštitni znak tvrtke Nintendo.
*This is an independent hobby project, not affiliated with or endorsed by Nintendo. Game Boy is a trademark of Nintendo.*

Firmware koristi biblioteke i fontove otvorenog koda; licence su u mapi [`licenses/`](licenses/):
*The firmware uses open-source libraries and fonts; their licences are in the [`licenses/`](licenses/) folder:*

- [Peanut-GB](https://github.com/deltabeard/Peanut-GB) (MIT), emulator
- [minigb_apu](https://github.com/baines/MiniGBS) (MIT), zvuk / sound
- [LovyanGFX](https://github.com/lovyan03/LovyanGFX) (FreeBSD), ekran / display
- [Arduino-ESP32](https://github.com/espressif/arduino-esp32) (LGPL-2.1) i [ESP-IDF](https://github.com/espressif/esp-idf) (Apache-2.0)
- Fontovi / fonts: [Press Start 2P](https://fonts.google.com/specimen/Press+Start+2P) i [Barlow](https://github.com/jpt/barlow) (SIL OFL 1.1)

## Licenca / License

MIT, vidi / see [LICENSE](LICENSE).

---

Autor / Author: **Marinko Vrbanić – petelash**
