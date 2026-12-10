# LG AC & Sony TV IR Controller

ESP8266 (`nodemcuv2`) infrared controller with native `climate_ir_lg` support, Sony Bravia TV momentary switches, LDR ambient light sensing, and an RGB status LED ([lg-ac-ir-controller.yaml](./lg-ac-ir-controller.yaml)).

## Features
- **LG AC Climate (`climate_ir_lg`):** Imports `sensor.room_temperature` & `sensor.room_humidity` from Home Assistant (update entity IDs in YAML to match your HA sensors).
- **Custom Pronto IR Switches:** `AC Display Light` and `AC HiCool (Turbo)`.
- **Sony Bravia TV Controls:** `TV Power`, `TV Volume Up`, `TV Volume Down`, `TV Mute`.
- **LDR Illuminance (`lx`):** Voltage divider on `A0` with 1 kΩ resistor and lux approximation lambda.
- **PWM RGB LED:** Manual RGB light (`Status RGB LED`).

## Pinout (from YAML)

| Component | Pin | Notes |
|---|---|---|
| IR Transmitter LED | `D7` | 50% carrier duty |
| IR Receiver | `D5` | `INPUT_PULLUP`, `inverted: true` |
| LDR Light Sensor | `A0` | `3.3V — 1kΩ — A0 — LDR — GND` |
| RGB LED (Red / Green / Blue) | `D3` / `D2` / `D1` | `esp8266_pwm` |
