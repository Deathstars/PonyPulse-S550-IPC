# PonyPulse Beta 3b · FORScan transmission and speed units

This guide covers the [JF](Firmware/MR3T-14C026-JF.VBF) and [JD](Firmware/MR3T-14C088-JD.VBF) firmware in [PonyPulse Beta 3b](README.md). The hardware observations below come from earlier tests. Beta 3b has only been tested in simulation. For speed-limit signs, see [IPMA settings](README.md#speed-limit-signs-and-forscan).

## As-Built settings

Open **FORScan → IPC Module configuration (AS BUILT format)**. Back up the original rows. Change only the listed bit, verify the checksum and read the row back.

| Setting | IPC row | Data byte | Bit / mask | Clear | Set |
| --- | --- | --- | --- | --- | --- |
| Transmission | `720-03-02` | First | 1 / `0x02` | Automatic | Manual |
| Primary speed | `720-04-02` | Third | 7 / `0x80` | MPH | km/h |

Count bytes from the left. Bit 0 is the least significant bit. Each row has three data bytes and a checksum. Example bytes depend on the car.

- **Transmission** tells the cluster which gearbox is fitted. Example bytes are `D8` for automatic and `DA` for manual.
- **Speed units** select the factory speedometer calibration and primary digital unit. Example bytes are `12` for MPH and `92` for km/h. The secondary readout uses the opposite unit. Full-scale range is separate.

The 2021 GT backup confirms manual (`DA18 001E`) and km/h (`5553 9267`). Both checksums passed. Automatic and MPH were identified in code and remain unverified on hardware.

## Firmware evidence

JF reads an eight-byte entry from the table at `0x98C08` using routine `0x3312E`. JD receives the result over SBUS.

| Field | Transmission | Speed units |
| --- | --- | --- |
| Configuration ID | `0x85` | `0xAE` |
| JF entry | `0x99030` | `0x99178` |
| Entry bytes | `4000042D 02 01 0000` | `40000437 80 07 0000` |
| Diagnostic ID / offset | `DE02` / 5 | `DE03` / 7 |
| JF decision | `0x333C2` | `0x44294` |
| SBUS configuration | Byte 3, bit 6 | Byte 3, bit 4 |
| JD decoder | `0x0824635E` | `0x082462E4` |

Diagnostic and SBUS offsets start at zero. FORScan puts the first five data bytes in row 01. Offsets 5 and 7 therefore map to the first and third bytes of row 02.

JD uses 114 for automatic and 115 for manual. It reads primary and secondary speed units from major gauge bits 41 and 51 at `0x08248A70` and `0x08248AA0`.
