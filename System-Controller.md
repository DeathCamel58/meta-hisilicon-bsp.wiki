# Overview

The system controller controls the operating mode from several aspects. To be specific, it controls the operating mode
of the system, monitors the system status, manages the key functions of the system, and configures some functions of
peripherals.

From what I've seen, the offset of these registers are the same across all chips. However, many chips implement
additional registers as well.

## Register Address by SoC

| CPU Name                | Start Address | End Address  |
|-------------------------|---------------|--------------|
| Hi3511/Hi3512           | `0x101E0000`  | `0x1001EFFF` |
| Hi3515                  | `0x20050000`  | `0x2005FFFF` |
| Hi3516                  | `0x20050000`  | `0x2005FFFF` |
| Hi3516CV300             | `0x12020000`  | `0x1202FFFF` |
| Hi3518                  | `0x20050000`  | `0x2005FFFF` |
| Hi3519V100              | `0x12020000`  | `0x1202FFFF` |
| Hi3520                  | `0x20050000`  | `0x2005FFFF` |
| Hi3520D/Hi3515A/Hi3515C | `0x20050000`  | `0x2005FFFF` |
| Hi3531                  | `0x20050000`  | `0x2005FFFF` |
| Hi3535                  | `0x20050000`  | `0x2005FFFF` |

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

*NOTE*: U-Boot supports the following SoC's, but I can't find the datasheets for them, so I can't verify if they use the
same offset, registers, etc. If I could verify this, I could take my driver below, send it upstream, and enable
automatic chip identification on those devices.

* Hi3660
* Hi3798CV200
* Hi3798MV200 <- Due to the `M` in this chip, it can't be stored the same way as the other chips in `SYSID1`.
* Hi6220

### Driver for determining chipid in U-Boot

<details>

<summary>Driver</summary>

```c
// SPDX-License-Identifier: GPL-2.0+

#include
<common.h>
#include
<dm.h>
#include
<soc.h>
#include
<common.h>
#include
<malloc.h>

#include
<asm/io.h>

// Ref: https://github.com/DeathCamel58/meta-hisilicon-bsp/wiki/System-Controller#system-id-registers

// Ref: https://github.com/DeathCamel58/meta-hisilicon-bsp/wiki/System-Controller#register-offsets
#define
SCSYSID0 0x0
#define
SCSYSID1 0x4
#define
SCSYSID2 0x8
#define
SCSYSID3 0xC

struct soc_hisilicon_plat
{
const char *family;
const char *revision;
};

/**
 * Returns the family of the chip. This is stored in SYSID1, SYSID2, and SYSID3 registers.
 * @param idreg1 The SYSID1 value
 * @param idreg2 The SYSID2 value
 * @param idreg3 The SYSID3 value
 */
static const char *get_family_string(u32 idreg1, u32 idreg2, u32 idreg3) {
char *buffer = (char *) malloc(8);

snprintf(buffer, 8, "Hi%02X%02X%X", idreg3, idreg2, ((idreg1 >> 0x4) & 0xF));

return buffer;
}

/**
 * Returns the revision of the chip. This is stored in SYSID1 register.
 * @param idreg0 The SYSID0 value
 * @param idreg1 The SYSID1 value
 */
static const char *get_rev_string(u32 idreg0, u32 idreg1) {
char *buffer = (char *) malloc(7);

snprintf(buffer, 7, "V%01X%02X", (idreg1 & 0xF), idreg0);

return buffer;
}

static int soc_hisilicon_get_family(struct udevice *dev, char *buf, int size) {
struct soc_hisilicon_plat *plat = dev_get_plat(dev);

snprintf(buf, size, "%s", plat->family);

return 0;
}

static int soc_hisilicon_get_revision(struct udevice *dev, char *buf, int size) {
struct soc_hisilicon_plat *plat = dev_get_plat(dev);

snprintf(buf, size, "%s", plat->revision);

return 0;
}

static const struct soc_ops soc_hisilicon_ops = {
.get_family = soc_hisilicon_get_family,
.get_revision = soc_hisilicon_get_revision,
};

int soc_hisilicon_probe(struct udevice *dev) {
struct soc_hisilicon_plat *plat = dev_get_plat(dev);
u32 idreg0, idreg1, idreg2, idreg3;
void *idreg_addr;

idreg_addr = dev_read_addr_ptr(dev);
if (!idreg_addr)
return -EINVAL;

idreg0 = readl(idreg_addr + SCSYSID0);
idreg1 = readl(idreg_addr + SCSYSID1);
idreg2 = readl(idreg_addr + SCSYSID2);
idreg3 = readl(idreg_addr + SCSYSID3);

plat->family = get_family_string(idreg1, idreg2, idreg3);
plat->revision = get_rev_string(idreg0, idreg1);

return 0;
}

static const struct udevice_id soc_hisilicon_ids[] = {
{
.compatible = "hisilicon,hi3511-chipid"
},
{
.compatible = "hisilicon,hi3512-chipid"
},
{
.compatible = "hisilicon,hi3515-chipid"
},
{
.compatible = "hisilicon,hi3515a-chipid"
},
{
.compatible = "hisilicon,hi3515c-chipid"
},
{
.compatible = "hisilicon,hi3516-chipid" },
{
.compatible = "hisilicon,hi3516cv300-chipid"
},
{
.compatible = "hisilicon,hi3518-chipid"
},
{
.compatible = "hisilicon,hi3520-chipid"
},
{
.compatible = "hisilicon,hi3520d-chipid"
},
{
.compatible = "hisilicon,hi3531-chipid"
},
{
.compatible = "hisilicon,hi3535-chipid"
},
//        { .compatible = "hisilicon,hi3660-chipid" },
//        { .compatible = "hisilicon,hi3798cv200-chipid" },
//        { .compatible = "hisilicon,hi3798mv200-chipid" }, // TODO: Figure out how the MV200 stores the chip id, as `M` isn't valid hex
//        { .compatible = "hisilicon,hi6220-chipid" },
{
}
};

U_BOOT_DRIVER(soc_hisilicon) = {
.name           = "soc_hisilicon",
.id             = UCLASS_SOC,
.ops        = &soc_hisilicon_ops,
.of_match       = soc_hisilicon_ids,
.probe          = soc_hisilicon_probe,
.plat_auto    = sizeof(struct soc_hisilicon_plat),
};
```

</details>

<details>

<summary>Device Tree Node</summary>

```c
chipid@20050ee0 {
    compatible = "hisilicon,hi3520d-chipid"; // Or another compatible string in the driver
    reg = <0x20050ee0 0x10>;
};
```

</details>

<details>

<summary>Device Tree Child Node</summary>

```c
sysctl: system-controller@20050000 {
    compatible = "hisilicon,hi3520d-sysctrl", "syscon", "simple-mfd";
    reg = <0x20050000 0x1000>;
    #address-cells = <1>;
    #size-cells = <1>;
    ranges = <0x0 0x20050000 0x1000>;

    chipid@ee0 {
        compatible = "hisilicon,hi3520d-chipid"; // Or another compatible string in the driver
        reg = <0xee0 0x10>;
    };
};
```

</details>