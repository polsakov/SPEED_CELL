# 6. Upload: time, passkey, firmware

## Upload procedure

1. **Upload request**, burst of 16 bytes:
   ```
   44 0A <index u16> <data length u32> 00 00 00 00 00 00 00 00
   ```
2. **Response** `44 8A <code>`:

   | Code | Meaning |
   |---|---|
   | 0 | OK |
   | 1 | Data file index does not exist |
   | 2 | Data file index exists but is not writable |
   | 3 | Not enough space |
   | 4 | Request invalid |
   | 5 | Not ready to upload |

3. If the code is 0, send **upload data** as a burst:
   ```
   44 0C 00 00 00 00 00 00 | data | 00 00 00 00 00 00 <crc16 u16>
   ```
   The CRC-16 covers `data` only, seed 0.
4. **Response** `44 8C <code>`: `0` means success.

## Setting the clock

Upload to index `0xFFFE`, 16 bytes of data:

```
03 00 00 01 <t u32> FF FF FF FF 00 00 00 00
```

`t` = Unix time − 631065600 (FIT epoch).

## Setting the passkey

Upload to index `0xFFFE`, 16 bytes of data:

```
06 00 00 02 01 00 10 00 <passkey, up to 8 bytes, zero-padded>
```

## Firmware update

Upload of the firmware image to index `2`.

## Reading the clock

Read `0x2A2B`:

| Offset | Size | Field |
|---|---|---|
| 0 | 2 | Year |
| 2 | 1 | Month |
| 3 | 1 | Day |
| 4 | 1 | Hours |
| 5 | 1 | Minutes |
| 6 | 1 | Seconds |

The vendor application interprets the value as UTC.
