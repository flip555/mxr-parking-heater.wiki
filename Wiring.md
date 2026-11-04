# Wiring

Two separate buses. Do not mix them up.

| Bus | Speed | Wires | Who talks |
|---|---|---|---|
| Tuya MCU (`55 AA`) | 9600 8N1 | TX + RX | bidirectional |
| Modbus RTU | 9600 8N1 | one data wire | controller is master, **we listen only** |

---

## Tier 1 — monitor only

Three wires to the 3-pin connector between controller and burner.

| ESP | Heater | Notes |
|---|---|---|
| GND | GND | connect first |
| RX | data | D1 mini: the pin labelled `RX` (GPIO3) |
| — | VCC | not needed if the ESP has its own supply |

**Never connect TX.** The controller owns the Modbus timing; a second talker
corrupts both the poll and the burner's reply.

### Check before powering

With the heater on and nothing connected, meter the data pin against GND:

- **~3.3 V** → safe to connect directly
- **0 V** → wrong pin, or held low
- **5 V or 12 V** → needs a level shifter; do not connect

---

## Tier 2 — full control (ESP32)

Four wires. Requires the BT3L module to be removed first.

| ESP32 | Heater | Purpose |
|---|---|---|
| GND | GND | common ground |
| GPIO16 (RX) | BT3L pad 15 | Tuya receive (MCU TX) |
| GPIO17 (TX) | BT3L pad 16 | Tuya transmit (MCU RX) |
| GPIO25 (RX) | Modbus data | state + telemetry |

GPIO16/17 are UART2's defaults on an ESP32, so nothing extra to configure.

### Why the module must go

BT3L pin 16 drives the MCU's RX line. If the module stays fitted, two
transmitters share that net and the controller sees garbage. Remove the module
(or lift that one pin) — see [Tier 2 — Control](Tier-2-Control#1-remove-the-bt3l).

### Power

The 3.3 V rail was sized for a BT3L (~25 mA peak). An ESP32 peaks far higher.

**Power the ESP from its own supply and share only ground.** If you must run it
from the heater's rail, measure the rail under load first.

---

## Pin reference — BT3L module

| Pin | Symbol | Function |
|---|---|---|
| 8 | VDD_BAT | 3.3 V |
| 9 | GND | ground |
| 15 | TL_B7 | UART RX — **MCU transmit** |
| 16 | TL_B1 | UART TX — **MCU receive** |

VDD and GND are adjacent, which is how you orient the module. Count from that
pair to 15/16.

Full 16-pin table: [hardware.md](https://github.com/flip555/mxr-parking-heater/blob/main/docs/hardware.md).
