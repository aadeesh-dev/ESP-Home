# Desk Controller

ESP8266 (`d1_mini`) smart desk controller with a 16×2 I2C LCD, DHT11 climate sensor, PIR motion-controlled backlight, 4 touch buttons controlling Home Assistant entities, smart alarm, and weather cycling ([desk-controller.yaml](./desk-controller.yaml)).

## Features
- **16×2 PCF8574 I2C LCD (`0x27`):** Displays clock, room temp/humidity, weather forecast cycle, scrolling HA `input_text.message_board_text`, and alarm mode.
- **Day/Night Motion Backlight:** 5-minute countdown during daytime (06:00–20:00) and 1-minute timeout at night.
- **4 Touch Buttons:** Toggles `fan.room_fan`, `light.room_light`, `light.room_night_lamp`, and `switch.room_socket` (or dismisses ringing alarm on Button 4).

## Pinout (from YAML)

| Component | Pin | Notes |
|---|---|---|
| I2C LCD (`SDA` / `SCL`) | `D2` / `D1` | PCF8574 at `0x27` |
| PIR Motion Sensor | `D0` | Digital input |
| DHT11 Temp & Humidity | `D3` | 2s update interval |
| Touch 1 (Fan) | `RX` | Digital input |
| Touch 2 (Light) | `D6` | Digital input |
| Touch 3 (Night Lamp) | `D7` | Digital input |
| Touch 4 (Socket / Alarm Dismiss) | `D5` | Digital input |
