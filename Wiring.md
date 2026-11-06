# Wiring

![MXR controller board with marked signals](images/mxr-pinout.png)

Signals marked on the board, in the colours used above:

| Colour | Signal | Where |
|---|---|---|
| Magenta | **TX** | BT3L far-left pad, plus the TP by `TP5` |
| Yellow | **RX** | BT3L second pad, plus the TP by `R22` |
| Blue | **GND** | BT3L top-right pad, `TP8` stack, `TP12` |
| Red | **VCC** (3.3 V) | BT3L bottom pad, `TP8` stack square, `TP7` |
| Cyan | **MODBUS** | `TP10` and the `J2` connector |
| Orange | **PA13** (SWDIO) | second circle in the `TP8` stack |
| Teal | **PA14** (SWCLK) | top circle in the `TP8` stack |

> Always meter a pad before connecting it. VCC and GND are diagonally adjacent at
> the right-hand end of the module footprint.

---

## Two buses, do not mix them

| Bus | Speed | Wires | Who talks |
|---|---|---|---|
| Tuya MCU (`55 AA`) | 9600 8N1 | TX + RX | bidirectional |
| Modbus RTU | 9600 8N1 | one data wire | controller is master, **we listen only** |

---

## Tier 0 — RF replay

Three wires plus a 433 MHz module. No soldering to the controller at all.

| ESP32 | Heater | Notes |
|---|---|---|
| GND | GND | common ground |
| GPIO4 | FS1000A DATA | module VCC **3.3 V**, 17 cm antenna |
| GPIO25 (RX) | Modbus data | state, listen only |

The ESP transmits the remote's own frames; the controller answers on its own bus,
so state still comes from Modbus. The controller must be paired to the ESP's
keyfob ID (OC1) — see [Tier 0](Tier-0-RF#setting-the-keyfob-id).

---

## Tier 1 — monitor only

Three wires. Prefer the factory connector if it is present on your revision.

| ESP | Heater | Notes |
|---|---|---|
| GND | GND | connect first |
| RX | Modbus data | D1 mini: the pin labelled `RX` (GPIO3) |
| — | VCC | not needed if the ESP has its own supply |

**Never connect TX.** The controller owns the Modbus timing.

### Check before powering

Meter the data pin against GND, heater on, nothing connected:

- **~3.3 V** → safe to connect directly
- **0 V** → wrong pin, or held low
- **5 V / 12 V** → needs a level shifter

### The factory connector

On the board photographed above, `J2` is silkscreened **`R/T G`** and carries the
Modbus pair plus power. If your revision has it, Tier 1 becomes a plug-in rather
than a solder job — no pads to find.

---

## Tier 2 — full control (ESP32)

Four wires. Requires the BT3L module removed.

| ESP32 | Heater | Purpose |
|---|---|---|
| GND | GND | common ground |
| GPIO16 (RX) | BT3L pad 15 | Tuya receive (MCU TX) |
| GPIO17 (TX) | BT3L pad 16 | Tuya transmit (MCU RX) |
| GPIO25 (RX) | Modbus data | state + telemetry |

GPIO16/17 are UART2's defaults on an ESP32 — nothing extra to configure.

### Why the module must go

BT3L pin 16 drives the MCU's RX line. Leave it fitted and two transmitters fight
over that net; the controller sees garbage.

### Power

In this build the ESP runs from the controller's 3.3 V rail and it holds up fine.
The critical part is a **shared ground** — without it the UART looks dead in both
directions. If you do see resets under Wi-Fi load, check the ground and the supply
wire before blaming the rail.

---

## Tier 3 — DOUT injection

Same frames as Tier 0, but sent as a wire into the receiver's output instead of
transmitted. No RF module, no antenna, exact timing.

| ESP32 | Controller | Notes |
|---|---|---|
| GND | GND | common ground |
| GPIO4 | **CMT2220 DOUT** via **1 kΩ** | inject into the receiver output |
| GPIO25 (RX) | Modbus data | state |

**The 1 kΩ resistor is not optional.** DOUT is driven push-pull by the receiver;
two outputs tied together will fight.

Cleanest version: cut the trace between the receiver's DOUT and the MCU, then
drive the MCU side directly. The physical fob then stops reaching the controller
unless you also forward what the receiver hears.

---

## BT3L footprint

Numbering runs **counter-clockwise**, which is the opposite of how it first looks:

```
top row    16  15  14  13  12  11  10   9     9  = GND
            .   .   .   .   .   .   .   .
           +----+----+----+----+----+----+----+
           |    B T 3 L   m o d u l e        |
           +----+----+----+----+----+----+----+
            .   .   .   .   .   .   .   .
bottom row  1   2   3   4   5   6   7   8     8  = VDD (3.3 V, measured)
```

- **8** VDD — bottom-right, 3.3 V confirmed with a meter
- **9** GND — top-right
- **15** RX — from the MCU
- **16** TX — to the MCU

VDD and GND are diagonally adjacent at the right end: that pair is your orientation
anchor.

---

## SWD

**PA13 = SWDIO**, **PA14 = SWCLK**, both on test points in the `TP8` stack next to
VCC and GND. That corner gives you rails and debug in one place — useful for
re-dumping the firmware or recovering a bad flash.
