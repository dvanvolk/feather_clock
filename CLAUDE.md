# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Arduino sketch for an ESP8266-based NTP clock with a DS3231 RTC, DHT22 temp/humidity sensor, and Adafruit Quad Alphanumeric (14-segment) display. Reports sensor data to Home Assistant via MQTT.

**Hardware:**
- Adafruit Feather HUZZAH (ESP8266)
- DS3231 RTC module (I2C)
- Adafruit 0.54" Quad Alphanumeric FeatherWing (HT16K33, I2C address 0x70)
- DHT22 temperature/humidity sensor (data pin → GPIO14, 10kΩ pull-up to 3.3V)

## Build and Flash

This is an Arduino sketch. Build and upload via Arduino IDE or `arduino-cli`.

**Board**: Adafruit Feather HUZZAH ESP8266  
**Board package**: `esp8266:esp8266`

```bash
# Compile
arduino-cli compile --fqbn esp8266:esp8266:huzzah feather_clock

# Upload (replace /dev/cu.usbserial-XXXX with the actual port)
arduino-cli upload --fqbn esp8266:esp8266:huzzah --port /dev/cu.usbserial-XXXX feather_clock

# Monitor serial output (115200 baud)
arduino-cli monitor --port /dev/cu.usbserial-XXXX --config baudrate=115200
```

**Required libraries** (install via Arduino Library Manager or `arduino-cli lib install`):
- `Adafruit GFX Library`
- `Adafruit LED Backpack Library`
- `RTClib` (Adafruit)
- `DHT sensor library` (Adafruit)
- `Adafruit Unified Sensor` (DHT dependency)
- `PubSubClient` (Nick O'Leary)
- `ESP8266` core (includes `ESP8266WiFi`)

## Configuration

All secrets and per-device config live in `esp8266_ntp_clock/secrets.h` (not committed). Copy from `secrets.h.template` and fill in:
- `SECRET_DEVICE_NAME` — lowercase with underscores; drives MQTT topic paths (`feather_clock/<name>/...`) and HA entity IDs
- `SECRET_WIFI_SSID` / `SECRET_WIFI_PASSWORD`
- `SECRET_MQTT_HOST` / `SECRET_MQTT_USER` / `SECRET_MQTT_PASSWORD` — MQTT broker credentials (set user/pass to `""` if no auth)

To change timezone, update the `POSIX_TZ` string in `esp8266_ntp_clock.ino`. Pre-built strings for US zones are in the comment block near the top.

## Architecture

**Core invariant**: the DS3231 always stores UTC. Timezone/DST conversion via POSIX `TZ` rule string (`utcToLocal()`) is applied only at display time. This means DST transitions are handled automatically without touching the RTC.

**Boot sequence** (`setup()`):
1. If DS3231 holds a valid time (post-2020, no power-loss flag) → display starts immediately, no WiFi needed.
2. If DS3231 is unset → NTP sync before first display update.

**Main loop** (`loop()`) — three independent timers with a display-priority gate:
| Timer | Interval | Action |
|-------|----------|--------|
| `lastClockUpdate` | 1 s | Read DS3231 UTC → `utcToLocal()` → `showTime()` — runs every pass, never blocked |
| `lastMqttReport` | 5 min | Connect WiFi → MQTT connect → publish discovery + 5 state topics → disconnect |
| `lastNtpSync` | 24 h | Connect WiFi → NTP → write UTC to DS3231 → MQTT report → disconnect |

WiFi is deliberately connect-then-disconnect for each operation to reduce RF interference and power draw. The NTP sync piggybacks the MQTT report so WiFi is used only once per day for that cycle.

**Display timing gate**: WiFi operations (`mqttReportPending`, `ntpSyncPending`) are deferred until the DS3231 seconds value is in the range 10–45. This ensures blocking WiFi calls never freeze the display through a minute-rollover tick.

**MQTT topics** (paths derived from `DEVICE_NAME`, all published with `retain=true`):
- `feather_clock/<name>/dht_temperature` — DHT22 ambient temperature (°F)
- `feather_clock/<name>/dht_humidity` — DHT22 relative humidity (%)
- `feather_clock/<name>/rtc_temperature` — DS3231 on-chip temperature (°F, runs high due to self-heating)
- `feather_clock/<name>/last_ntp_sync` — ISO 8601 local timestamp of last NTP sync
- `feather_clock/<name>/wifi_rssi` — signal strength (dBm)
- `homeassistant/sensor/<name>_<sensor>/config` — HA MQTT discovery payloads (auto-registers sensors, no YAML needed)
