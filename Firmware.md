# Firmware

What the controller image actually does. Read out of a static dump — not inferred
from bus traffic.

## Getting the image

Read-only SWD, no erase, no option-byte writes:

```bash
openocd -f interface/stlink.cfg -f target/stm32f0x.cfg \
  -c "adapter speed 500" -c "init" -c "halt" \
  -c "dump_image mcu.bin 0x00000000 0x10000" -c "shutdown"
```

**Flash is only visible at the `0x00000000` alias** on this part — reads at
`0x08000000` fail. Dump 64 KB.

64 KB image, ~65 260 bytes used, `0xFF` padding after that. 125 functions, 7
strings; the only meaningful string is `vmdizama`.

## Function map

| Address | Role |
|---|---|
| `0x5058` | `main` — init + tick loop |
| `0x477c` | UART RX dispatcher |
| `0x50f0` | Tuya sync — hunts for `55 AA` |
| `0x4820` | Tuya frame builder `(cmd, len)` |
| `0x47f8` | UART byte transmitter |
| `0x32ec` | Modbus scheduler — poll or write every 10 ticks |
| `0x31f8` | Modbus request builder `(fn, reg, count)` |
| `0x30b8` | Modbus frame assembly + CRC |
| `0x3bc1` | Modbus UART ISR → `0x3360` byte state machine |
| `0x3360` | Modbus parser (validates function 3/6/0x10) |
| `0x46b0` | **report-all** — sends every DP |
| `0x3828` | Button handling and clamps |
| `0x3e84` | Settings menu |

## Tuya framing — confirmed

```c
DAT_100003fe = 0x55;  DAT_100003ff = 0xaa;
DAT_10000400 = 0;                 // version
DAT_10000401 = cmd;
DAT_10000402 = len >> 8;          // big-endian length
DAT_10000403 = len;
frame[len+7] = sum(frame, len+7-1);
send(frame, len+7);
```

## Datapoint table (flash `0x59aa`)

Eight `[id, type]` entries:

| DP | Type |
|---|---|
| 1 | bool |
| 2 | value |
| 3 | value |
| 4 | enum |
| 5 | enum |
| 11 | enum |
| 13 | enum |
| 21 | bitmap |

**Not** DP6/DP7 — a third-party mapping claims work state and temperature unit
there, but this firmware does not implement them.

## Report-all map (`0x46b0`)

```c
FUN_00005280(1,    DAT_100001a4);   // power
FUN_000053fc(2,    DAT_100001a6);   // setpoint
FUN_000053fc(3,    DAT_100001cc);   // DP3
FUN_000052e4(4,    DAT_100001a5);   // mode
FUN_000052e4(5,    DAT_100001a9);   // gear
FUN_000052e4(0xb,  DAT_10000186);   // work state
FUN_000052e4(0xd,  1);              // constant 1
FUN_00005338(0x15, _DAT_100001a0);  // fault bitmap
```

Payload builders: type 1/len 1, type 2/len 4 (big-endian), type 4/len 1,
type 5/variable.

**DP21 is the fault bitmap.** The menu code masks it bit by bit to pick a fault:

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

`0x800` outranks `0x80` deliberately.

**DP11 is work state** (compared against `3` in menu logic). **DP13 is a constant
`1`** — presence, not a value.

## Modbus packing — confirmed

`0x31f8` builds the `0x10` write payload:

```c
f[0] = (count & 0x7f) << 1;                 // byte count
f[1] = a8 << 4 | a5 << 1 | a4;              // gear<<4 | mode<<1 | power
f[2] = a9 << 5 | a6 + 0x10;                 // flag<<5 | setpoint+16
f[3] = b6;
f[4] = b8;
```

Bit 5 of the setpoint byte is a separate flag, zero in all captured traffic — a
decoder should mask it rather than just subtracting 16.

## Persisted settings (`0x1000028c`)

| Address | Variable | Range |
|---|---|---|
| `0x1000028c` | `b6` | 0/1 |
| `0x10000290` | `b8` | 0/1 |
| `0x10000294` | `a9` | gear 0–4 |
| `0x10000298` | `b9` | 0–2 |

Loaded at boot, written back on change. Menu clamps: setpoint below `0x1e`
(**30 °C**), gear below 5, `b9` at 2.

## Timers

`0x1e4c` counts `_DAT_10000016` and wraps at 59 999 — a 60 000-count cycle. Same
function drives the LCD icons and segments, so it is the UI/status housekeeping
path.

## Still open

- **The 14 registers at `0x4000`.** The poll and the parser are confirmed; the
  per-register meanings are not recoverable from static analysis alone.
- **DP3** — `DAT_100001cc` is written from the setpoint variable in one path and
  zeroed at init in another. Either a display mirror or a decompiler conflation.

Both need a burner attached: capture the reply and correlate against the panel.
