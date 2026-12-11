# SPEED_CELL

Bluetooth LE protocol of the adidas miCoach SPEED_CELL 2 shoe sensor, including the offline session download used by the miCoach MultiSport app.

## Hardware

| | |
|---|---|
| Product | adidas miCoach SPEED_CELL 2, Bluetooth Smart |
| Also known as | Garmin Adidas ASC2 |
| Origin | OEM version of a Garmin footpod |
| Manufacturer | Dynastream Innovations Inc. (Garmin subsidiary, developer of ANT) |
| FCC ID | [O6R02162](https://fccid.io/O6R02162) |

The Dynastream origin explains why the offline transfer is ANT-FS carried over GATT.

Status: reconstructed from the Android application binaries (see [Sources](docs/07-sources.md)). **Not yet verified against hardware.**

## Summary

- Live data: standard Running Speed and Cadence profile (0x1814 / 0x2A53).
- Offline data: **ANT-FS** tunnelled over a vendor GATT service (`0x2000`). The ANT broadcast, acknowledged and burst message types are mapped onto separate characteristics.
- Default ANT-FS passkey: ASCII `SpeedCell2`.
- Stored sessions are **FIT** activity files (file type 4) and activity summaries (file type 20).

## Documents

| # | Document |
|---|---|
| 1 | [Discovery and GATT layout](docs/01-gatt.md) |
| 2 | [Live data (RSC)](docs/02-live-data.md) |
| 3 | [Burst transport over GATT](docs/03-burst-transport.md) |
| 4 | [ANT-FS session](docs/04-antfs-session.md) |
| 5 | [Directory and session files](docs/05-files.md) |
| 6 | [Upload: time, passkey, firmware](docs/06-upload.md) |
| 7 | [Sources and method](docs/07-sources.md) |

## Conventions

- Multi-byte integers are little-endian unless stated otherwise.
- `M→S`: phone (ANT-FS host, "master") to sensor (ANT-FS client, "slave"). `S→M`: the reverse.
- UUID16 values `0x2xxx` (below 0x2A00) use the vendor base `0000xxxx-7791-11e2-9452-f23c91aec05e`. Others use the Bluetooth SIG base.

## License

This work is licensed under [CC BY 4.0](LICENSE).

## Disclaimer

This is an independent description written for interoperability. It is not affiliated with or endorsed by adidas AG. "adidas", "miCoach" and "SPEED_CELL" are trademarks of adidas AG. "Garmin" and "ANT" are trademarks of Garmin Ltd. or its subsidiaries. The repository contains no code or binaries from the vendor applications.
