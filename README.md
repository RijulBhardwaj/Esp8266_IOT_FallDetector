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

<img src="https://readme-typing-svg.demolab.com/?font=Fira+Code&color=22C55E&background=0D1117&width=600&center=true&vCenter=true&lines=upload+fall_detector%2Ffall_detector.ino" alt="Animated terminal line typing: upload fall_detector/fall_detector.ino">

<img src="assets/story.svg" width="100%" alt="Comic strip: an ESP8266 board worries a fall can go unseen, uses an MPU6050 to check free-fall, impact and stillness, and a detected fall pattern triggers a WhatsApp alert.">

<p><a href="#features">Features</a> · <a href="#architecture">Architecture</a> · <a href="#quickstart">Quickstart</a> · <a href="#results">Results</a> · <a href="#roadmap">Roadmap</a></p>

<img src="assets/banner.svg" alt="Fall detector: MPU6050 reads motion, three-stage detection of free-fall, impact and stillness, then a WhatsApp alert through the Whatabot API." width="900">

</div>

## 📰 News

- **2026-12-03**: Illustrated README: mascot, comic strip and badge grid.
- **2026-12-03**: README, sketch folders and wiring diagram; committed credentials replaced by placeholders (PR #1).
- **2024-05-23**: Repository created; fall detector sketch and API notes uploaded.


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

## Quickstart

1. Arduino IDE: add the ESP8266 board package (`http://arduino.esp8266.com/stable/package_esp8266com_index.json`), board "NodeMCU 1.0" or your module.
2. Libraries: `UrlEncode`, `WhatabotAPIClient` (for `whatabot_setup`/`fall_detector`), `WiFiManager` (for `whatabot_setup`). `Wire`, `ESP8266WiFi`, `ESP8266HTTPClient` come with the core.
3. Open `fall_detector/fall_detector.ino`. Set `ssid`, `password`, `mobile_number` and `api_key` (placeholders in the file; get a key from Whatabot). Do not commit real values.
4. Upload at 115200 baud, open the Serial Monitor at 9600 (the sketch uses `Serial.begin(9600)`), and watch the trigger messages.

This README's PR did not flash or compile the sketches (no hardware or toolchain used).

## Project structure

```
fall_detector/fall_detector.ino            main sketch
gyro_roll_pitch_yaw/                       sensor demo (roll/pitch/yaw)
relay_webserver/                           Wi-Fi relay HTTP server
whatabot_setup/                            Whatabot websocket client example
docs/GyroValues.txt                        sample serial output
```

## Known issues (not changed in this PR)

- The raw-register reads in `fall_detector.ino` shift the high byte by 9 (`<<9`); the MPU6050 datasheet layout is a shift by 8. Calibration offsets were tuned with this code, so verify before changing.
- The Wi-Fi connect loop has no timeout.

## Results

None recorded; no detection accuracy or false-alarm data exists in the repository.

## Roadmap

- Fix and re-calibrate the register read, add a connect timeout.
- Measure detection and false-alarm rates on recorded motions.
- Wiring photo or Fritzing diagram, enclosure and battery notes.
- Replace the third-party WhatsApp bridge with a provider that has an official API.

## Security note

An earlier commit contained a Whatabot API key, a phone number and Wi-Fi credentials. They are now placeholders in the working tree but remain in git history; rotate them.
