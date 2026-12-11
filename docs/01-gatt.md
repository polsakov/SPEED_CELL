# 1. Discovery and GATT layout

## Advertising

A SPEED_CELL 2 is identified by both of:

- `0x1814` (Running Speed and Cadence) in the 16-bit service UUID list;
- Manufacturer Specific Data (AD type `0xFF`) beginning with company ID `0x00C3` (adidas AG), i.e. bytes `C3 00`.

Serial number: manufacturer data bytes `[2..5]`, read as a big-endian `uint32`. The vendor application displays the last six decimal digits.

## Services

| UUID | Service |
|---|---|
| 0x1814 | Running Speed and Cadence |
| 0x180F | Battery |
| 0x180A | Device Information |
| 0x2000 (vendor) | Data transfer (ANT-FS tunnel) |

## Characteristics used

| UUID | Name (vendor) | Dir. | Access | Use |
|---|---|---|---|---|
| 0x2A53 | RSC Measurement | S→M | notify | Live speed and cadence |
| 0x2A19 | Battery Level | S→M | read | |
| 0x2A26 | Firmware Revision | S→M | read | |
| 0x2A2B | Current Time | S→M | read | Sensor clock, see [6](06-upload.md#reading-the-clock) |
| 0x2001 | ChannelID | — | — | Present, not used |
| 0x2002 | SegmentSize | — | — | Present, not used |
| 0x2101 | SlaveBroadcast | S→M | notify | ANT-FS beacon |
| 0x2102 | MasterBroadcast | M→S | write w/o response | Session stop command |
| 0x2103 | SlaveAcknowledge | S→M | notify | Subscribed, not handled |
| 0x2104 | MasterAcknowledge | M→S | write | 8-byte ANT-FS commands |
| 0x2105 | SlaveBurst | S→M | notify | Burst data from the sensor |
| 0x2106 | SlaveBurstAcknowledge | S→M | notify | Subscribed, not handled |
| 0x2107 | SlaveBurstResponse | M→S | write | Segment acknowledgement for 0x2105 |
| 0x2108 | MasterBurst | M→S | write / write w/o response | Burst data to the sensor |
| 0x2109 | (unnamed) | — | — | Not used |
| 0x210A | MasterBurstResponse | S→M | notify | Segment acknowledgement for 0x2108 |

Before starting a transfer, the host enables the CCCD (`0x2902`) on `0x2101`, `0x2103`, `0x2105`, `0x2106` and `0x210A`. It writes `02 00` (indications) if the characteristic supports indications, otherwise `01 00` (notifications).

All writes are serialised: the host issues a new write only after the previous one completes.
