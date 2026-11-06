# Tier 1 — Monitor only

Reads the heater's state and, once a burner is attached, its telemetry.
Controls nothing. No soldering, no module removal.

**Hardware:** any ESP32 (an ESP8266 works if you disable serial logging).
**Wires:** 3 — see [Wiring](Wiring#tier-1--monitor-only).
**Config:** [`esphome/tier1-monitor.yaml`](https://github.com/flip555/mxr-parking-heater/blob/main/esphome/tier1-monitor.yaml)

---

## Steps

1. **Power the heater** and confirm the data pin idles at ~3.3 V.
2. **Wire** GND and RX. Nothing else. If your revision has the `J2` connector
   (silkscreened `R/T G`), use it — that makes this a plug-in rather than a
   solder job. The pinout photo is on [Wiring](Wiring).
3. **Flash** `esphome/d1mini-modbus-monitor.yaml` from the repo, with your own
   `secrets.yaml`.
4. **Open the log.**

On a D1 mini the config disables serial logging (`logger: baud_rate: 0`) because
GPIO3 is shared with UART0 — otherwise the log and the bus fight over the pin.
Watch logs over WiFi instead.

---

## What you should see

Whenever anything changes on the heater:

```
[modbus]: 0x3000: gear=P2 mode=Auto power=ON setpoint=21C
```

Entities update: `Heater Mode`, `Heater Gear`, `Heater Setpoint`,
`Heater Power`, `Heater State`.

Every second the controller polls its burner:

```
01 03 40 00 00 0E D1 CE
```

That is filtered out of the log by default.

---

## What you get

- Power, mode (Manual / Auto / Oil prime), gear P1–P5, setpoint
- Updates from both the panel and the phone app
- Burner telemetry once a burner answers the poll

## What you don't get

- Control — see [Tier 2](Tier-2-Control)
- State that has never changed since boot. The bus reports *changes*, so the ESP
  starts with defaults until the first event.

---

## Why a D1 mini is enough

Tier 1 needs exactly one UART, and only in one direction. The ESP8266's single
hardware UART covers it — no software serial, which makes this the most reliable
variant of the project.

If you use an ESP32 instead, drop the `logger: baud_rate: 0` line and pick any
free RX pin.

---

## Next

- Want control? → [Tier 2 — Control](Tier-2-Control)
- Nothing in the log? → [Troubleshooting](Troubleshooting#no-modbus-frames)
