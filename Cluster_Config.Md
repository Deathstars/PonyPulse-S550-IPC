# S550 digital cluster configuration in FORScan

This reference covers the **PonyPulse Beta 3** instrument cluster (IPC, module `720`), final build `Beta3B`. The firmware reads one As-Built bit for transmission type and another for the primary speedometer unit.

This reference comes from static inspection of the Beta 3 JF and JD firmware. See [camera and speed-limit settings](README.md#speed-limit-signs-and-forscan) for the separate IPMA module.

## As-Built settings

| Setting | FORScan row | Data byte | Bit | Mask | Bit clear (0) | Bit set (1) |
| --- | --- | --- | --- | --- | --- | --- |
| Transmission type | `720-03-02` | First | 1 | `0x02` | Automatic | Manual |
| Primary speedometer unit | `720-04-02` | Third | 7 | `0x80` | MPH | km/h |

Count data bytes from the left starting at 1. Within each byte, bit 0 is the least significant bit. In the patterns below, `*` marks the hex digit containing the relevant bit. Each of these rows contains three data bytes followed by a one-byte checksum.

### Transmission · `720-03-02` · `x*xx xxxx`

Read bit 1 of the first data byte. For example, `D8` means automatic and `DA` means manual. Both examples have the same values for the other seven bits.

### Speedometer · `720-04-02` · `xxxx *xxx`

Read bit 7 of the third data byte. For example, `12` means MPH and `92` means km/h. The cluster uses this bit to select the factory speedometer calibration and the primary digital speed unit. The secondary digital readout receives the opposite unit. A separate setting selects the full-scale range within each unit system.

**Preserve the other bits.** The example bytes depend on the vehicle's other settings. The final byte of each row is a checksum and must match the row data.

## Saved Mustang GT configuration

The November 29, 2026 FORScan IPC backup for the 2021 Mustang GT contains the following rows. Both checksums passed validation.

| FORScan row | Saved value | Relevant byte | Mask result | Interpretation |
| --- | --- | --- | --- | --- |
| `720-03-02` | `DA18 001E` | `DA` | `0xDA & 0x02 = 0x02` | Manual |
| `720-04-02` | `5553 9267` | `92` | `0x92 & 0x80 = 0x80` | km/h |

The decoded settings match the vehicle. The checksum bytes are `1E` and `67`, respectively.

## Firmware evidence

### JF companion processor

The [JF firmware](Firmware/MR3T-14C026-JF.VBF) uses a configuration lookup table at `0x98C08`. The routine at `0x3312E` indexes the table in eight-byte steps, reads the indicated RAM byte, applies the mask and shifts the result before comparing it with the requested value.

| Firmware detail | Transmission | Speed units |
| --- | --- | --- |
| Internal configuration ID | `0x85` | `0xAE` |
| Lookup table entry | `0x99030` | `0x99178` |
| Entry bytes, big-endian | `4000042D 02 01 0000` | `40000437 80 07 0000` |
| Configuration RAM address | `0x4000042D` | `0x40000437` |
| Diagnostic identifier (DID) | `DE02` | `DE03` |
| DID payload offset, zero-based | `5` | `7` |
| Firmware decision address | `0x333C2` | `0x44294` |

The DID entries at `0x9CC30` and `0x9CC40` identify two eight-byte blocks. The read routine at `0x33022` maps block 3 to RAM starting at `0x40000428` and block 4 to `0x40000430`. FORScan puts the first five data bytes of each block in row 01. That places payload offset 5 in the first byte of row 02 and offset 7 in the third byte of row 02.

The project's IPC block reader and FORScan row formatter document the same DID numbering and five-byte row layout.

### JD display application

The [JD application](Firmware/MR3T-14C088-JD.VBF) receives these settings from JF over the cluster's internal SBUS. The bit positions in the SBUS messages differ from the As-Built masks above. SBUS byte offsets below start at zero.

| Signal | JF output | JD decoding and Ford variable names |
| --- | --- | --- |
| Transmission | `SBUS_HMI_CONFIG_DATA`, byte 3, bit 6 | At `0x0824635E`, JD tests `0x40` and publishes `vehicle_transmission_type_config` and `vehicle_config_type_of_trans`. Automatic maps to 114 and manual to 115. |
| Factory units | `SBUS_HMI_CONFIG_DATA`, byte 3, bit 4 | At `0x082462E4`, JD extracts the bit for `vehicle_config_ic_plant_units`. |
| Primary digital speed | Major gauge record, bit 41 | At `0x08248A70`, JD reads `vehicle_digital_speed_unit`. Zero means MPH and one means km/h. |
| Secondary digital speed | Major gauge record, bit 51 | At `0x08248AA0`, JD reads `vehicle_sec_digital_speed_unit`. JF supplies the opposite unit. |

The transmission input definition, manual transmission enum and major gauge payload definition also document the display-side values.

## Scope and confidence

Confidence is high for this build. Static inspection traced both settings from the JF configuration table to the JD display application. The five firmware files matched the [Beta 3 release checksums](Firmware/SHA256SUMS). See the [release guide](README.md) for build identification.

No emulator or vehicle was used for this review. No firmware or vehicle configuration was changed. The saved backup confirms the manual and km/h combination. The other combinations were identified from code and were not tested on hardware.
