# Meshtastic Firmware — Heltec V2.0 — v2.7.26

Precompiled [Meshtastic](https://meshtastic.org) firmware for the **Heltec WiFi LoRa 32 V2.0** board (PlatformIO env `heltec-v2_0`), built from [meshtastic/firmware](https://github.com/meshtastic/firmware) tag `v2.7.26` (commit `54e0d8d`).

This is an unofficial community build, provided so others don't have to set up a PlatformIO toolchain to flash this version. For official releases, see [meshtastic/firmware releases](https://github.com/meshtastic/firmware/releases).

## Files

| File | Purpose |
|---|---|
| `firmware-heltec-v2_0-2.7.26.54e0d8d.factory.bin` | Full image (bootloader + partitions + app + boot_app0), flash at offset `0x0`. Use this for a first-time flash or full reset. |
| `firmware-heltec-v2_0-2.7.26.54e0d8d.bin` | Application only, flash at offset `0x10000` (e.g. for OTA-style updates where bootloader/partitions are already in place). |
| `bootloader.bin` | Flash at offset `0x1000`. |
| `partitions.bin` | Flash at offset `0x8000`. |
| `littlefs-heltec-v2_0-2.7.26.54e0d8d.bin` | LittleFS filesystem image, flash at offset `0x300000` if you want to reset/preload the filesystem. Optional. |

## Flashing

Requires [esptool](https://github.com/espressif/esptool) (`pip install esptool`).

**Easiest — single factory image (recommended for first flash):**

```sh
esptool.py --chip esp32 --port <YOUR_PORT> --baud 921600 write_flash 0x0 firmware-heltec-v2_0-2.7.26.54e0d8d.factory.bin
```

**Manual — individual images:**

```sh
esptool.py --chip esp32 --port <YOUR_PORT> --baud 921600 write_flash \
  0x1000  bootloader.bin \
  0x8000  partitions.bin \
  0x10000 firmware-heltec-v2_0-2.7.26.54e0d8d.bin
```

Replace `<YOUR_PORT>` with your serial port (e.g. `COM5` on Windows, `/dev/ttyUSB0` on Linux, `/dev/cu.usbserial-XXXX` on macOS).

## Verify

- SHA256 checksums: see `SHA256SUMS.txt`.
- App ELF (with debug symbols) is not included here; rebuild from source at the tag above if you need it.
