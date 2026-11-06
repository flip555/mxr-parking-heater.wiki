# Tier 0 — RF control + Modbus state

No desoldering. The BT3L stays in place; the ESP replays the controller's own
433 MHz remote protocol and reads state from the Modbus mirror.

**File:** [`esphome/tier0-rf-modbus.yaml`](https://github.com/flip555/mxr-parking-heater/blob/main/esphome/tier0-rf-modbus.yaml)

---

## Wiring

| ESP32 | Heater | Notes |
|---|---|---|
| GND | GND | |
| GPIO4 | FS1000A DATA | module VCC 3.3 V, 17 cm antenna |
| GPIO25 RX | Modbus data | listen only |

Both the ESP and the FS1000A run from the controller's 3.3 V rail in this build
and it holds up fine. Keep the ground shared with the controller.

---

## What you get

| Entity | Source |
|---|---|
| Heater Power (switch) | RF on / off |
| Up / Down (buttons) | RF |
| Setpoint (sensor) | Modbus mirror |
| Mode (text sensor) | Modbus mirror |
| Gear (text sensor) | Modbus mirror |
| Power State (binary sensor) | Modbus mirror |

## What you don't

These exist only on the Tuya UART, which this tier does not touch:

- **mode switching** — the remote has no mode button
- **fault codes** (DP21) and **work state** (DP11)
- **current temperature** (DP3)

Mode can still be changed from the panel. Everything the controller does is
mirrored onto Modbus, so HA always shows the truth even when it can't change it.

---

## Up / Down are mode-dependent

- **Manual** → up/down change **gear** (P1–P5)
- **Auto** → up/down change **setpoint**
- **Oil prime** → up/down are ignored

The buttons are deliberately labelled "Up"/"Down" rather than "Temp Up", because
what they do depends on the current mode.

---

## Setting the keyfob ID

The ESP needs a 20-bit address. It must match what the controller has paired.

1. Flash the config
2. Open the device page (or HA) and find **Keyfob ID**
3. Press **Generate Keyfob ID** — it fills in a random 20-bit value and logs it
4. **Write it down**
5. Enter OC1 on the controller and press an ESP button twice (the config sends
   two trains per press)
6. The controller now obeys that ID

The ID is stored as a number in NVS and rebuilt into frames on boot, so it
survives restarts.

> Pairing an ID **replaces** the previous remote in that slot — the physical fob
> stops working. The manual suggests OC1/OC2 may hold separate remotes; if so,
> use a different slot for the ESP.

### Using the fob's own address

If you know it (or capture it once), enter the 20 bits and the ESP becomes a
clone of the fob. Without a receiver, generate a fresh ID instead.

---

## The two things that make this work

Both were found empirically and are not guessable:

1. **The controller needs two separate transmissions per press.** One train does
   nothing; a second one ~150 ms later registers. The config sends each frame
   twice.
2. **It rejects datasheet EV1527 timings.** Nominal 350/1050 µs is ignored;
   the receiver-stretched values are accepted:

   | Symbol | Timing |
   |---|---|
   | sync | 390 high, 10 300 low |
   | `1` | 1060 high, 260 low |
   | `0` | 400 high, 930 low |

---

## Limitations worth knowing

- **Coarse control.** The remote offers on/off/up/down, not "set 23 °C". Fine
  adjustment means repeated presses.
- **~180 ms blocking per press.** ESPHome logs a "took a long time" warning;
  it's cosmetic.
- **600 ms debounce** between presses, to stop a double-tap sending two commands.
- **No acknowledgement.** Verify with the Modbus mirror — a successful press
  updates the setpoint/gear within a second.
