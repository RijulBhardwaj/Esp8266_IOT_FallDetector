<div align="center">

<table>
<tr>
<td width="170" align="center"><img src="assets/mascot.svg" width="140" alt="Cartoon blue ESP8266 board character with a gold antenna and Wi-Fi arcs, holding a phone showing an alert."></td>
<td>
<h1>ESP8266 IoT Fall Detector</h1>
<b>A low-cost wearable fall detector: an MPU6050 on an ESP8266.</b><br>
<b>It sends a WhatsApp alert through the Whatabot API.</b>
</td>
</tr>
</table>

<p align="center">
<a href="#quickstart"><img src="https://img.shields.io/badge/QUICK_START-RUN_IT-22C55E?style=for-the-badge&labelColor=0D1117" alt="QUICK START: RUN IT"></a>
<img src="https://img.shields.io/badge/BOARD-ESP8266-E7352C?style=for-the-badge&labelColor=0D1117" alt="BOARD: ESP8266">
<img src="https://img.shields.io/badge/SENSOR-MPU6050-2563EB?style=for-the-badge&labelColor=0D1117" alt="SENSOR: MPU6050">
<img src="https://img.shields.io/badge/ALERTS-WHATSAPP-25D366?style=for-the-badge&labelColor=0D1117" alt="ALERTS: WHATSAPP">
<img src="https://img.shields.io/badge/STACK-ARDUINO_C%2B%2B-00979D?style=for-the-badge&labelColor=0D1117" alt="STACK: ARDUINO C++">
</p>
<p align="center">
<img src="https://img.shields.io/badge/ESP8266-E7352C?style=flat&logo=espressif&logoColor=white" alt="ESP8266">
<img src="https://img.shields.io/badge/Arduino-00979D?style=flat&logo=arduino&logoColor=white" alt="Arduino">
<img src="https://img.shields.io/badge/MPU6050-2563EB?style=flat" alt="MPU6050">
<img src="https://img.shields.io/badge/I2C-475569?style=flat" alt="I2C">
<img src="https://img.shields.io/badge/Wi--Fi-0EA5E9?style=flat" alt="Wi-Fi">
<img src="https://img.shields.io/badge/Whatabot_API-25D366?style=flat&logo=whatsapp&logoColor=white" alt="Whatabot API">
</p>
<!-- LIVE_DEMO -->
<p align="center">
<a href="https://github.com/RijulBhardwaj/esp8266_iot_falldetector/actions/workflows/ci.yml"><img src="https://github.com/RijulBhardwaj/esp8266_iot_falldetector/actions/workflows/ci.yml/badge.svg?branch=ccr-89469e25-qxfhkm" alt="CI (firmware compile)"></a>
</p>

<img src="https://readme-typing-svg.demolab.com/?font=Fira+Code&color=22C55E&background=0D1117&width=600&center=true&vCenter=true&lines=upload+fall_detector%2Ffall_detector.ino" alt="Animated terminal line typing: upload fall_detector/fall_detector.ino">

<img src="assets/story.svg" width="100%" alt="Comic strip: an ESP8266 board worries a fall can go unseen, uses an MPU6050 to check free-fall, impact and stillness, and a detected fall pattern triggers a WhatsApp alert.">

<p><a href="#features">Features</a> · <a href="#architecture">Architecture</a> · <a href="#quickstart">Quickstart</a> · <a href="#results">Results</a> · <a href="#roadmap">Roadmap</a></p>

<img src="assets/banner.svg" alt="Fall detector: MPU6050 reads motion, three-stage detection of free-fall, impact and stillness, then a WhatsApp alert through the Whatabot API." width="900">

</div>

## 📰 News

- **2026-12-03**: Illustrated README: mascot, comic strip and badge grid.
- **2026-12-03**: README, sketch folders and wiring diagram; committed credentials replaced by placeholders (PR #1).
- **2024-05-23**: Repository created; fall detector sketch and API notes uploaded.


## Example output

No screenshots (firmware, no UI). Real serial output from the sensor demo, recorded earlier by the author (`docs/GyroValues.txt`, first lines; this is the MPU6050 read-out used to calibrate, not a fall alert):

```
Acceleration X: -76.84, Y: -55.16, Z: -38.58 m/s^2
Rotation X: -3.27, Y: 0.00, Z: -13.43 rad/s

Acceleration X: -140.27, Y: -52.71, Z: -38.58 m/s^2
Rotation X: -3.27, Y: 0.00, Z: -16.70 rad/s
```

The fall detector itself prints the scaled acceleration each loop and a trigger message at each stage; it has not been run on hardware in this repository.

## Quick start

```bash
cp fall_detector/secrets.h.example fall_detector/secrets.h   # then fill in Wi-Fi and Whatabot values
arduino-cli core install esp8266:esp8266
arduino-cli compile --fqbn esp8266:esp8266:nodemcuv2 fall_detector
```

Full flashing steps and libraries are under "Quickstart" below. There is no web UI, so there is no deploy step beyond flashing the board.

## Tests

No unit tests. The "test" is the CI compile check: `.github/workflows/ci.yml` compiles all four sketches (`fall_detector`, `relay_webserver`, `whatabot_setup`, `gyro_roll_pitch_yaw`) for `esp8266:esp8266:nodemcuv2` on every push and pull request. Not flashed or run on hardware.

## Who it's for

Hobbyists and students prototyping a low-cost wearable alert with an ESP8266 and an MPU6050. Not a certified medical or safety device.

## Metrics

None: no detection accuracy or false-alarm data exists in the repository.

## Data & licences

No datasets. Third-party: Whatabot API (service terms apply), Arduino libraries under their own licences. No LICENSE file yet.

## Features

- Three-stage fall detection on acceleration magnitude and rotation rate (`fall_detector/`): free-fall dip, impact spike, then orientation change followed by stillness.
- WhatsApp alert over HTTP with the Whatabot API.
- Roll/pitch/yaw demo with a complementary filter (`gyro_roll_pitch_yaw/`) used to read the sensor.
- Wi-Fi relay web server with `/set`, `/get`, `/switch`, `/uptime` endpoints (`relay_webserver/`).
- Whatabot websocket client example (`whatabot_setup/`).

## Architecture

How the detector works (from `fall_detector.ino`):

```mermaid
flowchart LR
  M[MPU6050 over I2C] --> A[Amplitude of acceleration x10, rotation magnitude]
  A -->|amp <= 2, about 0.2 g| T1[Trigger 1: free fall]
  T1 -->|amp >= 12, about 1.2 g, within 6 loops| T2[Trigger 2: impact]
  T2 -->|rotation 30-400 within 6 loops| T3[Trigger 3: orientation change]
  T3 -->|10 loops later rotation <= 10: still| F[FALL]
  F --> W[HTTP GET to Whatabot API]
  W --> P[WhatsApp message]
```

The inline comments in the sketch quote 0.4 g and 3 g; the numeric thresholds in code are `Amp<=2` and `Amp>=12` on a value scaled by 10, which tune these. Thresholds were set by the authors and have not been validated here.

## Hardware BOM and wiring

| Part | Notes |
|---|---|
| ESP8266 board (NodeMCU / ESP-01 class) | Wi-Fi + MCU |
| MPU6050 breakout (GY-521) | I2C address 0x68 |
| Relay module (only for `relay_webserver`) | signal on GPIO2 |

Wiring for the fall detector (`Wire.begin()` with no arguments uses the ESP8266 core defaults):

| MPU6050 | ESP8266 (NodeMCU label) |
|---|---|
| VCC | 3V3 |
| GND | GND |
| SDA | GPIO4 (D2) |
| SCL | GPIO5 (D1) |

![Wiring diagram: MPU6050 VCC to 3V3, GND to GND, SDA to GPIO4 (D2), SCL to GPIO5 (D1) on an ESP8266 NodeMCU](assets/wiring.svg)

## Libraries

Pinned versions below are what the CI and the local check used (ESP8266 core 3.1.2).

| Library | Source | Used by |
|---|---|---|
| ESP8266 core (`Wire`, `ESP8266WiFi`, `ESP8266HTTPClient`, `ESP8266WebServer`) | Boards Manager, `esp8266:esp8266` | all sketches |
| `UrlEncode` | Library Manager | `fall_detector` |
| `WhatabotAPIClient` | GitHub `WhatabotAPI/WhatabotAPIClient` (not in the Library Manager; CI pins commit `e884214`) | `fall_detector`, `whatabot_setup` |
| `WiFiManager` (tzapu), `ArduinoJson`, `ArduinoWebsockets` | Library Manager (dependencies of the Whatabot library) | `whatabot_setup` and the Whatabot library |

## Quickstart

### Configuration

Credentials are not in the sketches. In each sketch folder that has one, copy the template and fill it in (`secrets.h` is gitignored; never commit it):

```bash
cp fall_detector/secrets.h.example fall_detector/secrets.h
# edit WIFI_SSID, WIFI_PASSWORD, WHATABOT_API_KEY, WHATABOT_PHONE (international format)
```

`relay_webserver/` needs `WIFI_SSID` and `WIFI_PASSWORD`; `whatabot_setup/` needs `WHATABOT_API_KEY` and `WHATABOT_PHONE`.

### Flashing

Arduino IDE: add `http://arduino.esp8266.com/stable/package_esp8266com_index.json` under Preferences, install the "esp8266" board package, install the libraries above, choose board "NodeMCU 1.0 (ESP-12E Module)", open `fall_detector/fall_detector.ino`, and upload.

arduino-cli:

```bash
arduino-cli core install esp8266:esp8266
arduino-cli lib install UrlEncode WiFiManager ArduinoJson ArduinoWebsockets
git clone https://github.com/WhatabotAPI/WhatabotAPIClient.git "$(arduino-cli config get directories.user)/libraries/WhatabotAPIClient"
arduino-cli compile --fqbn esp8266:esp8266:nodemcuv2 fall_detector
arduino-cli upload  --fqbn esp8266:esp8266:nodemcuv2 -p /dev/ttyUSB0 fall_detector
```

Open the Serial Monitor at **9600 baud** (`Serial.begin(9600)` in `fall_detector`). The sketch prints the scaled acceleration value every loop and the trigger messages. The sketch blocks in `setup()` until Wi-Fi connects (no timeout).

### Verification status

The four sketches compile for `esp8266:esp8266:nodemcuv2` (CI: `.github/workflows/ci.yml`, which copies `secrets.h.example` to `secrets.h` before compiling). Nothing has been flashed or run on hardware in this repository's history, so detection behaviour below is read from the code, not measured.

## Detection algorithm (`fall_detector/fall_detector.ino`)

Each `loop()` iteration reads 14 bytes from the MPU6050 (registers from `0x3B`), applies fixed per-axis offsets, and computes:

- `Amp = int(sqrt(ax^2 + ay^2 + az^2) * 10)`, where `ax = (AcX - 2050) / 16384`, `ay = (AcY - 77) / 16384`, `az = (AcZ - 1947) / 16384` (so about 1 g reads as 10, assuming the +/-2 g range).
- `angleChange = sqrt(gx^2 + gy^2 + gz^2)` in deg/s, with `g = (Gy + offset) / 131.07`.

State machine (all counts are loop iterations, not clock time; there is no `delay()` in the loop, so the real duration depends on I2C and serial-print time):

| Stage | Condition in code | Timeout |
|---|---|---|
| Trigger 1, free fall | `Amp <= 2` (about 0.2 g) while trigger 2 is not set | cleared after 6 loops without trigger 2 |
| Trigger 2, impact | while trigger 1 is set: `Amp >= 12` (about 1.2 g) | cleared after 6 loops without trigger 3 |
| Trigger 3, rotation | while trigger 2 is set: `30 <= angleChange <= 400` deg/s | none, but see next row |
| Stillness check | once trigger 3 has counted 10 loops: `0 <= angleChange <= 10` deg/s | if not still, trigger 3 is reset (no alert) |
| Alert | all of the above | HTTP GET to the Whatabot API with text "A fall was detected" |

Code comments mention 0.4 g, 3 g, 0.5 s and 80-100 degrees; these do not match the numeric thresholds above, which are the ones that apply. Note also that the register reads shift the high byte by 9 instead of 8 (see Known issues), which distorts the scaled values; the offsets were tuned against that code, so the "about 0.2 g / 1.2 g" figures are approximate. Thresholds were set by the authors and are not validated.

## Limitations

Thresholds are untuned and not validated on hardware.

### Limitations of threshold-based fall detection

- False positives: dropping or throwing the device, sitting down hard then staying still, a sharp jolt in a vehicle, or putting the device down after a quick turn can reproduce free-fall, spike and stillness.
- False negatives: slow or cushioned falls (against a wall, onto a bed or sofa, a fall broken by grabbing furniture) may never drop below the free-fall threshold or exceed the impact threshold; a person who keeps moving after the fall fails the stillness check; the free-fall and impact windows are only 6 loops, so a slow loop rate can miss them.
- A single wrist- or waist-worn sensor with fixed offsets is sensitive to mounting orientation and per-board calibration.
- Delivery depends on Wi-Fi being up and on a third-party WhatsApp bridge; there is no retry, no cancel button, and no local alarm. Not a certified medical or safety device.

## Project structure

```
fall_detector/fall_detector.ino            main sketch
fall_detector/secrets.h.example            credentials template (copy to secrets.h)
.github/workflows/ci.yml                   arduino-cli compile check
gyro_roll_pitch_yaw/                       sensor demo (roll/pitch/yaw)
relay_webserver/                           Wi-Fi relay HTTP server
whatabot_setup/                            Whatabot websocket client example
docs/GyroValues.txt                        sample serial output
```

## Known issues (not changed in this PR)

- The raw-register reads in `fall_detector.ino` shift the high byte by 9 (`<<9`); the MPU6050 datasheet layout is a shift by 8. Calibration offsets were tuned with this code, so verify before changing.
- The Wi-Fi connect loop has no timeout and the main loop has no delay, so detection windows are not in real time units.

## Results (see Metrics)

None recorded; no detection accuracy or false-alarm data exists in the repository.

## Roadmap

- Fix and re-calibrate the register read, add a connect timeout.
- Measure detection and false-alarm rates on recorded motions.
- Wiring photo or Fritzing diagram, enclosure and battery notes.
- Replace the third-party WhatsApp bridge with a provider that has an official API.

## Security note

An earlier commit contained a Whatabot API key, a phone number and Wi-Fi credentials. They are now placeholders and real values go in the gitignored `secrets.h`, but the old ones remain in git history; rotate them.
