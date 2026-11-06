# Tier 3 — DOUT injection

The same frames as [Tier 0](Tier-0-RF), but sent down a **wire** into the
controller's receiver output instead of over the air.

**File:** [`esphome/tier3-dout.yaml`](https://github.com/flip555/mxr-parking-heater/blob/main/esphome/tier3-dout.yaml)
(it includes the Tier 0 config — only wiring changes)

---

## Why you'd do this

- no 433 MHz module, no antenna, no tuning
- the receiver's AGC can't distort anything — it's digital logic
- exact timing, every time
- works even with the receiver desensitised or absent

The cost is physical: you're connecting to a pin inside the controller.

---

## Wiring

| ESP32 | Controller | Notes |
|---|---|---|
| GND | GND | |
| GPIO4 | **CMT2220 DOUT** via **1 kΩ** | the line feeding the MCU |
| GPIO25 RX | Modbus data | state |

**The 1 kΩ resistor is not optional.** DOUT is driven push-pull by the receiver.
Two outputs tied together will fight; the resistor limits the current and lets
your signal win while the receiver is quiet.

### Cleanest version

Cut the trace between the CMT2220's DOUT and the MCU, then drive the MCU side
directly. No contention at all — but the physical remote stops reaching the
controller unless you also forward what the receiver hears.

---

## Trade-offs

| | Tier 0 (RF) | Tier 3 (wire) |
|---|---|---|
| Board modification | none | solder to DOUT |
| Remote still works | yes | no (unless forwarded) |
| Determinism | good | exact |
| Best for | installed units | bench and debugging |

Tier 3 is the better instrument; Tier 0 is the better product.

---

## Same ID rules apply

The keyfob ID, pairing via OC1, and the two-transmission requirement are
identical — see [Tier 0](Tier-0-RF#setting-the-keyfob-id).
