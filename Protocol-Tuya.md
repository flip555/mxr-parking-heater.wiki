# Tuya protocol

The controller speaks the standard **Tuya MCU serial protocol**. The BT3L was a
bridge: Tuya BLE to the phone, this protocol to the heater.

- **9600 8N1**, 3.3 V logic
- Heartbeat from the controller every 15 s

---

## Frame

```
55 AA | version | command | len_hi len_lo | payload | checksum
```

- `version` = `0x00`
- `len` is big-endian
- **checksum** = sum of all preceding bytes, mod 256

Confirmed in firmware (`FUN_00004820`), which writes exactly these bytes and
appends the sum.

> Not the diesel-heater **`AA 55`** protocol used by Vevor / BYD units. Same sync
> bytes, reversed order, completely different protocol.

---

## Commands

| Code | Meaning | Direction |
|---|---|---|
| `0x00` | heartbeat | MCU → module |
| `0x01` | product info | MCU → module |
| `0x02` | conf query | bidirectional |
| `0x03` | wifi state | module → MCU |
| `0x04` | reset | MCU → module |
| `0x06` | datapoint write | module → MCU |
| `0x07` | datapoint report | MCU → module |
| `0x08` | datapoint query | module → MCU *(reply broken here)* |

---

## Datapoints

Read from the firmware's own table at flash `0x59aa` — eight `[id, type]` entries:

| DP | Type | Meaning |
|---|---|---|
| 1 | bool | power |
| 2 | value | setpoint (°C, 4-byte BE) |
| 3 | value | current temperature *(presumed; never observed)* |
| 4 | enum | `0` gear (UI: **Manual**), `1` AC (UI: **Auto**), `2` oil prime |
| 5 | enum | gear `0`–`4` → P1–P5 |
| 11 | enum | work state |
| 13 | enum | constant `1` in the report path |
| 21 | bitmap | **fault flags** |

Type values: `0` raw, `1` bool, `2` value, `3` string, `4` enum, `5` bitmap.

> A third-party Tuya BLE mapping claims **DP6** = work state and **DP7** =
> temperature unit. Neither exists on this controller. Ignore them.

### DP21 fault codes

The firmware decodes the bitmap into one fault index, in this priority order:

| Bit | Code |
|---|---|
| 0x1 | 1 |
| 0x2 | 2 |
| 0x4 | 3 |
| 0x8 | 4 |
| 0x10 | 5 |
| 0x20 | 6 |
| 0x40 | 7 |
| 0x800 | 8 |
| 0x80 | 11 |
| 0x100 | 9 |
| 0x200 | 10 |

`0x800` outranks `0x80` deliberately — vendor priority.

---

## Payload builders (from firmware)

| Helper | Frame it emits |
|---|---|
| `FUN_00005280` | type 1, len 1 (bool) |
| `FUN_000053fc` | type 2, len 4, big-endian |
| `FUN_000052e4` | type 4, len 1 (enum) |
| `FUN_00005338` | type 5, variable length (bitmap) |

The report-all (`FUN_000046b0`) sends DP1, 2, 3, 4, 5, 11, 13 and 21 in that order.

---

## Captured frames

```
heartbeat   55 AA 00 00 00 01 01 01
product     55 AA 00 01 00 0D 76 6D 64 69 7A 61 6D 61 31 2E 30 2E 30 53   "vmdizama1.0.0"

DP1 off     55 AA 00 07 00 05 01 01 00 01 00 0E
DP1 on      55 AA 00 07 00 05 01 01 00 01 01 0F
DP2 = 24    55 AA 00 07 00 08 02 02 00 04 00 00 00 18 2E
DP4 = 1     55 AA 00 07 00 05 04 04 00 01 01 15
DP5 = 3     55 AA 00 07 00 05 05 04 00 01 03 18

write DP1=1 55 AA 00 06 00 05 01 01 00 01 01 0E
write DP2=18 55 AA 00 06 00 08 02 02 00 04 00 00 00 12 28
```

---

## The read-all is broken

`0x08` does **not** return the device state on this firmware. It answers with one
DP1 report plus a constant malformed frame:

```
55 AA 00 07 00 08 00 07 00 04 00 AA 1B 00 05
```

- payload decodes to DP id `0`, type `7` — not a valid Tuya type
- checksum byte is `0x05`; preceding bytes sum to `0xDE`
- byte-identical across every state change tested

A brute-force sweep of sum8, xor8 and CRC8 variants found no algorithm that
validates both this frame and a known-good DP1 frame. `0x10` (obtain DP cache) is
ignored entirely.

**Do not build on it.** Read state from [Modbus](Protocol-Modbus) instead.
