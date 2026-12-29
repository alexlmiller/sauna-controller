# Local & Smart Sauna Controller

Run the heater and RGBW lights from Home Assistant or an optional [wired wall panel](docs/WALL-PANEL.md). ESPHome runs the controls locally, without a cloud service.

## Safety

**Convenience control only.** Keep the heater’s listed safety systems intact. The manual-reset high-temperature loop must stay in series with the contactor coil. Never rely on software, WiFi, the panel or the PCB for life safety.

Read the [safety requirements](docs/SAFETY.md) before building. Use properly rated, listed parts where applicable. Have a qualified electrician review and install the enclosure, wiring, grounding and protection.

![Sauna controller enclosure](https://github.com/user-attachments/assets/d93286e9-3aa9-4a17-b4d4-1751c39da36b)

## Try it with an agent

```text
Read AGENTS.md in https://github.com/alexlmiller/sauna-controller first.
Validate the Rev B control board with dummy settings in a fresh checkout.
Show me where the door and relay feedback pins are defined. Leave hardware disconnected.
```

## Build paths

[Hand-wire the components](docs/BUILD-FROM-COMPONENTS.md) for a one-off build or use the [Rev B carrier PCB](docs/BUILD-WITH-CARRIER-PCB.md) to reduce wiring. Both use the same [firmware and pin map](docs/FIRMWARE.md#control-board-pins).

The [control board](docs/DESIGN.md) reads the ceiling and bench probes, door switch and relay feedback. It controls the 24 VDC contactor coil and lights. The panel sends requests over a short 3.3 V UART link. The WiFi panel target is for desk testing.

[Check the configuration without hardware](AGENTS.md#set-up-and-run) · [PCB files and verification](pcb/rev-b/README.md) · [Phone dashboard](https://github.com/user-attachments/assets/f103d0ee-843a-4577-ad8f-8157f9dca8a7) · [Home Assistant device page](https://github.com/user-attachments/assets/819bb462-3065-4353-bc77-227a327b023d)
