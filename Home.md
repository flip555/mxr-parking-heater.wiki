# MXR Parking Heater — ESPHome bridge

Local control and monitoring for a **MaXpeedingRods (MXR) Tuya parking heater**,
without the phone app, the cloud, or the original BLE module.

The heater controller is a Tuya MCU device. Its BT3L module is only a BLE-to-UART
bridge, so an ESP can take its place. A second bus — Modbus RTU to the burner —
exposes live state.

> **Scope:** written for the MXR / MaXpeedingRods heater with product key
> `vmdizama`. Other Tuya heaters may share the protocol but not the datapoint map.

---

## Pick your tier

| | **Tier 1 — Monitor** | **Tier 2 — Control** |
|---|---|---|
| Soldering | none | BT3L removed |
| Wires | 3 | 4 |
| Control from HA | no | yes |
| State + telemetry | yes | yes |
| Hardware | D1 mini is enough | ESP32 recommended |
| Start here if | you just want data | you want to replace the app |

Start with Tier 1. It proves your wiring before you commit to removing anything.

---

## How it fits together

```
phone app ──► BT3L (BLE) ──┐            ← removed in Tier 2
                           │ 55 AA (Tuya MCU)
ESP32 ─────────────────────┤
                           │
                    ┌──────┴──────┐
                    │ ME32F031C8T6│  heater controller
                    └──────┬──────┘
                           │ Modbus RTU (single wire)
                    ┌──────┴──────┐
                    │   burner    │  fan, pump, flame, probes
                    └─────────────┘
```

Two independent paths to the same state:

- **Tuya MCU** — how you *change* settings (datapoint writes)
- **Modbus** — how you *read* state (the controller mirrors every change)

Neither can dump the full state on demand: the Tuya read-all reply on this
firmware is malformed, and the Modbus poll is only answered by a connected
burner. So the ESP keeps its own copy and treats both buses as corrections.

---

## Pages

- **[Wiring](Wiring)** — both tiers, pin by pin
- **[Tier 1 — Monitor](Tier-1-Monitor)** — three wires, no soldering
- **[Tier 2 — Control](Tier-2-Control)** — module removal and full control
- **[Tuya protocol](Protocol-Tuya)** — frames, commands, datapoints
- **[Modbus protocol](Protocol-Modbus)** — poll, state word, registers
- **[Troubleshooting](Troubleshooting)** — silent bus, wrong baud, odd behaviour
- **[FAQ](FAQ)** — why it works this way

---

## Status

Working on hardware: power, mode, gear, setpoint, state persistence, state
correction from both the panel and the app.

**Open item:** the burner telemetry block (`0x4000`, 14 registers) is polled but
not yet mapped — that needs a burner attached. See
[Protocol-Modbus](Protocol-Modbus#the-open-item).

---

## Repository

Code and reference docs: <https://github.com/flip555/mxr-parking-heater>

Licence: MIT.
