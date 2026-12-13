# Library pins and fresh-machine build

Checked 2026-12-13 on branch `lemonv2` at commit `cc6f3fd`.

## Will the repo build from a fresh download?

Not from a plain download. It does build once you are on `lemonv2` and have supplied the secrets file.

1. **Check out `lemonv2`.** The default branch, `main`, is 118 commits behind (last commit February 2025), with an unpinned platform and a different partition table.
2. **Supply `src/mercator_secrets.c`.** It is gitignored. Copy it from an existing machine and keep a secure backup.
3. **The template needs fixing** if you write the secrets file from `src/mercator_secrets_template.c`:
   - `ping_name_target` is missing its semicolon.
   - `private_mqqt_local_port = ;` has no value.
   - `private_mqqt_local_port_tls` and `private_mqqt_remote_port_tls` are missing.

## Why pin

The platform is pinned (`espressif32 @ 6.5.0`), but many libraries are not, so a new machine gets whatever is current. On the check date:

| Library | Known build | Fresh build |
|---|---|---|
| Adafruit GFX | 1.12.4 | 2.0.1 |
| LovyanGFX | 1.2.7 | 1.3.1 |
| AsyncTCP (indirect dependency) | 3.4.8 | 3.6.1 |
| TinyGPSPlus | `714b7a3` | `702d7fa` (changes distance calculation under 50 m) |
| M5StickC-Plus | `69443ec` | `6e76c86` (removes many old files) |
| navigation-waypoints | `e2269f2` | `a2daf4b` (adds Brighton) |

The unpinned fresh build compiled, but it was not flashed or run on a device.

## Pinned `lib_deps`

These are the versions installed on the existing development laptop. To use them, replace the `lib_deps` block in `platformio.ini`. This has **not** been applied to the repo.

```ini
lib_deps =
	esp32async/AsyncTCP @ 3.4.8
	adafruit/Adafruit BusIO @ 1.17.4
	adafruit/Adafruit GFX Library @ 1.12.4
	adafruit/Adafruit SSD1327 @ 1.0.4
	adafruit/Adafruit SHARP Memory Display @ 1.1.4
	bblanchon/ArduinoJson @ 7.4.2
	lovyan03/LovyanGFX @ 1.2.7
	mlesniew/PicoMQTT @ 1.3.0
	olikraus/U8g2 @ 2.36.12
	unexpectedmaker/UMS3 Helper @ 2.0.0
	https://github.com/scuba-hacker/AsyncElegantOTA#390e5060d76bbf0fb289a190855ebdf30ca29abd
	https://github.com/me-no-dev/ESPAsyncWebServer#ad3741d159f9cfd50c567e81b67f3bef1dc6d89f
	https://github.com/scuba-hacker/M5StickC-Plus#69443ec8bc51b81cc0041425d756143c52d23327
	https://github.com/scuba-hacker/TFT_eSPI#38de99022c5e91c68f17590c79fe247830c3f7c2
	https://github.com/scuba-hacker/Telemetry-Pipeline#45a3388e370b2503bfa73aaff979b7e21a3cce15
	https://github.com/marian-craciunescu/ESP32Ping#357e5f5fc983092442921204b3cdefd89e624fe5
	https://github.com/scuba-hacker/TinyGPSPlus#714b7a3cd2b3f525dc05c44fe979295d04eff50e
	https://github.com/scuba-hacker/WebSerial#2512533ddb549aa84249626e53303b6edfe044fb
	https://github.com/witnessmenow/Universal-Arduino-Telegram-Bot#601a1f45556409cf45781bf2ddfb8a36f5bf8829
	https://github.com/scuba-hacker/navigation-waypoints#e2269f2464a625d6eaa0b9f53909d797db0d4e2f
	https://github.com/scuba-hacker/async-mqtt-client#f15204858a5705a7deb4bf0f2c8d679609f75660
	https://github.com/scuba-hacker/U8g2_for_Adafruit_GFX.git#83b8577133621c35f24928352444a633ca011b26
```

Tested with a clone from GitHub and an initially empty PlatformIO home (PlatformIO Core 6.2.0, macOS), using dummy secrets: all libraries resolved to the versions above and the build succeeded (flash 66.9%, RAM 24.1%). It was not flashed or run on a device.

## Updating a pin

Change the version or commit hash, then rebuild and test on the device. This includes `navigation-waypoints`: new waypoints are only picked up once its hash is updated.
