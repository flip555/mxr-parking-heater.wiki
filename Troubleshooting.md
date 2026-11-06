# Troubleshooting

## No Modbus frames

**Check the pin.** The data pin should idle at ~3.3 V.

| Reading | Meaning |
|---|---|
| 3.3 V | correct pin |
| 0 V steady | wrong pin, or held low |
| 5 V / 12 V | needs a level shifter |

**Check the baud.** It is 9600 8N1. If you see garbage, the ESP is on the wrong
pin entirely — a wrong baud usually produces nothing rather than noise on a
single-wire bus.

**Check ground.** GND must be shared before anything else.

**Expect silence on some pins.** The controller only transmits when something
changes; an idle, untouched heater can be quiet for minutes. Press a button on
the panel and watch.

---

## Frames appear but nothing decodes

The decoder looks for this exact prefix:

```
01 10 30 00 00 04 08
```

If your firmware revision differs, the prefix may too. Log the raw bytes and
compare — the register start (`0x3000`) and function (`0x10`) are the stable parts.

---

## No Tuya traffic (Tier 2)

**Is the module really removed?** If BT3L's pin 16 is still connected, it fights
the ESP's TX and the MCU sees garbage.

**Did init complete?** The `tuya` component waits for a heartbeat from the
controller, which it sends at its own boot. With the ESP powered from the heater,
both boot together and the heartbeat can be missed.

Look for:

```
[C][tuya]: Datapoint 1: switch (value: ON)
```

If absent, power-cycle the **heater** while the ESP stays up.

**Wiring swapped?** ESP RX must go to the MCU's TX (pad 15), ESP TX to the MCU's
RX (pad 16). Crossed, not straight.

---

## Entity resets to Manual / P1 on reboot

The controller cannot be asked for its state, so the ESP restores its own copy
from flash. If that copy is wrong, the UI is wrong until something changes.

Press a button on the panel — the controller mirrors the change onto Modbus and
the ESP follows immediately.

A related trap: template entities publish their restored state during setup,
which would send a datapoint write and stomp the heater. `dp_suppress` starts
`true` and is cleared a few seconds after boot for exactly that reason.

---

## Prime stops after a second

Expected. Prime is a function with its own timeout; the controller ends it on its
own after roughly one to four seconds.

`Prime Duration` is only a backstop, and its restore is guarded: if the heater has
already left prime (or you changed mode during the wait), nothing is sent.

---

## Each change shows twice in HA history

Expected. The Tuya DP report arrives first, the Modbus mirror ~100 ms later. Both
are correct — it is redundant, not a race.

If it bothers you, drop the Modbus→entity block and keep the Modbus decoder purely
for logging.

---

## Fault Code shows a number

That is the DP21 bitmap decoded with the firmware's own priority order: 1–11.
`0` means clear. The mapping is on [Protocol-Tuya](Protocol-Tuya#dp21-fault-codes);
the human-readable names are not documented yet.

---

## Values look wrong / stale

Three sources must agree:

1. Tuya DP report
2. Modbus mirror
3. The ESP's stored globals

If one is out of step, the entity will flicker between two values — that is the
alarm working. Compare the `[modbus]` log line with the entity state.

---

## The ESP reboots when the heater starts

Power. In this build the ESP and the RF module run from the controller's 3.3 V
rail without issue, so a reboot usually means a wiring problem rather than an
undersized rail — check for a shared ground, a loose 3.3 V connection, or a long
thin supply wire. If it persists under Wi-Fi load, a separate supply with a
common ground is the fallback.

---

## Nothing works after flashing a new config

Check `secrets.yaml` exists with all five keys: `wifi_ssid`, `wifi_password`,
`ap_password`, `api_key`, `ota_password`. A missing secret fails at validation,
not at runtime.

---

## Tuya commands are ignored (and `init_state 0`)

`Initialization failed at init_state 0` means the Tuya component is waiting for a
heartbeat (`0x00`) from the MCU. On its own it does **not** mean the UART is dead —
check whether datapoint reports still arrive before chasing wiring.

If reads work but writes do nothing, the MCU is usually **latched**:

- it stops accepting commands after a flood of writes, a malformed frame, or a
  config change mid-session
- **power-cycle the heater controller** (not just the ESP) to clear it
- an ESP reboot or OTA reflash does **not** reset the MCU

Symptom pattern: `TX DP1 = 1` appears in the log, the panel does nothing, and the
problem survives any number of reflashes until the controller is power-cycled.
