# MXR Parking Heater — ESPHome bridge

Local control and monitoring for a **MaXpeedingRods (MXR) Tuya parking heater** —
no phone app, no cloud, no vendor account.

The controller is a Tuya MCU device. Its BT3L module is only a BLE-to-UART bridge,
so an ESP can take its place. A second bus — Modbus RTU to the burner — carries the
controller's own state and (once a burner is fitted) its telemetry.

> **Scope:** MXR / MaXpeedingRods with product key `vmdizama`. Other Tuya heaters
> may share the protocol but not the datapoint map.

---

## Pick your tier

| | **Tier 0 — RF** | **Tier 1 — Monitor** | **Tier 2 — Control** | **Tier 3 — DOUT** |
|---|---|---|---|---|
| Soldering | none | none | BT3L removed | receiver pin |
| Wires | 3 | 3 | 4 | 3 |
| Control from HA | yes, coarse | no | yes, precise | yes, coarse |
| Mode switching | no | no | yes | no |
| State + telemetry | yes | yes | yes | yes |
| Hardware | ESP32 + FS1000A | D1 mini is enough | ESP32 | ESP32 |

Tier 0 is the no-soldering option: it replays the remote's own 433 MHz frames and
reads state from the Modbus mirror. Tier 3 is the same protocol over a wire.

Start with Tier 1. It proves the wiring before you remove anything.

---

## How it works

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

- **Tuya MCU** — how you change settings (datapoint writes)
- **Modbus** — how you read state; the controller mirrors every change

There is no working "read everything" command on this firmware, so the ESP keeps
its own copy and treats both buses as corrections.

---

## Pages

- **[Tier 0 — RF control](Tier-0-RF)** — no soldering, keyfob ID, coarse control
- **[Controller](Controller)** — keys, display icons, connectors and 3.3 V wiring
- **[Wiring](Wiring)** — pinout photo, both tiers, BT3L footprint
- **[Tier 1 — Monitor](Tier-1-Monitor)** — three wires, no soldering
- **[Tier 2 — Control](Tier-2-Control)** — module removal and full control
- **[Tier 3 — DOUT injection](Tier-3-DOUT)** — the same frames down a wire
- **[Tuya protocol](Protocol-Tuya)** — frames, datapoints, fault codes
- **[Modbus protocol](Protocol-Modbus)** — poll, state word, registers
- **[Firmware](Firmware)** — what the controller image actually does
- **[Troubleshooting](Troubleshooting)** — silent bus, wrong baud, odd behaviour
- **[FAQ](FAQ)** — why it works this way

---

## Status

**Working:** power, mode (Manual / Auto), gear P1–P5, setpoint, state persistence,
state correction from both the panel and the app, oil prime, fault decoding.

**Verified from firmware:** framing, datapoint table, report builders, Modbus state
packing, persisted settings, fault-code mapping.

**Open:** the 14 registers at `0x4000` (burner telemetry) are polled but not mapped —
that needs a burner attached. DP3 (current temperature) has never been observed.

Repository: <https://github.com/flip555/mxr-parking-heater> · MIT.
