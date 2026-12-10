# Atal Lab Automatic Bell

Automated ESP8266 school/lab bell scheduler and security controller configured in [automatic-bell.yaml](./automatic-bell.yaml).

## Features
- **Automated SNTP Schedule:** Supports `Auto Bell`, `Winter Mode`, `Exam Mode`, and `Demo Mode`.
- **Manual Siren & Duration Controls:** Configurable siren duration sliders (minutes + seconds) and manual trigger.
- **Motion Light & Night Security:** PIR-triggered lab light with auto-off timer and intruder alarm mode.
- **Environmental Monitoring:** DHT11 temperature & humidity readings.

## Pinout (from YAML)

| Component | Pin | Mode / Notes |
|---|---|---|
| Bell Relay (`BellOutput`) | `GPIO5` | Output (`inverted: true`) |
| Light Relay (`lightOutput`) | `GPIO4` | Output (`inverted: true`) |
| Physical Light Switch | `GPIO12` | `INPUT_PULLUP`, `inverted: true` |
| Physical Bell Switch | `GPIO3` | `INPUT_PULLUP`, `inverted: true` |
| Motion Sensor | `GPIO14` | Digital input |
| DHT11 Temp & Humidity | `GPIO13` | 1-wire data |
