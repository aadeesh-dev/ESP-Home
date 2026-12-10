# Smart Irrigation System

ESP8266 irrigation controller for a drip valve and water pump with physical switch overrides, flow-rate pulse counting, per-session water volume tracking, and analog soil moisture sensing ([smart-irrigation.yaml](./smart-irrigation.yaml)).

## Pinout (from YAML)

| Component | Pin | Notes |
|---|---|---|
| Drip Valve Relay | `GPIO14` | `inverted: true`, `ALWAYS_OFF` on boot |
| Water Pump Relay | `GPIO12` | `inverted: true`, `ALWAYS_OFF` on boot |
| Drip Valve Physical Switch | `GPIO5` | `INPUT_PULLUP`, `inverted: true` |
| Water Pump Physical Switch | `GPIO4` | `INPUT_PULLUP`, `inverted: true` |
| Water Flow Sensor (Pulse Counter) | `GPIO3` | Converts pulses to `L/min`, `m³/s`, and session `L` |
| Soil Moisture Sensor | `A0` | Linearly calibrated to `%` |
