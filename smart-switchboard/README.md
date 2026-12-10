# Smart Switchboard

4-channel ESP8266 (`d1_mini`) smart switchboard syncing 4 relay outputs with 4 physical wall switches ([smart-switchboard.yaml](./smart-switchboard.yaml)).

## Entities
- `Light` & `Night Lamp` (`light`, binary)
- `Fan` (`fan`, binary)
- `Socket` (`switch`, output)

## Pinout (from YAML)

| Channel | Relay Output Pin | Physical Wall Switch Pin |
|---|---|---|
| Light | `GPIO0` (`inverted: true`) | `GPIO3` (`INPUT_PULLUP`, `inverted: true`) |
| Fan | `GPIO2` (`inverted: true`) | `GPIO5` (`INPUT_PULLUP`, `inverted: true`) |
| Night Lamp | `GPIO14` (`inverted: true`) | `GPIO13` (`INPUT_PULLUP`, `inverted: true`) |
| Socket | `GPIO12` (`inverted: true`) | `GPIO4` (`INPUT_PULLUP`, `inverted: true`) |
