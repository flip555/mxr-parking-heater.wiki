# Modbus protocol

The controller talks to the burner over a **single-wire, half-duplex UART** using
**Modbus RTU**. It is the master and polls once per second.

This is the best source of live state: every settings change is mirrored onto the
bus, and the burner answers with telemetry.

- **9600 8N1**, 3.3 V logic
- CRC-16 (poly `0xA001`, init `0xFFFF`), low byte first
- **Listen only** — the controller owns the timing

---

## State write

Sent whenever power, mode, gear or setpoint changes, from the panel or from a
Tuya datapoint write.

```
01 10 30 00 00 04 08 31 28 01 01 00 00 00 00 A1 41
│  │  │     │  │  └─ 8 data bytes (4 registers)   └─ CRC
│  │  │     │  └──── byte count
│  │  │     └─────── register count
│  │  └───────────── start register 0x3000
│  └──────────────── function 0x10 = write multiple
└─────────────────── slave 1
```

### The state word (register 0x3000)

```
byte 0:  gear << 4 | (mode << 1) | power
byte 1:  setpoint + 16
```

`mode` is two bits:

| mode | meaning | UI |
|---|---|---|
| 0 | AC / thermostat | **Auto** |
| 1 | oil prime | Oil prime |
| 2 | gear | **Manual** |

So the low nibble is:

| Nibble | Mode | Power |
|---|---|---|
| `0x0` | Auto | off |
| `0x1` | Auto | on |
| `0x2` | Oil prime | off |
| `0x3` | Oil prime | on |
| `0x4` | Manual | off |
| `0x5` | Manual | on |

Examples from a real capture:

| Bytes | Gear | Mode | Power | Setpoint |
|---|---|---|---|---|
| `21 25` | P2 | Auto | on | 21 °C |
| `25 25` | P2 | Manual | on | 21 °C |
| `15 25` | P1 | Manual | on | 21 °C |
| `23 2C` | P2 | Oil prime | on | 28 °C |
| `12 29` | P1 | Oil prime | off | 25 °C |
| `20 29` | P2 | Auto | off | 25 °C |

Registers `0x3001`–`0x3003` observed as `0x0101 0x0000 0x0000`, not decoded.

---

## Poll

Once per second, unanswered without a burner:

```
01 03 40 00 00 0E D1 CE
│  │  │     │     └─ CRC
│  │  │     └─────── 14 registers
│  │  └───────────── start register 0x4000
│  └──────────────── function 3 = read holding registers
└─────────────────── slave 1
```

## Reply from the burner

Expected shape:

```
01 03 1C <28 bytes> <CRC>
```

### The open item

**The 14 registers at `0x4000` are not mapped.** They exist, the controller polls
them every second, but nothing answers until a burner is attached.

If you capture one, please open an issue with the hex and what the panel was
displaying at the time — that is the last unknown in the project.

---

## Telling the frames apart

Both start `01 03`. Look at what follows:

- poll → `40 00 00 0E`
- reply → `1C` (byte count for 28 bytes)

## Decoding tips

- Validate the CRC first. On a software UART this makes occasional corruption
  harmless — the next poll arrives in a second.
- Frames arrive in bursts; split on a ~20 ms gap.
- **Never transmit.** Modbus RTU has no collision handling on a shared pair; a
  second talker destroys both the poll and the reply.

Full reference: [protocol-modbus.md](https://github.com/flip555/mxr-parking-heater/blob/main/docs/protocol-modbus.md).
