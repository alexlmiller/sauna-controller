# Sauna controller

## Set up and run

Read [Safety](docs/SAFETY.md) first. In a fresh checkout with the [firmware symlinks](docs/FIRMWARE.md#secrets) intact, run `python -m pip install esphome==2026.11.2` in a Python 3.14 virtual environment. Never replace an existing file or symlink. Use these dummy values only for local validation.

```sh
(
  set -euC
  test ! -e secrets.yaml && test ! -L secrets.yaml || exit 1
  cat > secrets.yaml <<'YAML'
wifi_ssid: demo
wifi_password: example123
wifi_fallback_pw: example456
api_key: "BAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA="
syslog_host: "127.0.0.1"
YAML
  esphome config firmware/control-board/rev-b.yaml
)
```

Expect `Configuration is valid!` and exit 0. Stop there. ESPHome warns about plaintext web OTA. Never run `esphome run`, flash, connect equipment or energize a heater for this check.

## Development

Follow the [product requirements](docs/PRD.md), [design](docs/DESIGN.md) and [firmware guide](docs/FIRMWARE.md). Check the [Rev B pin map](firmware/control-board/rev-b.yaml) for both builds. Keep the control board responsible for heat and faults. Preserve fail-off behavior. Validate each affected target with `esphome config` before opening a PR. Keep credentials out of Git.
