# RA-08 (ASR6601) PlatformIO Example (Tremo)

This repository is a minimal **PlatformIO project** example for the **Ai-Thinker RA-08-Kit / ASR6601** using:

- **Custom PlatformIO platform:** `platform-asr6601`
- **Custom framework package:** `framework-asr6601`

The goal is that a user only needs this repo (a `platformio.ini` + `src/main.c`) and PlatformIO will download the platform + framework automatically.

## Repositories

- Platform (build + upload integration): https://github.com/djpallax/platform-asr6601
- Framework (vendor/Tremo sources packaged for PlatformIO): https://github.com/djpallax/framework-asr6601

## Upstream / credits

This work is based on Ai-Thinker’s public RA-08 sources and workflow (including the original `tremo_loader.py` flashing approach):

- https://github.com/Ai-Thinker-Open/Ai-Thinker-LoRaWAN-Ra-08

> Note: This is not an official Ai-Thinker project. Use at your own risk.

---

## Requirements

- VS Code + PlatformIO extension **or** PlatformIO Core CLI
- A RA-08-Kit / ASR6601 board connected over USB-UART

### Linux permissions (optional)
On Linux you may need serial permissions (example):
- add your user to the `dialout` group, or run with proper permissions.

---

## Installation

Clone this repo:

```bash
git clone https://github.com/djpallax/ra08kit-platformio-example.git
```
or:
```bash
git clone git@github.com:djpallax/ra08kit-platformio-example.git
```


Open with VS Code, wait for PlatformIO to load and click on Build, or just type:

```bash
cd ra08kit-platformio-example
pio run
```

---

## Upload

1. Edit `platformio.ini` and set your serial port:

* Linux: `/dev/ttyUSBx` or `/dev/ttyACMx`
* Windows: `COMx`

2. Click on Upload, or type in terminal:

```bash
pio run -t upload
```

This uses the UART flashing flow integrated in the custom platform (similar to Ai-Thinker’s `tremo_loader.py` usage).

---

## Serial monitor

```bash
pio device monitor
```

The monitor settings are already configured in `platformio.ini`:

* `monitor_speed = 115200`
* `monitor_rts = 0`
* `monitor_dtr = 0`

---

## Optional build flags

In `platformio.ini`:

* `use_printf = yes`
  Enables optional printf support (if supported by the framework/build scripts).

* `debug_uart = UART0`
  Selects the debug UART.

---

## Troubleshooting

### “UnknownPackageError” / framework not found

* Make sure you are using the latest version of the platform repo.
* Clean PlatformIO caches and retry:

```bash
rm -rf ~/.platformio/platforms/asr6601
rm -rf ~/.platformio/.cache
pio run -v
```

### Upload fails

* Double-check `upload_port`
* Ensure the board is in the correct bootloader/UART flashing mode per the upstream docs (check jumper position and reset the board while IO2 button is pressed, release the button after reset).

---

## License

This example project is provided as-is.
(Upstream vendor code may have different licensing/terms.)

## Links

- "GitHub - Ai-Thinker-Open/Ai-Thinker-LoRaWAN-Ra-08: Ai-Thinker LoRaWAN Module Ra-08(H) Secondary Development Getting Started Guide"

https://github.com/Ai-Thinker-Open/Ai-Thinker-LoRaWAN-Ra-08

- "GitHub - djpallax/platform-asr6601: WIP PlatformIO platform for ASR6601 / Ai-Thinker RA-08-Kit (Tremo SDK), including UART flashing via tremo_loader.py"

https://github.com/djpallax/platform-asr6601

- "GitHub - djpallax/framework-asr6601: ASR6601 (RA-08) Tremo framework files for PlatformIO (WIP)"

https://github.com/djpallax/framework-asr6601
