# 7. Sources and method

## Binaries examined

| Package | Version | SHA-256 |
|---|---|---|
| `com.adidas.micoach.x_cell` (miCoach MultiSport) | 1.3.69e0832 | `9ec7c3d2835594dd6e13228b0f045d61cd917aa82bb340bde1d8102b80cc5d09` |
| `com.adidas.micoach` (miCoach Train & Run) | build of 2014-12-12 | `3c553f1e80b3295b6a3981e1a8ee1d64c9cbe643c5beac9c3d0b5001f296895d` |

Native libraries from MultiSport 1.3 (`lib/armeabi-v7a/`, built 2015-03-25):

| File | SHA-256 |
|---|---|
| `libmicoach-sensor-speedcell-controller-native.so` | `7a383eab64f41cab659a14a784ce0bb32210b94a0e2c62f9d5d9c2784ee50067` |
| `libmicoach-sensor-speedcell-native.so` | `44301b1401025e7813dd37d001dc118dbeb461e585bb117e30d46a6c4322bee3` |

The Train & Run build contains the Java side of the session transfer (`SC2SessionTransferController`) but not the native libraries, and this path is not wired up in that build. The MultiSport package name is confirmed by [adidasDigitalSports/MSA-GoogleFit](https://github.com/adidasDigitalSports/MSA-GoogleFit).

## Method

- Java/Dalvik code: decompiled with jadx 1.5.1.
- Native code: decompiled with Ghidra 11.2.1. The libraries export their function names (`requestLinkWithCallback`, `authenticateWithPasskey`, `writeFileDownloadRequest`, `handleIncomingSlaveBurst`, …). PIC string and GOT references were resolved manually.
- Message templates are exported read-only data symbols (`aucLinkMessage`, `ADIRequestDownloadFile`, `ADIRequestSetTime`, …). The values in this document are copied from them.

## Not verified

- Behaviour against a physical sensor.
- Meaning of the `0x2102` stop-session message (`61 00 00 00 00 08 01 00`) and of the ANT-FS mode request (`46 FF FF FF FF 00 43 02`) beyond their observed use.
- Use of characteristics `0x2001`, `0x2002`, `0x2103`, `0x2106`, `0x2109`.
