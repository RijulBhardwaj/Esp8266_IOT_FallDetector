<div align="center">

<img src="assets/logo.svg" alt="logo" width="120" height="120">

# ESP8266 IoT Fall Detector

**A low-cost wearable fall detector: an MPU6050 motion sensor on an ESP8266 that sends a WhatsApp alert through the Whatabot API when it sees a fall pattern.**

![ESP8266](https://img.shields.io/badge/ESP8266-NodeMCU-E7352C?logo=espressif&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-C%2B%2B-00979D?logo=arduino&logoColor=white)
![Sensor](https://img.shields.io/badge/Sensor-MPU6050-blue)
![Alerts](https://img.shields.io/badge/Alerts-WhatsApp%20(Whatabot)-25D366?logo=whatsapp&logoColor=white)

<p><a href="#features">Features</a> · <a href="#architecture">Architecture</a> · <a href="#quickstart">Quickstart</a> · <a href="#results">Results</a> · <a href="#roadmap">Roadmap</a></p>

<img src="assets/banner.svg" alt="Fall detector: MPU6050 reads motion, three-stage detection of free-fall, impact and stillness, then a WhatsApp alert through the Whatabot API." width="900">

</div>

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
