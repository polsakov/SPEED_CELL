# 2. Live data (RSC)

Characteristic `0x2A53`, standard Bluetooth SIG RSC Measurement:

| Offset | Size | Field | Present if |
|---|---|---|---|
| 0 | 1 | Flags: bit 0 stride length, bit 1 total distance, bit 2 walking/running | always |
| 1 | 2 | Instantaneous speed, 1/256 m/s | always |
| 3 | 1 | Instantaneous cadence, steps/min | always |
| 4 | 2 | Instantaneous stride length, 1/100 m | flags bit 0 |
| 4 or 6 | 3 | Total distance, 1/10 m (`uint24`) | flags bit 1 |

Note: the 2014 miCoach Train & Run application reads total distance as 4 bytes. This is incorrect per the specification.
