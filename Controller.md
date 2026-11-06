# Controller

The MXR 3M uses a five-key LCD controller. Photos and the numbered key below are
from the MXR 3M 3200 W manual (manuals.plus).

![MXR controller](images/mxr-controller.png)

![Controller key diagram](images/mxr-controller-key.png)

## Keys

| # | Key | Reachable from this project |
|---|---|---|
| 1 | On/off | **Yes** — RF (Tier 0) or Tuya DP1 (Tier 2) |
| 2 | Up | **Yes** — RF or Tuya DP2/DP5 depending on mode |
| 3 | OK | No — panel only |
| 4 | Down | **Yes** — RF or Tuya DP2/DP5 depending on mode |
| 5 | Settings | No — panel only |

In **Auto**, Up/Down change the setpoint. In **Manual**, they change the gear
(P1–P5). OK and Settings have no datapoint in the mapped set, which is why mode
changes come from the panel or the app rather than from the ESP in Tier 0.

## Display icons

| # | Icon | Meaning |
|---|---|---|
| 6 | Bluetooth | BLE module active |
| 7 | Plateau | Altitude compensation |
| 8 | Altitude | Elevation display |
| 9 | Low oil | Optional oil-level warning |
| 10 | Under-voltage | Supply below threshold |
| 11 | Parameter display | Numeric field (P1…, temperature) |
| 12 | Device operating | Running indicator |
| 13 | Settings | Settings mode |
| 14 | Time | Timer / runtime |
| 15 | Fuel pump | Pump active |
| 16 | Glow plug | Glow plug active |
| 17 | Power level | Fuel/battery bar |

## Connectors

![Controller connectors](images/mxr-controller-connectors.png)

The controller exposes two headers of interest:

- **COM** — Modbus A/B plus **3.3 V+** and **3.3 V−**. This is where Tier 1 and
  Tier 2 tap the bus, and where a separate 3.3 V feed can come from (with the
  caveat below).
- **Module header** — the BT3L footprint. Tier 2 removes the module and drives
  this header directly; the UART is on pads 15 (MCU TX) and 16 (MCU RX), with
  3.3 V on 8/9.

## Power

The controller runs **3.3 V logic**, which is what makes both approaches work:

- **Tier 0** — the ESP listens on the Modbus line and replays the remote's
  433 MHz frames
- **Tier 2** — the ESP replaces the BT3L module on the same 3.3 V UART

In this build the **ESP and the 433 MHz module both run from the controller's
3.3 V rail**, and it has been reliable — no separate supply is needed.

What does matter is a **common ground**. The one real failure was powering the
ESP from USB while its ground was not tied to the controller: the UART then looks
dead in both directions, even though the ESP itself is perfectly healthy.
