# MK60 family CAN bus DBCs

CAN database (DBC) files for BMW ABS/DSC modules built on the Continental Teves MK60, MK60E1 and MK60E5. Each module has two files: one for PT-CAN (the vehicle/powertrain bus) and one for F-CAN (the chassis bus to the yaw/acceleration sensor cluster and steering-angle sensor). In every file, node `DSC` is the ABS module.

| File prefix | Module | Software ID | PT-CAN msgs | F-CAN msgs |
|---|---|---|---|---|
| `e46_mk60_dsc_*` | E46-generation non-M MK60 | `APPY2782.KC8` | 12 | 4 |
| `e46_m3_mk60_dsc_*` | E46 M3 ZCP MK60 | `AWPY3381.ZC4` | 12 | 4 |
| `e85_z4_mk60e5_dsc_*` | E85 Z4 road car, MK60E5 | `AN_RAE00026` | 15 | 5 |
| `e85_z4_gt3_mk60e5_dsc_*` | E85 Z4 GT3 race car, MK60E5 | `AN_BBF00038` | 20 | 4 |
| `e90_mk60e1_dsc_*` | E90 DSC81, MK60E1 | `AV_REL00270` | 40 | 16 |
| `e90_mk60e5_dsc_*` | E9x M3, MK60E5 | `AZ1RAE00008` | 48 | 32 |
| `e90_m3_gt4_mk60e5_dsc_*` | M3 GT4, MK60E5 (stock) | `AZ1BAE00012` | 48 | 32 |
| `e90_m3_gt4_mk60e5_dsc_development_*` | M3 GT4 with logging patches | `AZ1BAE00012` + patches | 48 | 32 |

## Notes

- **The E46, E46 M3 and E85 Z4 road-car modules use the E46-generation bus matrix** (ASC1 `0x153`, ASC2 `0x1F0`, ASC3 `0x1F3`). They send nothing until the engine frame `0x329` reports a valid CAN level (byte 0 = `0x11`, or `0x36` on the E46 modules). If you bench a module, you have to send that frame.
- The E46 M3 module has the same CAN tables as the E46 non-M, so its messages and signals are the same.
- The E9x modules (MK60E1 and MK60E5) use the E9x matrix. The M3 GT4 stock software matches the E9x M3 except `0x308` and one constant field in `0x19E`.
- The `development` GT4 files describe firmware patched to log ABS internals (reference speed, modelled wheel pressures, valve commands and so on) at 10 ms. The message comments tag every changed frame `[DEV ADDED]` or `[DEV CHANGED]`.
- The files come from the decompiled firmware, not from bus captures. Fields without an established scaling are left raw.
- Signals are little-endian (Intel), with bytes and bits numbered from 0. All the buses run at 500 kbit/s.