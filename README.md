# ESP-Home

Reusable, sanitized **ESPHome** hardware projects and standalone firmware builds for ESP8266 boards (NodeMCU / Wemos D1 Mini).

- For server & self-hosting infrastructure, see **[Home-Lab](https://github.com/aadeesh-dev/Home-Lab)**.

## Projects

| Project | Board | Highlights | Config & Docs |
|---|---|---|---|
| **Atal Lab Automatic Bell** | ESP8266 | Automated school/lab bell scheduler (Winter/Exam/Night Security/Demo modes), manual siren, motion light, DHT11 | [atal-lab-automatic-bell/](./atal-lab-automatic-bell/) |
| **Smart Switchboard** | `d1_mini` | 4-channel relay controller (Light, Night Lamp, Fan, Socket) synced with 4 physical wall switches | [smart-switchboard/](./smart-switchboard/) |
| **LG AC & TV IR Controller** | `nodemcuv2` | Native `climate_ir_lg` AC control, Sony Bravia TV IR buttons, LDR illuminance (`A0`), status RGB LED | [lg-ac-ir-controller/](./lg-ac-ir-controller/) |
| **Desk Controller** | `d1_mini` | 16×2 I2C LCD dashboard, DHT11, PIR day/night backlight, 4 touch buttons, alarm, weather | [desk-controller/](./desk-controller/) |
| **Smart Irrigation System** | ESP8266 | Drip valve & pump relays, physical switches, water flow pulse counter + session litres, soil moisture ADC | [smart-irrigation/](./smart-irrigation/) |

## Quick Start

1. Copy [secrets.yaml.example](./secrets.yaml.example) to `secrets.yaml` (in the repo root or inside the project folder you are compiling) and replace all placeholders (including generating a Home Assistant API encryption key).
2. Validate or flash with ESPHome:

```bash
esphome config smart-switchboard/smart-switchboard.yaml
esphome run smart-switchboard/smart-switchboard.yaml
```
