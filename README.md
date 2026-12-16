# platform-espressif32

[Schematik](https://www.schematik.io)'s fork of [platformio/platform-espressif32](https://github.com/platformio/platform-espressif32) for Espressif ESP32 development in PlatformIO, adding board manifests for the **Schematik SSK1 ESP32-S3** and **Schematik Micro** on branch `add-schematik-boards` ([platformio/platform-espressif32#1801](https://github.com/platformio/platform-espressif32/pull/1801)).

## Usage

Install [PlatformIO](https://platformio.org) and point `platformio.ini` at the Schematik boards branch:

```ini
[env:schematik_ssk1_esp32s3]
platform = https://github.com/schematik-engineering/platform-espressif32.git#add-schematik-boards
board = schematik_ssk1_esp32s3
framework = arduino
```

For the Schematik Micro, set `board = schematik_micro`.

Full PlatformIO Espressif 32 documentation: [docs.platformio.org/page/platforms/espressif32.html](https://docs.platformio.org/page/platforms/espressif32.html).

## Links

- [Schematik](https://www.schematik.io)
- [YouTube (@schematik-workshop)](https://www.youtube.com/@schematik-workshop)
- Upstream: [platformio/platform-espressif32](https://github.com/platformio/platform-espressif32)
- License: [LICENSE](LICENSE)
