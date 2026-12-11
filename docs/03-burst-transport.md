# 3. Burst transport over GATT

ANT burst transfers are carried in 20-byte GATT writes and notifications.

## Packet format

| Offset | Size | Field |
|---|---|---|
| 0 | 1 | `flags | length` |
| 1 | 1 | Packet sequence number |
| 2 | ≤18 | Payload |

`flags` bits:

| Bit | Meaning |
|---|---|
| 0x80 | Last packet of the message |
| 0x40 | First packet of the message |
| 0x20 | End of segment (sender waits for acknowledgement) |

`length` (bits 0–4): number of payload bytes, including zero padding.

## M→S (0x2108)

- The message is split into 18-byte payloads. Sequence numbers start at 0.
- The first packet sets `0x40`.
- Packets with index 11, 22, 33, … set `0x20`. After sending one, the host stops and waits for a `0x210A` notification:
  - `len ≥ 5` and `byte[4] == 0x00`: continue with the next packet;
  - otherwise: abort the transfer.
- The last packet sets `0x80 | 0x20`. Its payload is zero-padded to a multiple of 8 bytes, and `length` includes the padding.
- Data packets are written without response. A message that fits in one packet may be written with response (see the download request in [4](04-antfs-session.md#download-request)).

## S→M (0x2105)

- The host keeps an expected sequence number, starting at 0. It increments after each accepted packet and wraps from 254 to 0.
- A packet whose `byte[1]` equals the expected number is accepted, and its payload (`byte[2..]`) is appended to the receive buffer. Otherwise it is rejected.
- On a packet with `0x20` set, the host writes to `0x2107`:

  ```
  84 FF 80 <seq> <rejected> <next>
  ```
  `seq`: sequence number of the received packet. `rejected`: `00` accepted, `01` rejected. `next`: next expected sequence number.

- On a packet with `0x80` set, the message is complete.

## Reassembly into ANT frames

The completed receive buffer is processed as a sequence of 8-byte ANT burst frames. The first frame is the ANT-FS beacon (`0x43 …`). The following frames carry the ANT-FS response (`0x44 0x8X …`), which is accumulated from its first frame onward. See [4](04-antfs-session.md).

## CRC-16

ANT-FS (and FIT) CRC-16, nibble-table form, initial value `0x0000`:

```c
static const uint16_t crc_table[16] = {
  0x0000, 0xCC01, 0xD801, 0x1400, 0xF001, 0x3C00, 0x2800, 0xE401,
  0xA001, 0x6C00, 0x7800, 0xB401, 0x5000, 0x9C01, 0x8801, 0x4400
};

uint16_t crc16(uint16_t crc, const uint8_t *p, size_t n) {
  while (n--) {
    uint16_t t = crc_table[crc & 0xF];
    crc = (crc >> 4) & 0x0FFF;
    crc = crc ^ t ^ crc_table[*p & 0xF];
    t = crc_table[crc & 0xF];
    crc = (crc >> 4) & 0x0FFF;
    crc = crc ^ t ^ crc_table[(*p >> 4) & 0xF];
    p++;
  }
  return crc;
}
```
