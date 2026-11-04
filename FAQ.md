# FAQ

## Does this work with other diesel heaters?

Probably not as-is. The **protocol** (Tuya MCU + Modbus) is generic, but the
**datapoint map** is specific to this product key (`vmdizama`). Another Tuya
heater will likely have different DP ids and a different Modbus register map.

Other heater families (Vevor, BYD, Hcalory, Sunster) use entirely different
protocols — see [the AA55 note](Protocol-Tuya) for why `55 AA` and `AA 55` are not
the same thing.

---

## Why remove the BLE module?

Because it owns the same wire. BT3L's transmit pin drives the controller's RX; if
it stays fitted, two chips talk at once and the controller sees garbage.

If you only want to *read*, don't remove anything — that's
[Tier 1](Tier-1-Monitor).

---

## Why can't I transmit on Modbus?

It's a single-wire half-duplex bus with one master. Modbus RTU has no collision
detection: a second talker corrupts the poll and the burner's reply, and neither
end will tell you why.

Listening is free; talking is destructive.

---

## Does it need the cloud or an account?

No. Everything is local: Tuya MCU frames on the wire, Modbus on the wire, ESPHome
on your network.

The phone app is not required at any point.

---

## Why is there no "read current state" command?

There is one in the protocol, but this firmware's implementation is broken. `0x08`
returns a single datapoint plus a malformed frame that no checksum algorithm
validates, and it is byte-identical regardless of state. `0x10` (obtain DP cache)
is simply ignored.

So the ESP keeps its own copy in flash and treats every report as a correction.
Details: [Protocol-Tuya](Protocol-Tuya#the-read-all-is-broken).

---

## Can I still use the phone app?

Not on a converted unit — the BLE module is the app's radio. If you want both,
keep the module and stick to Tier 1.

You can revert by refitting the module; the controller is unchanged.

---

## Is this safe?

The ESP only replaces the *interface*. Combustion control, flame monitoring and
safety shutdowns all stay in the heater's own controller (`ME32F031`).

That said: this is a fuel-burning appliance in a vehicle. You are modifying how it
is commanded. Nothing here bypasses the controller's protection, and nothing here
should be used to run a heater unattended in an unsafe installation.

---

## Why does the mode say "Manual" and "Auto"?

They are the clearest names for how the heater behaves:

- **Manual** — you choose a power level (P1–P5)
- **Auto** — you choose a temperature and the heater modulates

The wire values are the same ones the app labels "gear" and "AC".

---

## Do I need an ESP32?

For [Tier 1](Tier-1-Monitor), no — a D1 mini is ideal, because one UART in one
direction is all it needs.

For [Tier 2](Tier-2-Control), an ESP32 is strongly recommended: two independent
hardware UARTs, no software serial, no timing compromises.

---

## What's still unknown?

- The 14 registers at `0x4000` — burner telemetry. The poll and the parser are
  confirmed in firmware, but the register meanings need a burner attached to
  correlate against the panel.
- DP3 (current temperature) — never observed. It exists in the firmware's table,
  but its backing variable is ambiguous in the decompilation.
- DP11 — confirmed as work state, but the numbered values are not yet decoded.
- DP6 and DP7, from third-party mappings, **do not exist** on this controller.

If you capture either, an issue with the hex is very welcome.

---

## Can I contribute?

Yes. Captures are the most valuable thing: raw frames plus what the panel showed
at that moment. Protocol facts with evidence beat guesses every time.
