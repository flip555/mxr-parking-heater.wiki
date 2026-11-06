# Tier 2 — Full control

Replaces the BLE module with an ESP32. Commands go out on the Tuya bus; state
comes back on both buses.

**Hardware:** ESP32 (two hardware UARTs).
**Wires:** 4 — see [Wiring](Wiring#tier-2--full-control-esp32).
**Config:** [`esphome/tier2-control.yaml`](https://github.com/flip555/mxr-parking-heater/blob/main/esphome/tier2-control.yaml)

---

## 1. Remove the BT3L

The module's pin 16 drives the MCU's RX line, so it has to go before the ESP can
transmit.

Easiest method: **hot air**, ~330 °C, low flow, plenty of flux. That exposes all
four pads (VDD, GND, 15, 16) for soldering.

Lifting pin 16 alone also works, but you still solder to that pad — fiddly and
easy to damage neighbouring pins.

Cutting a trace is **not** recommended: you still solder to the MCU side of the
cut, and leave an unexplained cut on the board.

Full notes: [hardware.md](https://github.com/flip555/mxr-parking-heater/blob/main/docs/hardware.md#removing-the-bt3l-tier-2-only).

> Work with the heater unpowered and the burner unplugged. Note the module
> orientation before removal — VDD and GND are adjacent (pins 8/9).

---

## 2. Wire

See [Wiring](Wiring#tier-2--full-control-esp32). Power comes from the
controller's 3.3 V rail; keep the ground shared.

---

## 3. Flash

`esphome/mxr-esp32-control.yaml` from the repo, with your own `secrets.yaml`.

---

## 4. Behaviour

There is **no calibration step**. The controller mirrors its state onto the
Modbus bus, so the ESP learns where the heater actually is rather than imposing a
baseline.

- Panel change → Tuya DP report + Modbus mirror → ESP updates
- HA change → Tuya DP write → controller applies → Modbus mirror confirms
- Reboot → last state restored from flash, nothing transmitted until boot
  completes, then corrected by the next frame

### Mode names

| UI | Behaviour | Wire value |
|---|---|---|
| **Manual** | gear-based, you pick P1–P5 | mode 2 |
| **Auto** | thermostat, you pick a temperature | mode 0 |
| **Oil prime** | momentary fuel prime | mode 1 |

The app calls these "gear" and "AC"; the protocol docs use the wire names.

---

## 5. Entities

| Entity | Type | Notes |
|---|---|---|
| Heater Power | switch | DP1 |
| Setpoint | number | DP2, °C |
| Mode | select | Manual / Auto / Oil prime |
| Gear | select | P1–P5 |
| Prime Duration | number | seconds, backstop only |
| Prime Start / Prime Stop | buttons | prime is self-terminating |
| Current Temperature | sensor | DP3, may stay empty until a burner runs |
| Work State | text sensor | DP11 — DP6 does not exist on this controller |
| Fault Code | sensor | 0 = clear, 1–11 decoded from the DP21 bitmap |
| Fault Active | binary sensor | `problem` class, true when any fault bit is set |

Setpoint is limited to **30 °C** in the firmware, so the ESPHome number matches
that rather than the 36 the app appears to offer.

---

## Prime

Prime is a **function with its own timeout**, not a mode. The controller ends it
after roughly one to four seconds on its own.

`Prime Duration` therefore only exists as a backstop. Both the timer and
`Prime Stop` are guarded: if the heater has already left prime, or you changed
mode during the wait, the restore is skipped so a stale timer cannot override
your choice.

---

## It's working — what now?

- Add the entities to a dashboard, grouped however you like
- Watch for `Current Temperature` and `Work State` filling in once a burner is
  attached
- Report your burner's `0x4000` capture so the telemetry block can be mapped —
  see [Protocol-Modbus](Protocol-Modbus#the-open-item)

---

## Pitfalls

Three ESPHome behaviours that cost real debugging time on this project:

**`return` in `on_value` does not skip the next action.** A bare lambda followed by
`script.execute` always runs the script, even when the lambda returns early. Put the
send inside an `if:` condition instead:

```yaml
on_value:
  - if:
      condition:
        lambda: |-
          if (x == id(g_setpoint)) return false;
          id(g_setpoint) = x;
          return true;
      then:
        - script.execute: ...
```

**Never `publish_state` from `on_boot` on an entity whose `on_value` transmits.**
Publishing issues a command, so every reboot rewrites the controller's setpoint,
mode and gear. Let the first DP report populate the entity instead.

**Power-cycle the controller after Tuya config changes.** A reflash resets the ESP,
not the MCU; a latched MCU ignores writes until it is restarted.
