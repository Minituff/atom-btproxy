# atom-btproxy

ESPHome firmware for an M5Stack Atom Lite used as a Bluetooth proxy for a
bathroom scale. It's ESPHome's official Bluetooth proxy config plus:

- **Status LED.** Steady red means no Wi-Fi, blue means Wi-Fi but no Home
  Assistant, dim green means ready. Home Assistant can blink it: one cyan
  blink for a weigh-in received, three green for saved, six red for failed.
- **Self-updates.** GitHub Actions builds the config with the newest stable
  ESPHome (after it has been out 3 days) and publishes it to GitHub Pages. The
  device checks `manifest.json` every 6 hours; Home Assistant installs it.
- **Nothing on the network can flash it:** no push OTA, no web server, no
  fallback hotspot. Wi-Fi changes and recovery are over USB
  (web.esphome.io → Configure Wi-Fi).

## First flash (USB)
Download `*.factory.bin` from the Pages site (the path is in `manifest.json`)
and flash it at offset `0x0`:

    esptool --chip esp32 --port COMx --baud 115200 write-flash 0x0 <file>.factory.bin

Faster baud rates fail on some Atom Lite units.
