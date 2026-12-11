# 5. Directory and session files

## Directory (file index 0)

ANT-FS directory format: a 16-byte header, then 16-byte entries.

| Offset | Size | Field |
|---|---|---|
| 0 | 2 | File index |
| 2 | 1 | File data type (FIT = `0x80`) |
| 3 | 1 | FIT file type |
| 4 | 3 | Identifier / reserved |
| 7 | 1 | General flags |
| 8 | 4 | File size, bytes |
| 12 | 4 | Timestamp |

FIT file types used:

| Value | Meaning |
|---|---|
| 4 | Activity (recorded session) |
| 20 | Activity summary |

General flags:

| Bit | Meaning |
|---|---|
| 0x80 | Readable |
| 0x40 | Writable |
| 0x20 | Erasable |
| 0x10 | Archived (downloaded) |

## Session files

Session files are standard FIT files. The vendor parser is built on the Garmin FIT SDK and reads:

- `record`: `timestamp`, `speed`, `cadence`, `distance`, `cycles`, `total_cycles`, `speed_1s[]`, `compressed_speed_distance`;
- `event`: `timestamp`, `event`, `event_type`, `event_group`;
- `session`: `timestamp`, `event`, `event_type`, `event_group`.

Timestamps use the FIT epoch: 1989-12-31T00:00:00Z (Unix time 631065600).

The vendor parser rebases timestamps when the sensor clock has been reset by a battery change. It compares the sensor clock with the phone clock at synchronisation time.
