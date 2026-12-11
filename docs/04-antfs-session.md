# 4. ANT-FS session

The sensor is the ANT-FS client and the phone is the host. Command and response layouts follow the ANT-FS technical specification. Only the values observed in the vendor implementation are listed here.

## Sequence

```
M→S 0x2102  61 00 00 00 00 08 01 00        stop current session (write w/o response)
            -- wait 15 s --
M→S 0x2104  46 FF FF FF FF 00 43 02        request ANT-FS mode
S→M 0x2101  43 ..                          beacon (repeated)
M→S 0x2104  44 02 00 07 00 00 00 00        LINK            (state = Link)
M→S ...     authentication                 (state = Authentication)
M→S ...     download / upload / ping       (state = Transport)
```

## Beacon (0x2101)

| Offset | Field |
|---|---|
| 0 | `0x43` |
| 1 | Status byte 1 |
| 2 | Status byte 2: bits 0–3 = client state |
| 3 | Authentication type |
| 4–7 | Device descriptor / host serial |

Client state: `0` Link, `1` Authentication, `2` Transport, `3` Busy.

The host reacts to the beacon state:

| State | Action |
|---|---|
| 0 | Send LINK, once |
| 1 | Authenticate, once, according to the authentication type |
| 2 | Send pending download or upload requests |
| 3 | Wait; requests stay queued |

## Link

`0x2104`: `44 02 00 07 00 00 00 00`. The fields follow the ANT-FS LINK command; the vendor host sends `00` and `07` in bytes 2–3.

## Authentication

**Type 0 (pass-through).** `0x2104`: `44 04 00 00 00 00 00 00`.

**Type 3 (passkey).**

1. Burst (24 bytes): `44 04 01 00 00 00 00 00` followed by 16 bytes of passkey buffer. This is the request-serial step.
2. The response begins with `44 84`. If `byte[2] == 0x00`, the host sends a burst (24 bytes): `44 04 03 10 00 00 00 00` followed by the 16-byte passkey.
3. On success, the beacon moves to state 2.

Default passkey: ASCII `SpeedCell2`, zero-padded to 16 bytes. The host sets it before entering ANT-FS mode.

## Download request

A single pre-framed burst packet is written with response to `0x2108`:

```
F0 00 | 44 09 <index u16> <offset u32 = 0> 00 01 <crc seed u16 = 0> <max block u32 = FFFFFFFF>
```

The first two bytes are the burst header: `0x80|0x40|0x20`, length 16, sequence 0. The download request fields follow it.

## Download response

The response arrives on `0x2105`. The accumulated ANT-FS response buffer starts at the `44 89` frame:

| Offset | Size | Content |
|---|---|---|
| 0 | 16 | Response header (`44 89`, response code, remaining length, data offset, file size) |
| 16 | n − 24 | File data |
| n − 8 | 6 | Padding |
| n − 2 | 2 | CRC-16 of the file data, seed 0 |

The vendor host accepts the file only if `n > 24` and the CRC matches.

## Ping

`0x2104`: `44 05 00 00 00 00 00 00`.

## Disconnect

`44 03 01 00 00 00 00 00`. The template is present in the vendor library but is not referenced.

## Response codes accumulated by the host

| Byte 1 | Response |
|---|---|
| 0x84 | Authentication |
| 0x89 | Download |
| 0x8A | Upload request |
| 0x8C | Upload data |
