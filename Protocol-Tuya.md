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

> Not to be confused with the diesel-heater **`AA 55`** protocol used by Vevor /
- BYD units. Same sync bytes, reversed, completely different protocol.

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

| DP | Type | Meaning | Encoding |
|---|---|---|---|
| 1 | bool | power | 0 / 1 |
| 2 | value | setpoint | 4-byte BE, °C, no scaling |
| 3 | value | current temperature | known from a third-party mapping, unobserved |
| 4 | enum | mode | 0 gear (Manual), 1 AC (Auto), 2 oil prime |
| 5 | enum | gear | 0–4 → P1–P5 |
| 6 | enum | work state | values unknown |
| 7 | enum | temp unit convert | unknown |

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

`0x08` does **not** return the device state on this firmware. It returns one DP1
report plus this constant frame:

```
55 AA 00 07 00 08 00 07 00 04 00 AA 1B 00 05
```

- payload decodes to DP id `0`, type `7` — not a valid Tuya type
- checksum byte is `0x05`; the preceding bytes sum to `0xDE`
- byte-identical across every state change tested

A brute-force sweep of sum8, xor8 and CRC8 variants found no algorithm that
validates both this frame and a known-good DP1 frame. `0x10` (obtain DP cache) is
not implemented at all.

**Do not build on it.** Read state from the Modbus side instead:
[Protocol-Modbus](Protocol-Modbus).

---

## Writing a datapoint

```cpp
uint8_t len = (type == 2) ? 4 : 1;      // 4-byte value, otherwise 1
uint8_t f[16];
f[0]=0x55; f[1]=0xAA; f[2]=0x00; f[3]=0x06;
f[4]=0x00; f[5]=4+len;
f[6]=dp; f[7]=type; f[8]=0x00; f[9]=len;
for (int i=0;i<len;i++) f[10+i] = (val >> (8*(len-1-i))) & 0xFF;
uint8_t s=0; int n=10+len;
for (int i=0;i<n;i++) s+=f[i];
f[n]=s;
```

Full reference: [protocol-tuya.md](https://github.com/flip555/mxr-parking-heater/blob/main/docs/protocol-tuya.md).
