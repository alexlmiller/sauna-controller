# sauna-controller

## Set up and run

Read [safety constraints](docs/SAFETY.md) first. With ESPHome in a fresh checkout, follow [firmware setup](docs/FIRMWARE.md#secrets) using dummy values. Run `esphome config firmware/wall-panel/wired.yaml` and check that validation passes. The command exits without flashing. Do not use `esphome run`, connect equipment or energize a heater for this trial. See [design](docs/DESIGN.md) for changes.

## Development

Follow [firmware guidance](docs/FIRMWARE.md) and validate affected configurations without flashing hardware.
