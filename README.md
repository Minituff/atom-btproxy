# atom-btproxy

ESPHome firmware for an M5Stack Atom Lite used as a Bluetooth proxy for a
bathroom scale. It's ESPHome's official Bluetooth proxy config plus:

- **Status LED.** Steady red means no Wi-Fi, blue means Wi-Fi but no Home
  Assistant, dim green means ready. When a Xiaomi S400 scale wakes up it
  flashes white three times ("reading"). Home Assistant then calls the
  `blink` action with the person's colour once the weigh-in is saved, or red
  if it failed.
- **Self-updates.** The ESPHome version is pinned in
  `.github/workflows/build.yml`. Renovate opens a PR for each new ESPHome
  release once it's 3 days old; the PR gets a test build, and Renovate merges
  it only if that passes (the same for the trusted `actions/*` and
  `esphome/*` build actions; anything else waits for a human). Merging to
  `main` builds and publishes to GitHub Pages. The device checks
  `manifest.json` every 6 hours and a minute after Wi-Fi connects; Home
  Assistant installs it.
- **Nothing on the network can flash it:** no push OTA, no web server, no
  fallback hotspot. Wi-Fi changes and recovery are over USB
  (web.esphome.io → Configure Wi-Fi).

## First flash (USB)
Download `*.factory.bin` from the Pages site (the path is in `manifest.json`)
and flash it at offset `0x0`:

    esptool --chip esp32 --port COMx --baud 115200 write-flash 0x0 <file>.factory.bin

Faster baud rates fail on some Atom Lite units.
