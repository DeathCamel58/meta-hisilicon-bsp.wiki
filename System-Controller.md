# Overview

The system controller controls the operating mode from several aspects. To be specific, it controls the operating mode
of the system, monitors the system status, manages the key functions of the system, and configures some functions of
peripherals.

From what I've seen, the offset of these registers are the same across all chips. However, many chips implement
additional registers as well.

## System Control Register

Offset: `0x0`

This register stores some various stuff including the CPU mode control, remap status, timer reference clock settings,
and watchdog clock settings.

The configuration bits change based on the SoC, so look it up in your manual.

## System Reset Register

Offset: `0x4`

Writing any value to this register will cause a system reboot.

## Key Register Lock

Offset: `0x44`

Register for locking key system control registers. The key registers include `SC_CTRL` and `SYSSTAT`.

When `0x1ACC_E551` is written, the write permission for all registers is enabled; when any other value is written, the
write permission is disabled.

Read Values:

| Value         | Meaning                                     |
|---------------|---------------------------------------------|
| `0x0000_0000` | The write permission is enabled (unlocked). |
| `0x0000_0001` | The write permission is disabled (locked).  |

Reading this register returns the lock status but not the written value.

## System ID Registers

Offset: `0xEE0`

The system controller provides a chip ID register SC_SYSID. This register is a virtual 32-bit read-only register. It
consists of four 8-bit ID registers: SC_SYSID3, SC_SYSID2, SC_SYSID1, and SC_SYSID0. After the values of these four
registers are read and combined, the value of SC_SYSID, namely, 0x3518_0100, is obtained.

![Bit allocation of chip ID registers](https://github.com/DeathCamel58/meta-hisilicon-bsp/assets/37940282/1500c88d-4f02-49d3-8a6b-19e5c0eaa25d)

### Register offsets

| Register Name | Offset  | Description                                                                                                     |
|---------------|---------|-----------------------------------------------------------------------------------------------------------------|
| `SYSID0`      | `0xEE0` | From Hi3511: Reading this register returns 0xXX (XX represents the low-order part of the chip version number).  |
| `SYSID1`      | `0xEE4` | From Hi3511: Reading this register returns 0xXX (XX represents the high-order part of the chip version number). |
| `SYSID2`      | `0xEE8` | This is usually the chip model in the series. `0x20` would be a `HiXX20` chips.                                 |
| `SYSID3`      | `0xEEC` | I think this is the chip series. `0x35` would be all `Hi35XX` chips.                                            |

#### Register Values by SoC

| CPU Name                | `SYSID0`                 | `SYSID1`                 | `SYSID2` | `SYSID3` |
|-------------------------|--------------------------|--------------------------|----------|----------|
| Hi3511/Hi3512           | Manual just lists `0xXX` | Manual just lists `0xXX` | `0x11`   | `0x35`   |
| Hi3515                  | `0x00`                   | `0x01`                   | `0x15`   | `0x35`   |
| Hi3516                  | `0x00`                   | `0x01`                   | `0x16`   | `0x35`   |
| Hi3516CV300             | `0x00`                   | `0xC3`                   | `0x16`   | `0x35`   |
| Hi3518                  | `0x00`                   | `0x01`                   | `0x18`   | `0x35`   |
| Hi3519V100              | `0x00`                   | `0x01`                   | `0x19`   | `0x35`   |
| Hi3520                  | `0x00`                   | `0x01`                   | `0x20`   | `0x35`   |
| Hi3520D/Hi3515A/Hi3515C | `0x00`                   | `0x01`                   | `0x20`   | `0x35`   |
| Hi3531                  | `0x00`                   | `0x01`                   | `0x31`   | `0x35`   |
| Hi3535                  | `0x00`                   | `0x01`                   | `0x35`   | `0x35`   |