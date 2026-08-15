# Web Flasher

Browser-based firmware flasher for opsec88 hardware. Flash ESP32 / ESP8266 / RP2040
firmware straight over USB — no CLI, no drivers. Built on
[esptool-js](https://github.com/espressif/esptool-js) (WebSerial).

## Use it
Live site: https://opsec1288.github.io/web-flasher/

1. Open in **Chrome / Edge** (WebSerial required).
2. Pick your device (Parasite ESP8266, DeathStalker ESP32, Black Widow ESP32-C6, or
   DeathStalker Pico 2 W).
3. Choose the `.bin` (or `.uf2` for the Pico).
4. Click **CONNECT & FLASH** → select the USB port → done.

## Note
- CM4 eMMC images (Evil Dark Pi OS) can't be flashed from a browser — use `rpiboot`
  on a Linux host.
- Flashing wipes the device. You do this on hardware you own.

> Built to TEACH, not hurt.
