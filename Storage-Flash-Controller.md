HiSilicon uses a custom storage flash controller. This is a controller that facilitates NAND data access over SPI.

The SDK uses a driver called `hisfc350` (same name for U-Boot and Linux) to drive this IP block.

**Note**: The data on this page is currently only accurate for the `Hi3520D`, as that's the primary focus of my
research.

The serial peripheral interface flash controller (SFC) is a SPI flash controller. The SFC provides an AHB slave
interface on the service side to control access to the SPI flash through the AHB channel and provides an AHB master
interface to read and write to the SPI flash in direct memory access (DMA) mode.

SFC application block diagram
![SFC application block diagram](https://github.com/DeathCamel58/meta-hisilicon-bsp/assets/37940282/7148f702-59df-4fc6-9877-077828c277e9)

## Performing an Operation

<details>

<summary>How to read flash memory by using registers in query mode.</summary>

![Reading flash memory](https://github.com/DeathCamel58/meta-hisilicon-bsp/assets/37940282/04954281-704e-4065-ad1a-6525212bc89f)

</details>

<details>

<summary>How to write flash memory by using registers in interrupt mode.</summary>

![Writing flash memory](https://github.com/DeathCamel58/meta-hisilicon-bsp/assets/37940282/a79ba5aa-347b-4be7-8e59-452d97414203)

</details>

<details>

<summary>How to execute other operations in register mode.</summary>

![Other Operations](https://github.com/DeathCamel58/meta-hisilicon-bsp/assets/37940282/cff4a592-05b7-4ea0-b8ab-fe021abcb3cf)

</details>

## Register Address by SoC

| CPU Name                | Start Address                          | End Address                            |
|-------------------------|----------------------------------------|----------------------------------------|
| Hi3511/Hi3512           | Couldn't find, may not be on this chip | Couldn't find, may not be on this chip |
| Hi3515                  | Couldn't find, may not be on this chip | Couldn't find, may not be on this chip |
| Hi3516                  | `0x10010000`                           | `0x1001FFFF`                           |
| Hi3516CV300             | Couldn't find, may not be on this chip | Couldn't find, may not be on this chip |
| Hi3518                  | `0x10010000`                           | `0x1001FFFF`                           |
| Hi3519V100              | Couldn't find, may not be on this chip | Couldn't find, may not be on this chip |
| Hi3520                  | Couldn't find, may not be on this chip | Couldn't find, may not be on this chip |
| Hi3520D/Hi3515A/Hi3515C | `0x10010000`                           | `0x1001FFFF`                           |
| Hi3531                  | `0x10010000`                           | `0x1001FFFF`                           |
| Hi3535                  | `0x10010000`                           | `0x1001FFFF`                           |

## Register Overview

| Address      | Register                                    | Description                                         |
|--------------|---------------------------------------------|-----------------------------------------------------|
| 0x0100       | [GLOBAL_CONFIG](#GLOBAL_CONFIG)             | Global configuration                                |
| 0x0110       | [TIMING](#TIMING)                           | Timing configuration                                |
| 0x0120       | [INT_RAW_STATUS](#INT_RAW_STATUS)           | Interrupt raw status                                |
| 0x0124       | [INT_STATUS](#INT_STATUS)                   | Masked interrupt status                             |
| 0x0128       | [INT_MASK](#INT_MASK)                       | Interrupt mask                                      |
| 0x012C       | [INT_CLEAR](#INT_CLEAR)                     | Interrupt clear                                     |
| 0x01F8       | [VERSION](#VERSION)                         | Version                                             |
| 0x01FC       | [VERSION_SEL](#VERSION_SEL)                 | Version selection                                   |
| 0x0200       | [BUS_CONFIG1](#BUS_CONFIG1)                 | Bus operation configuration                         |
| 0x0204       | [BUS_CONFIG2](#BUS_CONFIG2)                 | Bus configuration                                   |
| 0x0210       | [BUS_FLASH_SIZE](#BUS_FLASH_SIZE)           | Bus operation mapping size                          |
| 0x0218       | [BUS_BASE_ADDR](#BUS_BASE_ADDR)             | Bus mapping base address                            |
| 0x021C       | [BUS_ALIAS_ADDR](#BUS_ALIAS_ADDR)           | Bus mapping alias mapping base address              |
| 0x0240       | [BUS_DMA_CTRL](#BUS_DMA_CTRL)               | DMA operation control                               |
| 0x0244       | [BUS_DMA_MEM_SADDR](#BUS_DMA_MEM_SADDR)     | DMA DDR start address                               |
| 0x0248       | [BUS_DMA_FLASH_SADDR](#BUS_DMA_FLASH_SADDR) | DMA operation Flash start address                   |
| 0x024C       | [BUS_DMA_LEN](#BUS_DMA_LEN)                 | DMA operation transfer data length                  |
| 0x0250       | [BUS_DMA_AHB_CTRL](#BUS_DMA_AHB_CTRL)       | DMA operation AHB burst control                     |
| 0x0300       | [CMD_CONFIG](#CMD_CONFIG)                   | Command operation configuration                     |
| 0x0308       | [CMD_INS](#CMD_INS)                         | Command operation instruction                       |
| 0x030C       | [CMD_ADDR](#CMD_ADDR)                       | Command operation address                           |
| 0x0400 + 4xN | [CMD_DATABUF_N](CMD_DATABUF_N)              | Command operation data buffer register N (N = 0−15) |

These registers and addresses also seem to apply to the `Hi3518` as well. Maybe some other SoC's also use the same IP
block?

## Register Descriptions

### GLOBAL_CONFIG

`GLOBAL_CONFIG` is the global configuration register.

| Bits | Access | Name              | Description                                                                                                                                               |
|------|--------|-------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|
| `0`  | RW     | `mode`            | SPI mode configuration<br />`0`: Mode 0<br />`1`: Mode 3                                                                                                  |
| `1`  | RW     | `wp_en`           | Enable hardware write protection. The WP pin is forcible pulled down when the bit is set to 1<br />`0`: Disabled<br />`1`: Enabled                        |
| `2`  | RW     | `flash_addr_mode` | SPI address mode<br />`0`: 3-byte address mode (default)<br />`1`: 4-byte address mode<br />*Note*: The write operation is invalid when CMD.start is `1`. |

### TIMING

`TIMNG` is the timing configuration register.

| Bits    | Access | Name    | Description                                                                                                                          |
|---------|--------|---------|--------------------------------------------------------------------------------------------------------------------------------------|
| `12-14` | RW     | `tcsh`  | Set the CS hold time.<br />`0`-`7`: `n + 1` clock cycles                                                                             |
| `8-10`  | RW     | `tcss`  | Set the setup time of the CS.<br />`0`-`7`: `n + 1` clock cycles                                                                     |
| `0-3`   | RW     | `tshsl` | Indicates the deselect time of the CS. It is equal to the interval between two flash operations.<br />`0`-`15`: `n + 2` clock cycles |

SPI output timing
![SPI output timing](https://github.com/DeathCamel58/meta-hisilicon-bsp/assets/37940282/5714c06f-c049-4a11-b4ff-2ca12a089a1d)

### INT_RAW_STATUS

`INT_RAW_STATUS` is the interrupt raw status register

| Bits | Access | Name                      | Description                                                                                                                                 |
|------|--------|---------------------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| `1`  | RW     | `dma_done_int_raw_status` | Raw status of DMA operation done interrupt (not masked).<br />`0`: The operation is not complete<br />`1`: The operation is complete        |
| `0`  | RW     | `cmd_op_end_raw_status`   | Raw interrupt status of instruction operation end (not masked).<br />`0`: The operation is not complete<br />`1`: The operation is complete |

### INT_STATUS

`INT_STATUS` is the masked interrupt status register.

| Bits | Access | Name                  | Description                                                                                                                         |
|------|--------|-----------------------|-------------------------------------------------------------------------------------------------------------------------------------|
| `1`  | RW     | `dma_done_int_status` | Raw status of DMA operation done interrupt (masked).<br />`0`: The operation is not complete<br />`1`: The operation is complete    |
| `0`  | RW     | `cmd_op_end_status`   | Interrupt status of instruction operation end (masked).<br />`0`: The operation is not complete<br />`1`: The operation is complete |

### INT_MASK

`INT_MASK` is the interrupt mask register.

| Bits | Access | Name                  | Description                                                                         |
|------|--------|-----------------------|-------------------------------------------------------------------------------------|
| `1`  | RW     | `dma_done_int_mask`   | DMA operation done interrupt mask bit.<br />`0`: Masked<br />`1`: Not masked        |
| `0`  | RW     | `cmd_op_end_int_mask` | Instruction operation end interrupt mask bit.<br />`0`: Masked<br />`1`: Not masked |

### INT_CLEAR

`INT_CLEAR` is the interrupt clear register.

| Bits | Access | Name                 | Description                                                                                                                                                                                                                                                     |
|------|--------|----------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `1`  | RW     | `dma_done_int_clr`   | DMA done interrupt clear bit. Writing `1` to this bit clears `dma_done_status` and `dma_done_raw_status.`.<br />`0`: Not cleared<br />`1`: Cleared<br />*Note*: After a clear operation is completed, the bit returns to `0` automatically.                     |
| `0`  | RW     | `cmd_op_end_int_clr` | Instruction operation end interrupt clear bit. Writing `1` to this bit clears `cmd_op_end_status` and `cmd_op_end_raw_status`.<br />`0`: Not cleared<br />`1`: Cleared<br />*Note*: After a clear operation is completed, the bit returns to `0` automatically. |

### VERSION

`VERSION` is the version register.

This register contains the SFC version.

| Bits   | Access | Name      | Description            |
|--------|--------|-----------|------------------------|
| `0-31` | RW     | `version` | The SFC version number |

### VERSION_SEL

`VERSION_SEL` is the version selection register.

| Bits | Access | Name          | Description                                                                                                            |
|------|--------|---------------|------------------------------------------------------------------------------------------------------------------------|
| `0`  | RW     | `version_sel` | New and earlier version register group indication signal<br />`0`: Old register set<br />`1`: New version register set |

### BUS_CONFIG1

`BUS_CONFIG1` is the bus operation configuration register 1.

| Bits    | Access | Name              | Description                                                                                                                                                                                                                                                                                    |
|---------|--------|-------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `31`    | RW     | `rd_enable`       | Bus read control. The value `0` is returned when the bus reads data.<br />`0`: Disabled<br />`1`: Enabled                                                                                                                                                                                      |
| `30`    | RW     | `wr_enable`       | Bus write control. Ignore the bus write operation.<br />`0`: Disabled<br />`1`: Enabled                                                                                                                                                                                                        |
| `22-29` | RW     | `wr_ins`          | Read instruction                                                                                                                                                                                                                                                                               |
| `19-21` | RW     | `wr_dummy_bytes`  | Dummy byte of the bus write operation<br />`0`: No dummy byte<br />`1`: One dummy byte<br />...<br />`7`: Seven dummy bytes                                                                                                                                                                    |
| `16-18` | RW     | `wr_mem_if_type`  | Specifies the type of the SPI flash interface of the bus write operation<br />`0`: Standard SPI interface<br />`1`: Dual-Input/Dual-Output<br />`2`: Dual-I/O<br />`3`: Full DIO<br />`4`: Reserved<br />`5`: Quad-Input/Dual-Output<br />`6`: Quad-I/O<br />`7`: Full QIO                     |
| `8-15`  | RW     | `rd_ins`          | Read instruction                                                                                                                                                                                                                                                                               |
| `6-7`   | RW     | `rd_prefetch_cnt` | Clock cycle for prefetching data when the flash memory is accessed at a variable data length through the bus<br />`0`: No prefetch (default) <br />`1`: Prefetch the data in one clock cycle<br />`2`: Prefetch the data in two clock cycles<br />`3`: Prefetch the data in three clock cycles |
| `3-5`   | RW     | `rd_dummy_bytes`  | Dummy byte of the bus read operation<br />`0`: No dummy byte<br />`1`: One dummy byte<br />...<br />`7`: Seven dummy bytes                                                                                                                                                                     |
| `0-2`   | RW     | `rd_mem_if_type`  | Specifies the type of the SPI flash interface of the bus read operation<br />`0`: Standard SPI interface<br />`1`: Dual-Input/Dual-Output<br />`2`: Dual-I/O<br />`3`: Full DIO<br />`4`: Reserved<br />`5`: Quad-Input/Dual-Output<br />`6`: Quad-I/O<br />`7`: Full QIO                      |

### BUS_CONFIG2

`BUS_CONFIG2` configures register 2 for the bus operation mode.

I'm not too sure what this does, since both the `Hi3520D` and the `Hi3518` have all bits marked as `reserved`.

### BUS_FLASH_SIZE

`BUS_FLASH_SIZE` is the bus mapping size register.

| Bits   | Access | Name             | Description                                                                                                                                                                                                                                                                                                                                                                                                 |
|--------|--------|------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `8-11` | RW     | `flash_size_cs1` | Specifies the capacity of the SPI flash connected to chip select 1.<br />`0`: No SPI flash connected<br />`1`: 512 Kbits<br />`2`: 1 Mbit<br />`3`: 2 Mbits<br />`4`: 4 Mbits<br />`5`: 8 Mbits<br />`6`: 16 Mbits<br />`7`: 32 Mbits<br />`8`: 64 Mbits<br />`9`: 128 Mbits (default)<br />`10`: 256 Mbits<br />`11`: 512 Mbits<br />`12`: 1 Gbit<br />`13`: 2 Gbits<br />`14`: 4 Gbits<br />`15`: 8 Gbits |

### CS0_BUS_BASE_ADDR

`CS0_BUS_BASE_ADDR` is the bus mapping base address register.

*Note*: This register *does not* exist on the `Hi3518`. Likely due to the lack of a chip select on that SoC.

| Bits    | Access | Name                     | Description                                                                                                                                                               |
|---------|--------|--------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `16-31` | RW     | `cs0_bus_base_addr_high` | The flash memory is mapped to the system space address.<br />*NOTE*: I think this means something like "Set this to the memory address that you want NAND to be mapped to |

### CS1_BUS_BASE_ADDR

`CS1_BUS_BASE_ADDR` is the bus mapping base address register.

*Note*: This is `BUS_BASE_ADDR` on the `Hi3518`. Likely due to the lack of a chip select on that SoC.

| Bits    | Access | Name                     | Description                                                                                                                                                                                                                         |
|---------|--------|--------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `16-31` | RW     | `cs1_bus_base_addr_high` | The flash memory is mapped to the system space address.<br />*NOTE*: I think this means something like "Set this to the memory address that you want NAND to be mapped to<br />This is called `bus_base_addr_high` on the `Hi3518`. |

### BUS_ALIAS_ADDR

`BUS_ALIAS_ADDR` is the bus alias base address register.

| Bits    | Access | Name               | Description                                                                                                                                                                                   |
|---------|--------|--------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `16-31` | RW     | `flash_alias_addr` | The flash memory is mapped to the second base address of the system space.<br />*NOTE*: I think this means something like "Set this to the memory address that you want NAND to be mapped to` |

### BUS_DMA_CTRL

`BUS_DMA_CTRL` is the DMA control register.

| Bits | Access | Name     | Description                                                                                                                                                                                            |
|------|--------|----------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `4`  | RW     | `dma_cs` | Chip select<br />`0`: Use chip select 0<br />`1`: Use chip select 1<br />*Note*: On the `Hi3520D`, this is accurate. On the `Hi3518`, there isn't chip select capability, so this doesn't do anything. |
| `1`  | RW     | `rw`     | Indicates whether we're reading or writing data in the current operation<br />`0`: This is a write operation<br />`1`: This is a read operation                                                        |
| `0`  | RW     | `start`  | Instruction operation start<br />`0`: The previous operation is complete<br />`1`: Write to start the operation<br />*Note*: After the operation is completed, the bit returns to `0` automatically.   |

### BUS_DMA_MEM_SADDR

`BUS_DMA_MEM_SADDR` is the DMA DDR start address register.

This register should be set to the start address of RAM that you want to use for DMA.

| Bits   | Access | Name            | Description                                                                      |
|--------|--------|-----------------|----------------------------------------------------------------------------------|
| `0-31` | RW     | `dma_mem_saddr` | DMA DDR start address<br />*Note*: The start address **must** be 4 byte aligned. |

### BUS_DMA_FLASH_SADDR

`BUS_DMA_MEM_SADDR` is the DMA flash start address register.

This register should be set to the start address of NAND that you want to transact with.

| Bits   | Access | Name              | Description             |
|--------|--------|-------------------|-------------------------|
| `0-31` | RW     | `dma_flash_saddr` | DMA flash start address |

### BUS_DMA_LEN

`BUS_DMA_LEN` is the DMA transfer data length register.

| Bits   | Access | Name      | Description              |
|--------|--------|-----------|--------------------------|
| `0-29` | RW     | `dma_len` | DMA data transfer length |

### BUS_DMA_AHB_CTRL

`BUS_DMA_AHB_CTRL` is the DMA AHB burst control register.

| Bits | Access | Name        | Description                                             |
|------|--------|-------------|---------------------------------------------------------|
| `2`  | RW     | `incr16_en` | INC16 burst enable<br />`0`: Disabled<br />`1`: Enabled |
| `1`  | RW     | `incr8_en`  | INC8 burst enable<br />`0`: Disabled<br />`1`: Enabled  |
| `0`  | RW     | `incr4_en`  | INC4 burst enable<br />`0`: Disabled<br />`1`: Enabled  |

### CMD_CONFIG

`CMD_CONFIG` is the command configuration register.

| Bits    | Access | Name             | Description                                                                                                                                                                                                                                                                         |
|---------|--------|------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `17-19` | RW     | `mem_if_type`    | Specifies the type of the SPI flash interface in register command operation mode.<br />`0`: Standard SPI interface<br />`1`: Dual-Input/Dual-Output<br />`2`: Dual-I/O<br />`3`: Full DIO<br />`4`: Reserved<br />`5`: Quad-Input/Dual-Output<br />`6`: Quad-I/O<br />`7`: Full QIO |
| `9-14`  | RW     | `data_cnt`       | The length of data to read/write in the current operation<br />The length of the data is `N+1` bytes.                                                                                                                                                                               |
| `8`     | RW     | `rw`             | Indicates whether we're reading or writing data in the current operation<br />`0`: This is a write operation<br />`1`: This is a read operation                                                                                                                                     |
| `7`     | RW     | `data_en`        | Indicates whether there is data for the current operation<br />`0`: There isn't data<br />`1`: There is data                                                                                                                                                                        |
| `4-6`   | RW     | `dummy_byte_cnt` | Dummy byte in register command operation mode<br />`0`: No dummy byte<br />`1`: One dummy byte<br />...<br />`7`: Seven dummy bytes                                                                                                                                                 |
| `3`     | RW     | `addr_en`        | Indicates whether there is an address for the current operation<br />`0`: There isn't an address<br />`1`: There is an address                                                                                                                                                      |
| `1`     | RW     | `cs`             | Chip select<br />`0`: Use chip select 0<br />`1`: Use chip select 1<br />*Note*: On the `Hi3520D`, this is accurate. On the `Hi3518`, there isn't chip select capability, so this doesn't do anything.                                                                              |
| `0`     | RW     | `start`          | Instruction operation start<br />`0`: The previous operation is complete<br />`1`: Write to start the operation<br />*Note*: After the operation is completed, the bit returns to `0` automatically.                                                                                |

### CMD_INS

`CMD_INS` is the command instruction register.

| Bits  | Access | Name      | Description                                          |
|-------|--------|-----------|------------------------------------------------------|
| `0-7` | RW     | `reg_ins` | The address of flash memory that the operation uses. |

### CMD_ADDR

`CMD_ADDR` is the command address register.

| Bits   | Access | Name       | Description                                          |
|--------|--------|------------|------------------------------------------------------|
| `0-29` | RW     | `cmd_addr` | The address of flash memory that the operation uses. |

### CMD_DATABUF_N

`CMD_DATABUF_N` is the command data buffer register.

Register offset address is `0x400+4*N`. `N` can be `0`-`15`.

| Bits   | Access | Name            | Description                                                            |
|--------|--------|-----------------|------------------------------------------------------------------------|
| `0-31` | RW     | `cmd_databuf_n` | Data buffer N in the mode that the register accesses the flash memory. |

## My SFC driver

My custom (mostly working) driver. It can read NAND at any address currently (it uses DMA for larger transfers), but
writing data seems to write corrupted data at times.

<details>

<summary>Driver Code for U-Boot</summary>

```c
#include <dm.h>
#include <errno.h>
#include <spi.h>
#include <spi-mem.h>
#include <asm/io.h>
#include <asm/arch/periph.h>
#include <clk.h>
#include <bouncebuf.h>

// Define the registers and their associated values

#define SFC_GLOBAL_CONFIG 0x100
#define SFC_GLOBAL_CONFIG_RW_MODE (1 << 0)
#define SFC_GLOBAL_CONFIG_WP_EN (1 << 1)
#define SFC_GLOBAL_CONFIG_FLASH_ADDR_MODE (1 << 2)

#define SFC_TIMING 0x110
#define SFC_TIMING_TSHSL(_n) (_n & 0x7) // Bit 0-3
#define SFC_TIMING_TCSS(_n) ((_n & 0x3) << 8) // Bit 8-10
#define SFC_TIMING_TCSH(_n) ((_n & 0x3) << 12) // Bit 12-14

#define SFC_INT_RAW_STATUS 0x120
#define SFC_INT_STATUS 0x124
#define SFC_INT_MASK 0x128
#define SFC_INT_MASK_CMD_OP_END (1 << 0)
#define SFC_INT_MASK_DMA_DONE_INT_MASK (1 << 1)

#define SFC_INT_CLEAR 0x12C
#define SFC_INT_CLEAR_DMA_DONE (1 << 1)
#define SFC_INT_CLEAR_OP_END (1 << 0)

#define SFC_VERSION 0x1F8
#define SFC_VERSION_SEL 0x1FC
#define SFC_VERSION_SEL_REGISTER_SET (1 << 0)

#define SFC_BUS_CONFIG1 0x200
#define SFC_BUS_READ_IF_TYPE(_n)		(_n & 0x7)
#define SFC_BUS_READ_DUMMY_CNT(_n)		((_n & 0x7) << 3)
#define SFC_BUS_READ_PREF_CNT(_n)		((_n & 0x3) << 6)
#define SFC_BUS_READ_INS(_n)		((_n & 0xFF) << 8)
#define SFC_BUS_WRITE_IF_TYPE(_n)		((_n & 0x7) << 16)
#define SFC_BUS_WRITE_DUMMY_CNT(_n)	((_n & 0x7) << 19)
#define SFC_BUS_WRITE_INS(_n)		((_n & 0xFF) << 22)
#define SFC_BUS_WRITE_EN (1 << 30)
#define SFC_BUS_READ_EN (1 << 31)

#define SFC_BUS_CONFIG2 0x204
#define SFC_BUS_FLASH_SIZE 0x210
#define SFC_CS0_BUS_BASE_ADDR 0x214
#define SFC_CS1_BUS_BASE_ADDR 0x218
#define SFC_BUS_ALIAS_ADDR 0x21C

#define SFC_BUS_DMA_CTRL 0x240
#define SFC_BUS_DMA_START (1 << 0)
#define SFC_BUS_DMA_RW (1 << 1)
#define SFC_BUS_DMA_RW_R (0 << 1)
#define SFC_CMD_DMA_SEL_CS(_cs) (((_cs) & 0x01) << 4)

/* DMA is only enabled for large data transmission */
/* This number was chosen because one command can fill all 16 registers with 4 bytes each */
#define SFC_DMA_TRANS_THRESHOLD		(0x40)
#define SFC_DMA_ALIGN 0x4

#define SFC_BUS_DMA_MEM_SADDR 0x244
#define SFC_BUS_DMA_FLASH_SADDR 0x248
#define SFC_BUS_DMA_LEN 0x24C
#define SFC_BUS_DMA_AHB_CTRL 0x250

#define SFC_CMD_CONFIG 0x300
#define SFC_CMD_CONFIG_START (1 << 0)
#define SFC_CMD_CONFIG_SEL_CS(_cs) (((_cs) & 0x01) << 1)
#define SFC_CMD_CONFIG_ADDR_EN (1 << 3)
#define SFC_CMD_CONFIG_DUMMY_BYTE_CNT(_n) (((_n) & 0x07) << 4)
#define SFC_CMD_CONFIG_DATA_EN (1 << 7)
#define SFC_CMD_CONFIG_RW (1 << 8)
#define SFC_CMD_CONFIG_DATA_CNT(_n) (((_n-1) & 0x3F) << 9)
#define SFC_CMD_CONFIG_MEM_IF_TYPE(_n) (((_n) & 0x07) << 17)

#define SFC_CMD_INS 0x308
#define SFC_CMD_INS_BRWR          0x17  /*write value to BAR*/
#define SFC_CMD_INS_WREN			0x06   /* Write Enable */
#define SFC_CMD_INS_WRDI			0x04   /* Write Disable */
#define SFC_CMD_INS_SE_4K			0x20   /* 4KB sector Erase */
#define SFC_CMD_INS_SE_32K			0x52   /* 32KB sector Erase */
#define SFC_CMD_INS_SE_64K			0xD8   /* 64KB sector Erase */
#define SFC_CMD_INS_SE_256K			0xD8   /* 256KB sector Erase */
#define SFC_CMD_INS_SE			0xD8   /* 64KB Sector Erase */
#define SFC_CMD_INS_BE			0xC7   /* chip erase */
#define SFC_CMD_INS_WRSR			0x01   /* Write Status Register */
#define SFC_CMD_INS_RDSR			0x05   /* Read Status Register */
#define SFC_CMD_INS_RDSR2			0x35   /* Read Status Register-2 */
#define SFC_CMD_INS_RDID			0x9F   /* Read Identification */
#define SFC_CMD_INS_PP			0x02   /* Page Programming */
#define SFC_CMD_INS_WRITE_DUAL		0xA2   /* fast program dual input */
#define SFC_CMD_INS_WRITE_QUAD		0x32   /* fast program quad input */
#define SFC_CMD_INS_WRITE_DUAL_ADDR	0xD2   /* Dual I/O High Performance Write */
#define SFC_CMD_INS_WRITE_QUAD_ADDR	0x12   /* Quad I/O High Performance Write */
#define SFC_CMD_INS_READ			0x03   /* Read Data bytes */
#define SFC_CMD_INS_FAST_READ	0x0B   /* Read Data Bytes at Higher Speed */
#define SFC_CMD_INS_READ_DUAL		0x3B   /* fast read dual output */
#define SFC_CMD_INS_READ_QUAD		0x6B   /* fast read quad output */
#define SFC_CMD_INS_READ_DUAL_ADDR	0xBB   /* Dual I/O High Performance Read */
#define SFC_CMD_INS_READ_QUAD_ADDR	0xEB   /* Quad I/O High Performance Read */
#define SFC_CMD_INS_SR_WIP				1      /* Write in Progress */
#define SFC_CMD_INS_SR_WEL				2      /* Write Enable Latch */
#define SFC_CMD_INS_SR_QE				((0x1)<<9) /* quad enable */
#define SFC_CMD_INS_SR_XQE				(0x0<<9)      /* quad disable */
#define SFC_CMD_INS_EN4B	0xB7  /* enter 4 bytes mode and set 4 byte bit as '1' */
#define SFC_CMD_INS_EX4B	0xE9  /* exit 4 bytes mode and clear 4 byte bit */

#define SFC_CMD_ADDR 0x30C

#define SFC_CMD_DATABUF 0x400
// SFC_CMD_DATABUF_N is defined in datasheet as: 0x0400+4xN
#define SFC_CMD_DATABUF_N(_n) (0x400 + (_n))
#define SFC_CMD_DATABUF_REGS 16

#define  SFC_FSR_RXLV_MASK		GENMASK(0, 0)

#define timeout 0x1000
#define timeout2 1000

#define DEBUG

DECLARE_GLOBAL_DATA_PTR;

struct hisfc350_sfc_priv {
    struct udevice *dev;
    void __iomem *regbase; // Base address of the registers
    struct clk hclk;
    struct clk clk;
    u32 max_freq;
    u32 speed;
    bool use_dma;
    u32 max_iosize;
    u32 version;
//    u32		num_cs; // TODO: Determine if we can detect valid chip selects
};

////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////

void hisfc350_spi_mem_op_print(const struct spi_mem_op *op) {
    // Print Header
    printf("%s:\n", "spi_mem_op");

    // Dump op->cmd
    printf("\t%s:\n", "cmd");
    printf("\t\t%s: %d\n", "nbytes", op->cmd.nbytes);
    printf("\t\t%s: %d\n", "buswidth", op->cmd.buswidth);
    printf("\t\t%s: %d\n", "dtr", op->cmd.dtr);
    printf("\t\t%s: %x\n", "opcode", op->cmd.opcode);

    // Dump op->addr
    printf("\t%s:\n", "addr");
    printf("\t\t%s: %d\n", "nbytes", op->addr.nbytes);
    printf("\t\t%s: %d\n", "buswidth", op->addr.buswidth);
    printf("\t\t%s: %d\n", "dtr", op->addr.dtr);
    printf("\t\t%s: %llx\n", "val", op->addr.val);

    // Dump op->dummy
    printf("\t%s:\n", "dummy");
    printf("\t\t%s: %d\n", "nbytes", op->dummy.nbytes);
    printf("\t\t%s: %d\n", "buswidth", op->dummy.buswidth);
    printf("\t\t%s: %d\n", "dtr", op->dummy.dtr);

    // Dump op->data
    printf("\t%s:\n", "data");
    printf("\t\t%s: %d\n", "buswidth", op->data.buswidth);
    printf("\t\t%s: %d\n", "dtr", op->data.dtr);

    printf("\t\t%s: ", "dir");
    if (op->data.dir == SPI_MEM_NO_DATA) {
        printf("%s\n", "SPI_MEM_NO_DATA");
    } else if (op->data.dir == SPI_MEM_DATA_IN) {
        printf("%s\n", "SPI_MEM_DATA_IN");
    } else if (op->data.dir == SPI_MEM_DATA_OUT) {
        printf("%s\n", "SPI_MEM_DATA_OUT");
    }

    printf("\t\t%s: %d\n", "nbytes", op->data.nbytes);
    printf("\t\t%s: %s\n", "buf", "non-printable");
}

////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////

static void hisfc350_spi_registers_print(struct hisfc350_sfc_priv *priv) {
    u32 tmp;
    printf("%s: %s\n", __func__, "Called");

    tmp = readl(priv->regbase + SFC_CMD_CONFIG);
    printf("%s: SFC_CMD_CONFIG at 0x%p is 0x%x\n", __func__, priv->regbase + SFC_CMD_CONFIG, tmp);

    tmp = readl(priv->regbase + SFC_CMD_INS);
    printf("%s: SFC_CMD_INS at 0x%p is 0x%x\n", __func__, priv->regbase + SFC_CMD_INS, tmp);

    tmp = readl(priv->regbase + SFC_CMD_ADDR);
    printf("%s: SFC_CMD_ADDR at 0x%p is 0x%x\n", __func__, priv->regbase + SFC_CMD_ADDR, tmp);
}

////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////

static void hisfc350_spi_dma_registers_print(struct hisfc350_sfc_priv *priv) {
    u32 tmp;
    printf("%s: %s\n", __func__, "Called");

    tmp = readl(priv->regbase + SFC_BUS_DMA_CTRL);
    printf("%s: SFC_BUS_DMA_CTRL at 0x%p is 0x%x\n", __func__, priv->regbase + SFC_BUS_DMA_CTRL, tmp);

    tmp = readl(priv->regbase + SFC_BUS_DMA_MEM_SADDR);
    printf("%s: SFC_BUS_DMA_MEM_SADDR at 0x%p is 0x%x\n", __func__, priv->regbase + SFC_BUS_DMA_MEM_SADDR, tmp);

    tmp = readl(priv->regbase + SFC_BUS_DMA_FLASH_SADDR);
    printf("%s: SFC_BUS_DMA_FLASH_SADDR at 0x%p is 0x%x\n", __func__, priv->regbase + SFC_BUS_DMA_FLASH_SADDR, tmp);

    tmp = readl(priv->regbase + SFC_BUS_DMA_LEN);
    printf("%s: SFC_BUS_DMA_LEN at 0x%p is 0x%x\n", __func__, priv->regbase + SFC_BUS_DMA_LEN, tmp);
}

////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////

/**
 * Checks if the SFC is compatible with this driver
 * @param sfc
 * @return `true` if it's compatible
 */
static bool hisfc350_spi_check_compatible(struct hisfc350_sfc_priv *sfc) {
    printf("%s: %s\n", __func__, "Called");

    // Print init message
    printf("Check SPI Flash Controller Version... ");

    // Get the SFC's version
    sfc->version = readl(sfc->regbase + SFC_VERSION);
    printf("Version %x. ", sfc->version);
    if (sfc->version == 0x350) {
        printf("It's compatible.\n");
    } else {
        printf("Not compatible.\n");
        return false;
    }

    return true;
}

static int hisfc350_spi_probe(struct udevice *dev)
{
    printf("%s: %s\n", __func__, "Called");
    struct hisfc350_sfc_priv *priv = dev_get_priv(dev);

    priv->regbase = dev_read_addr_ptr(dev);
    printf("%s: %s %p\n", __func__, "Set Regbase", priv->regbase);

    priv->dev = dev;

    if (!hisfc350_spi_check_compatible(priv)) {
        return -ENODEV;
    }

    return 0;
}

static void hisfc350_spi_cs_activate(struct udevice *bus, struct hisfc350_sfc_priv *priv, struct dm_spi_slave_plat *plat)
{
    writel(SFC_CMD_CONFIG_SEL_CS(plat->cs), priv->regbase + SFC_CMD_CONFIG);
}

////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////

/**
 * Setup SFC for RX/TX
 * @param bus
 * @param plat
 * @param priv
 * @param op The memory operation to execute
 * @return
 */
int hisfc350_spi_rxtx_setup(struct udevice *bus, struct dm_spi_slave_plat *plat, struct hisfc350_sfc_priv *priv, const struct spi_mem_op *op)
{
    // Set config stuff
    printf("%s: %s\n", __func__, "Setting up SFC config");
    u32 config = readl(priv->regbase + SFC_CMD_CONFIG);
    config = (1 << 1); // Need to fix CS macro, manually set to CS 1
    if (op->addr.nbytes > 0) {
        config |= SFC_CMD_CONFIG_ADDR_EN;
    }
    // TODO: Set dummy byte stuff
    if (op->data.nbytes > 0) {
        config |= SFC_CMD_CONFIG_DATA_EN;
    }
    if (op->data.dir == SPI_MEM_DATA_IN) {
        config |= SFC_CMD_CONFIG_RW; // This needs to be set when reading data
    }
    // Don't get the number of bytes, as this request may be above the maximum number
//    config |= SFC_CMD_CONFIG_DATA_CNT(op->data.nbytes);
    printf("%s: Writing config 0x%x to 0x%p\n", __func__, config, priv->regbase + SFC_CMD_CONFIG);
    writel(config, priv->regbase + SFC_CMD_CONFIG);

    printf("%s: cs %d, bus '%s'\n", __func__, plat->cs, bus->name);

    return 0;
}

////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////

/**
 * Sets the SFC up for DMA RX/TX
 * @param bus
 * @param plat
 * @param priv
 * @param op The memory operation to execute
 * @return
 */
int hisfc350_spi_dma_rxtx_setup(struct udevice *bus, struct dm_spi_slave_plat *plat, struct hisfc350_sfc_priv *priv, const struct spi_mem_op *op)
{
    // Set config stuff
    printf("%s: %s\n", __func__, "Setting up SFC config");
    u32 config = readl(priv->regbase + SFC_BUS_DMA_CTRL);
    if (op->data.dir == SPI_MEM_DATA_IN) {
        config |= SFC_BUS_DMA_RW; // This needs to be set when reading data
    }
    config = (1 << 4); // Need to fix CS macro, manually set to CS 1
    printf("%s: Writing config 0x%x to 0x%p\n", __func__, config, priv->regbase + SFC_CMD_CONFIG);
    writel(config, priv->regbase + SFC_BUS_DMA_CTRL);

    // Set the DMA flash address to use
    writel(op->addr.val, priv->regbase + SFC_BUS_DMA_FLASH_SADDR);

    return 0;
}

////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////

/**
 * Set the number of bytes in this transaction
 * @param priv
 * @param bytes The number of bytes to transfer
 */
void hisfc350_spi_set_num_bytes(struct hisfc350_sfc_priv *priv, u64 bytes)
{
    u64 numbytes;

    // Set config stuff
    printf("%s: %s\n", __func__, "Setting the number of data bytes in this operation.");
    printf("%s: ", __func__);
    if (bytes > SFC_CMD_DATABUF_REGS*4) {
        printf("Number of bytes too large. ");
        numbytes = SFC_CMD_DATABUF_REGS*4;
    } else {
        numbytes = bytes;
    }
    printf("Setting data length of %lld bytes\n", numbytes);
    u32 config = readl(priv->regbase + SFC_CMD_CONFIG);
    config |= SFC_CMD_CONFIG_DATA_CNT(numbytes);
    printf("%s: Writing config 0x%x to 0x%p\n", __func__, config, priv->regbase + SFC_CMD_CONFIG);
    writel(config, priv->regbase + SFC_CMD_CONFIG);
}

////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////

/**
 * Sets the address of the NAND flash to transfer
 * @param priv
 * @param addr The address to transfer
 */
void hisfc350_spi_set_addr(struct hisfc350_sfc_priv *priv, u64 addr)
{
    printf("%s: Set the the address for the operation\n", __func__);

    printf("%s: Writing CMD_ADDR: 0x%llx to 0x%p\n", __func__, addr, priv->regbase + SFC_CMD_ADDR);
    writel(addr, priv->regbase + SFC_CMD_ADDR);

    u32 set_address = readl(priv->regbase + SFC_CMD_ADDR);
    printf("%s: SFC_CMD_ADDR value: 0x%x\n", __func__, set_address);
}

////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////

/**
 * Delays until the interrupt is set
 * @param priv
 */
void hisfc350_spi_wait_ready(struct hisfc350_sfc_priv *priv) {
    printf("%s: Waiting for SFC to set status ready.", __func__);

    // While status isn't ready
    while (!(readl(priv->regbase + SFC_INT_RAW_STATUS) & GENMASK(0, 0))) {
        udelay(1);
    }

    // SFC ready is set
    printf("\n%s: Status register reported ready!\n", __func__);

    // Clear the interrupt
    writel(SFC_INT_CLEAR_OP_END, priv->regbase + SFC_INT_CLEAR);
}

////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////

/**
 * Sets the SPI start flag
 * @param priv
 */
void hisfc350_spi_start_transfer(struct hisfc350_sfc_priv *priv)
{
    printf("%s: Set the the start bit\n", __func__);
    u32 config = readl(priv->regbase + SFC_CMD_CONFIG);
    printf("%s: Current config: 0x%x\n", __func__, config);

    // Set the start bit
    config |= SFC_CMD_CONFIG_START;

    printf("%s: Writing config: 0x%x to 0x%p\n", __func__, config, priv->regbase + SFC_CMD_CONFIG);
    writel(config, priv->regbase + SFC_CMD_CONFIG);

    // Wait until the status is ready
    hisfc350_spi_wait_ready(priv);
}

////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////

/**
 * Sets the SFC's config for the rx/tx, and starts the transfer
 * @param bus
 * @param plat
 * @param priv
 * @param op The memory operation to execute
 * @param dma_buf The DMA buffer
 * @return
 */
static int hisfc350_sfc_fifo_transfer_dma(struct udevice *bus, struct dm_spi_slave_plat *plat, struct hisfc350_sfc_priv *priv, const struct spi_mem_op *op, dma_addr_t dma_buf)
{
    // Set the DMA memory address to use
    printf("%s: sfc dma bb addr: %x\n", __func__, dma_buf);
    writel((u32)dma_buf, priv->regbase + SFC_BUS_DMA_MEM_SADDR);

    // Set the length of the DMA memory operation
    writel(op->data.nbytes, priv->regbase + SFC_BUS_DMA_LEN);

    // Get the SFC's DMA config
    u32 config = readl(priv->regbase + SFC_BUS_DMA_CTRL);

    // Set the direction for DMA
    if (op->data.dir == SPI_MEM_DATA_OUT) {
        dma_buf = (void *)op->data.buf.out;
        config |= SFC_BUS_DMA_RW_R;
    } else {
        config |= SFC_BUS_DMA_RW;
    }

    // Set the SFC's DMA start bit
    config |= SFC_BUS_DMA_START;
    writel(config, priv->regbase + SFC_BUS_DMA_CTRL);

    // Dump the SFC's DMA config
    hisfc350_spi_dma_registers_print(priv);

    return op->data.nbytes;
}

////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////

/**
 * Waits until the SFC says that the DMA rx/tx is finished
 * @param bus
 * @param plat
 * @param priv
 * @param op The memory operation to execute
 * @return
 */
static int hisfc350_sfc_wait_for_dma_finished(struct udevice *bus, struct dm_spi_slave_plat *plat, struct hisfc350_sfc_priv *priv, const struct spi_mem_op *op)
{
    printf("%s: DMA Waiting for dma_done_int_raw.", __func__);
    unsigned long tbase;

    /* Wait for the DMA interrupt status */
    tbase = get_timer(0);
    while (!(readl(priv->regbase + SFC_INT_RAW_STATUS) & GENMASK(1, 1))) {
        if (get_timer(tbase) > op->data.nbytes) {
            printf("dma timeout\n");

            return -ETIMEDOUT;
        }

        printf(".");
        udelay(1);
    }
    printf("\n");

    writel(SFC_INT_CLEAR_DMA_DONE, priv->regbase + SFC_INT_CLEAR);

    return 0;
}

////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////

/**
 * Sets up and does a DMA SPI transfer
 * @param bus
 * @param plat
 * @param priv
 * @param op The memory operation to execute
 * @return
 */
static int hisfc350_spi_dma(struct udevice *bus, struct dm_spi_slave_plat *plat, struct hisfc350_sfc_priv *priv, const struct spi_mem_op *op)
{
    struct bounce_buffer bb;
    unsigned int bb_flags;
    void *dma_buf;
    int ret;

    printf("%s: sfc xfer_dma len=%x\n", __func__, op->data.nbytes);

    hisfc350_spi_dma_rxtx_setup(bus, plat, priv, op);

    if (op->data.dir == SPI_MEM_DATA_OUT) {
        dma_buf = (void *)op->data.buf.out;
        bb_flags = GEN_BB_READ;
    } else {
        dma_buf = (void *)op->data.buf.in;
        bb_flags = GEN_BB_WRITE;
    }

    ret = bounce_buffer_start(&bb, dma_buf, op->data.nbytes, bb_flags);
    if (ret)
        return ret;

    ret = hisfc350_sfc_fifo_transfer_dma(bus, plat, priv, op, (dma_addr_t)bb.bounce_buffer);
    hisfc350_sfc_wait_for_dma_finished(bus, plat, priv, op);
    bounce_buffer_stop(&bb);

    return ret;
}

////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////

/**
 * Read data from SPI
 * @param bus
 * @param plat
 * @param priv
 * @param op The memory operation to execute
 * @return
 */
int hisfc350_spi_read(struct udevice *bus, struct dm_spi_slave_plat *plat, struct hisfc350_sfc_priv *priv, const struct spi_mem_op *op)
{
    // Set up the variables for data reading
    int rxlen = op->data.nbytes;
    void *rxbuf = op->data.buf.in;
    u32 reg;
    int bytesToRead;
    u64 addr = op->addr.val;
    int regaddrToReadFrom = 0;

    printf("%s: Need to read %d bytes\n", __func__, rxlen);

    // While we've read fewer bytes than we need to
    while (rxlen) {
        // This loop sets up the actual transfer.
        // It runs if the registers are full, or if this is the first iteration.
        if (regaddrToReadFrom % (SFC_CMD_DATABUF_REGS * 4) == 0) {
            printf("%s: We need to read from 0x%llx\n", __func__, addr);
            hisfc350_spi_set_addr(priv, addr);

            // Set the number of bytes to read into the registers
            hisfc350_spi_set_num_bytes(priv, rxlen);

            // Set the SFC command opcode
            printf("%s: Writing opcode 0x%x to 0x%p\n", __func__, op->cmd.opcode, priv->regbase + SFC_CMD_INS);
            writel(op->cmd.opcode, priv->regbase + SFC_CMD_INS);

            // Tell SFC that we're ready for data
            hisfc350_spi_start_transfer(priv);

            // Increment address
            addr += SFC_CMD_DATABUF_REGS*4;

            // Reset register read address
            regaddrToReadFrom = 0;
        }

        // readl only handles 4 bytes at a time, so we can only copy over 4 at once
        bytesToRead = min(4, rxlen);

        // Read the data into reg (Note: the register's data is in little endian)
        printf("%s: Reading %d bytes from 0x%p\n", __func__, bytesToRead, priv->regbase + SFC_CMD_DATABUF + regaddrToReadFrom);
        reg = le32_to_cpu(readl(priv->regbase + SFC_CMD_DATABUF + regaddrToReadFrom));
//        printf("%s: Read 0x%x\n", __func__, reg);

        // Copy data to rxbuf
        memcpy(rxbuf, &reg, sizeof(reg));

        // Update rxbuf pointer to end
        rxbuf += bytesToRead;

        // Move to the next register
        regaddrToReadFrom += 4;

        // We've transferred n bytes, so reduce the rxlen by that number
        rxlen -= bytesToRead;
    }

    return 0;
}

////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////

/**
 * Write data to SPI
 * @param bus
 * @param plat
 * @param priv
 * @param op The memory operation to execute
 * @return
 */
int hisfc350_spi_write(struct udevice *bus, struct dm_spi_slave_plat *plat, struct hisfc350_sfc_priv *priv, const struct spi_mem_op *op)
{
    // Set up the variables for data writing
    int txlen = op->data.nbytes;
    void *txbuf = op->data.buf.out;
    int bytesToWrite;
    u32 reg;
    u64 addr = op->addr.val;
    int regaddrToWriteTo = 0;

    bool anything_done = false; // This is used to ensure that if we are currently doing an op with no data, it will still get done

    // This is a counter to keep track of how many bytes we've written so far.
    u32 transferred = 0;

    printf("%s: Need to Write %d bytes to 0x%llx\n", __func__, txlen, addr);

    // While we've written fewer bytes than we need to
    while (txlen || !anything_done) {
        // writel only handles 4 bytes at a time, so we can only copy over 4 at once
        bytesToWrite = min(4, txlen);

        // Copy data from txbuf
        reg = readl(txbuf);

        // Write the data from the buffer (Note: the register's data is in little endian)
        printf("%s: Writing bytes 0x%x to 0x%p\n", __func__, reg, priv->regbase + SFC_CMD_DATABUF + regaddrToWriteTo);
        writel(cpu_to_le32(reg), priv->regbase + SFC_CMD_DATABUF + regaddrToWriteTo);

        // Update txbuf pointer to end
        txbuf += bytesToWrite;

        // Add number of bytes we've written
        regaddrToWriteTo += bytesToWrite;

        // We've transferred n bytes, so reduce the rxlen by that number
        txlen -= bytesToWrite;

        transferred += bytesToWrite;

        // Set the address based on number of loops
        // This is because there are 32 registers (4 bytes long) of data we can write
        if (regaddrToWriteTo % (SFC_CMD_DATABUF_REGS * 4) == 0) {
            printf("%s: We have written %d bytes (%d remaining)\n", __func__, transferred, txlen);
            printf("%s: We need to write to 0x%llx\n", __func__, addr);
            hisfc350_spi_set_addr(priv, addr);

            // Set the number of bytes to write from the registers
            hisfc350_spi_set_num_bytes(priv, txlen);

            // Set the SFC command opcode
            printf("%s: Writing opcode 0x%x to 0x%p\n", __func__, op->cmd.opcode, priv->regbase + SFC_CMD_INS);
            writel(op->cmd.opcode, priv->regbase + SFC_CMD_INS);

            // Send off the data
            // Tell SFC that we're ready to write the data
            hisfc350_spi_start_transfer(priv);

            // Increment address
            addr += SFC_CMD_DATABUF_REGS*4;

            // Reset register write address
            regaddrToWriteTo = 0;

            anything_done = true;
        }
    }

    return 0;
}

////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////

/**
 * Takes a spi_mem_op, and decides how to handle it (read/write command)
 * @param spi
 * @param op The memory operation to execute
 * @return
 */
static int hisfc350_spi_mem_exec_op(struct spi_slave *spi, const struct spi_mem_op *op)
{
    struct udevice *bus = spi->dev->parent;
    struct hisfc350_sfc_priv *priv = dev_get_priv(spi->dev);
    struct dm_spi_slave_plat *plat = dev_get_parent_plat(spi->dev);
    int err = 0;
    u32 mode;

    priv->regbase = dev_read_addr_ptr(bus);
    printf("%s: %s 0x%p\n", __func__, "Base address is", priv->regbase);

//    hisfc350_spi_mem_op_print(op);

    /* Set Chip select */
    hisfc350_spi_cs_activate(bus, priv, plat);

    // Use DMA for transfers larger than SFC_DMA_TRANS_THRESHOLD
    // TODO: Check this. Even if it works, writing without DMA usage is still broken and needs to get fixed.
    if (op->data.nbytes >= SFC_DMA_TRANS_THRESHOLD) {
        // TODO: DMA RX/TX has issue on first call (works on subsequent). Maybe dump registers and check what changes in them?
        printf("%s: op->data.nbytes long enough for DMA xfer!\n\top->data.nbytes: %d\n\tDMA threshold: %d\n", __func__, op->data.nbytes, SFC_DMA_TRANS_THRESHOLD);
        err = hisfc350_spi_rxtx_setup(bus, plat, priv, op);
        err = hisfc350_spi_dma(bus, plat, priv, op);
        return err;
    }

    // Normal transfer (non-DMA)
    if (op->data.dir == SPI_MEM_DATA_IN && op->data.buf.in) {
        mode = SFC_CMD_INS_READ;
    } else {
        mode = SFC_CMD_INS_WRITE_DUAL;
    }

    switch (mode) {
        case SFC_CMD_INS_READ:
            err = hisfc350_spi_rxtx_setup(bus, plat, priv, op);
            if (!err)
                err = hisfc350_spi_read(bus, plat, priv, op);
            break;
        case SFC_CMD_INS_WRITE_DUAL:
            err = hisfc350_spi_rxtx_setup(bus, plat, priv, op);
            if (!err)
                err = hisfc350_spi_write(bus, plat, priv, op);
            break;
        default:
            err = -1;
            break;
    }

    return err;
}

////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////

/**
 * Checks if the memory operation is supported
 * TODO: This doesn't currently do anything. Just says "we support it"
 * @param slave
 * @param op The memory operation to execute
 * @return
 */
static bool hisfc350_spi_mem_supports_op(struct spi_slave *slave, const struct spi_mem_op *op)
{
    bool all_true, all_false;

    return true;

    /*
     * op->dummy.dtr is required for converting nbytes into ncycles.
     * Also, don't check the dtr field of the op phase having zero nbytes.
     */
    all_true = op->cmd.dtr &&
               (!op->addr.nbytes || op->addr.dtr) &&
               (!op->dummy.nbytes || op->dummy.dtr) &&
               (!op->data.nbytes || op->data.dtr);

    all_false = !op->cmd.dtr && !op->addr.dtr && !op->dummy.dtr &&
                !op->data.dtr;

    /* Mixed DTR modes not supported. */
    if (!(all_true || all_false))
        return false;

//    if (all_true)
//        return spi_mem_dtr_supports_op(slave, op);
//    else
//        return spi_mem_default_supports_op(slave, op);
}

////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////

/**
 * Sets the SPI bus speed
 * TODO: Currently this doesn't do anything. We don't currently support bus speed changes.
 * @param dev
 * @param speed The speed requested
 * @return
 */
static int hisfc350_spi_set_speed(struct udevice *dev, uint speed)
{
    printf("%s: %s\n", __func__, "Called");
    printf("\t%s: %d\n", "Speed requested", speed);
//    struct hisfc350_sfc_priv *sfc = dev_get_priv(dev);

//    if (speed > sfc->speed)
//        speed = sfc->speed;

    // Configure max speed

    // Just return good, we don't do clock switcheroos... yet...
    return 0;
}

/**
 * Sets the SPI bus mode
 * TODO: Currently this doesn't do anything. We currently don't support bus mode changes.
 * @param dev
 * @param mode The mode requested
 * @return
 */
static int hisfc350_spi_set_mode(struct udevice *dev, uint mode)
{
    printf("%s: %s\n", __func__, "Called");
    printf("\t%s: %d\n", "Mode requested", mode);

    // Just return good, we don't do mode switcheroos... yet...
    return 0;
}

static const struct spi_controller_mem_ops hisfc350_spi_mem_ops = {
        .exec_op = hisfc350_spi_mem_exec_op,
        .supports_op = hisfc350_spi_mem_supports_op,
};

static const struct dm_spi_ops hisfc350_spi_ops = {
        .set_speed	= hisfc350_spi_set_speed,
        .set_mode	= hisfc350_spi_set_mode,
        .mem_ops	= &hisfc350_spi_mem_ops,
};

static const struct udevice_id hisfc350_spi_ids[] = {
        { .compatible = "hisilicon,hisfc350-spi" },
        { }
};

U_BOOT_DRIVER(hisfc350_spi) = {
        .name	= "hisfc350_spi",
        .id	= UCLASS_SPI,
        .of_match = hisfc350_spi_ids,
        .ops	= &hisfc350_spi_ops,
        .priv_auto	= sizeof(struct hisfc350_sfc_priv),
        .probe	= hisfc350_spi_probe,
};
```

</details>