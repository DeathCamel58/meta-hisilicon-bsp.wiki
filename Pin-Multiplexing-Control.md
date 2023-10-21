Pin multiplexing is essentially using a single pin of the IC to connect to different internal IC peripherals. You choose
which device to connect to the pin, then the IC switches the function of that pin.

## Register Address by SoC

| CPU Name                | Start Address | End Address  |
|-------------------------|---------------|--------------|
| Hi3511/Hi3512           | `0xB0010000`  | `0xB001FFFF` |
| Hi3515                  | `0x200F0000`  | `0x200FFFFF` |
| Hi3516                  | `0x200F0000`  | `0x200FFFFF` |
| Hi3516CV300             | `0x12040000`  | `0x120407FF` |
| Hi3518                  | `0x200F0000`  | `0x200FFFFF` |
| Hi3519V100              | `0x12040000`  | `0x120407FF` |
| Hi3520                  | `0x200F0000`  | `0x200FFFFF` |
| Hi3520D/Hi3515A/Hi3515C | `0x200F0000`  | `0x200FFFFF` |
| Hi3531                  | `0x200F0000`  | `0x200FFFFF` |
| Hi3535                  | `0x200F0000`  | `0x200FFFFF` |

TODO: Document the other known ones

## Registers

These vary based on which SoC you're using. This page covers the `Hi3520D`

| Register Name   | Offset | Description                           |
|-----------------|--------|---------------------------------------|
| `muxctrl_reg0`  | `0x0`  | VI_ADC_CLK pin mux control register   |
| `muxctrl_reg1`  | `0x4`  | VIU0_CLK pin mux control register     |
| `muxctrl_reg2`  | `0x8`  | VIU1_CLK pin mux control register     |
| `muxctrl_reg3`  | `0xC`  | VGA_HS pin mux control register       |
| `muxctrl_reg4`  | `0x10` | VGA_VS pin mux control register       |
| `muxctrl_reg5`  | `0x14` | AIO_MCLK pin mux control register     |
| `muxctrl_reg6`  | `0x18` | AIO_BCLK_TX pin mux control register  |
| `muxctrl_reg7`  | `0x1C` | AIO_WS_TX pin mux control register    |
| `muxctrl_reg8`  | `0x20` | AIO_SD_TX pin mux control register    |
| `muxctrl_reg9`  | `0x24` | AIO_BCLK_RX pin mux control register  |
| `muxctrl_reg10` | `0x28` | AIO_WS_RX pin mux control register    |
| `muxctrl_reg11` | `0x2C` | AIO_SD_RX pin mux control register    |
| `muxctrl_reg12` | `0x30` | SPI_SCLK pin mux control register     |
| `muxctrl_reg13` | `0x34` | SPI_SDO pin mux control register      |
| `muxctrl_reg14` | `0x38` | SPI_SDI pin mux control register      |
| `muxctrl_reg15` | `0x3C` | SPI_CSN0 pin mux control register     |
| `muxctrl_reg16` | `0x40` | SPI_CSN1 pin mux control register     |
| `muxctrl_reg17` | `0x44` | I2C_SDA pin mux control register      |
| `muxctrl_reg18` | `0x48` | I2C_SCL pin mux control register      |
| `muxctrl_reg19` | `0x4C` | UART1_RTSN pin mux control register   |
| `muxctrl_reg20` | `0x50` | UART1_RXD pin mux control register    |
| `muxctrl_reg21` | `0x54` | UART1_CTSN pin mux control register   |
| `muxctrl_reg22` | `0x58` | UART1_TXD pin mux control register    |
| `muxctrl_reg23` | `0x5C` | UART2_RXD pin mux control register    |
| `muxctrl_reg24` | `0x60` | UART2_TXD pin mux control register    |
| `muxctrl_reg25` | `0x64` | IR_IN pin mux control register        |
| `muxctrl_reg26` | `0x68` | USB0_OVRCUR pin mux control register  |
| `muxctrl_reg27` | `0x6C` | USB0_PWREN pin mux control register   |
| `muxctrl_reg28` | `0x70` | USB1_OVRCUR pin mux control register  |
| `muxctrl_reg29` | `0x74` | USB1_PWREN pin mux control register   |
| `muxctrl_reg30` | `0x78` | HDMI_HOTPLUG pin mux control register |
| `muxctrl_reg31` | `0x7C` | HDMI_CEC pin mux control register     |
| `muxctrl_reg32` | `0x80` | HDMI_SDA pin mux control register     |
| `muxctrl_reg33` | `0x84` | HDMI_SCL pin mux control register     |
| `muxctrl_reg34` | `0x88` | SATA_LED_N0 pin mux control register  |
| `muxctrl_reg35` | `0x8C` | SATA_LED_N1 pin mux control register  |
| `muxctrl_reg36` | `0x90` | ETH_LED1 pin mux control register     |
| `muxctrl_reg37` | `0x94` | ETH_LED0 pin mux control register     |
| `muxctrl_reg38` | `0x98` | GPIO0_0 pin mux control register      |
| `muxctrl_reg39` | `0x9C` | GPIO0_1 pin mux control register      |
| `muxctrl_reg40` | `0xA0` | GPIO0_2 pin mux control register      |
| `muxctrl_reg41` | `0xA4` | GPIO0_3 pin mux control register      |
| `muxctrl_reg42` | `0x48` | GPIO0_4 pin mux control register      |
| `muxctrl_reg43` | `0xAC` | GPIO0_5 pin mux control register      |
| `muxctrl_reg44` | `0xB0` | GPIO0_6 pin mux control register      |
| `muxctrl_reg45` | `0xB4` | GPIO0_7 pin mux control register      |
| `muxctrl_reg46` | `0xB8` | GPIO1_0 pin mux control register      |
| `muxctrl_reg47` | `0xBC` | GPIO1_1 pin mux control register      |
| `muxctrl_reg48` | `0xC0` | GPIO1_2 pin mux control register      |
| `muxctrl_reg49` | `0xC4` | GPIO1_3 pin mux control register      |
| `muxctrl_reg50` | `0xC8` | GPIO1_4 pin mux control register      |

### `muxctrl_reg0`

Offset: `0x0`

VI_ADC_CLK pin mux control register

| Bits  | Access | Name           | Description                                                                                                                                                                                                                                    |
|-------|--------|----------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `0-2` | RW     | `muxctrl_reg0` | The specific multiplexing of `VI_ADC_CLK` pins.<br />`0`: `GPIO8_5`<br />`1`: `VI_ADC_CLK`<br />`2`: `CLK_TEST_OUT0`<br />`3`: `CLK_TEST_OUT1`<br />`4`: `CLK_TEST_OUT2`<br />`5`: `CLK_TEST_OUT3`<br />`6`: `RTC_TEST_CLK`<br />`7`: Reserved |

### `muxctrl_reg1`

Offset: `0x4`

VIU0_CLK pin mux control register

| Bits  | Access | Name           | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
|-------|--------|----------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `0-2` | RW     | `muxctrl_reg1` | Simultaneously controls the 1st to the 9th group pins.<br />**Group 1**<br />The specific multiplexing of the VIU0_CLK pin<br />`0`: `VIU0_CLK`<br />`1`: `GPIO8_6`<br />`2`: `fephy_dbg_adccki`<br />`3`: `VIU0_DAT0`<br /><br />**Group 2**<br />The specific multiplexing of the VIU0_DAT0 pin<br />`0`: `VIU0_DAT0`<br />`1`: `GPIO3_0`<br />`2`: `fephy_dbg_out0`<br />`3`: `VIU0_DAT1`<br /><br />**Group 3**<br />The specific multiplexing of the VIU0_DAT1 pin<br />`0`: `VIU0_DAT1`<br />`1`: `GPIO3_1`<br />`2`: `fephy_dbg_out1`<br />`3`: `VIU0_DAT2`<br /><br />**Group 4**<br />The specific multiplexing of the VIU0_DAT2 pin<br />`0`: `VIU0_DAT2`<br />`1`: `GPIO3_2`<br />`2`: `fephy_dbg_out2`<br />`3`: `VIU0_DAT3`<br /><br />**Group 5**<br />The specific multiplexing of the VIU0_DAT3 pin<br />`0`: `VIU0_DAT3`<br />`1`: `GPIO3_3`<br />`2`: `fephy_dbg_out3`<br />`3`: `VIU0_DAT4`<br /><br />**Group 6**<br />The specific multiplexing of the VIU0_DAT4 pin<br />`0`: `VIU0_DAT4`<br />`1`: `GPIO3_4`<br />`2`: `fephy_dbg_out4`<br />`3`: `VIU0_DAT5`<br /><br />**Group 7**<br />The specific multiplexing of the VIU0_DAT5 pin<br />`0`: `VIU0_DAT5`<br />`1`: `GPIO3_5`<br />`2`: `fephy_dbg_out5`<br />`3`: `VIU0_DAT6`<br /><br />**Group 8**<br />The specific multiplexing of the VIU0_DAT6 pin<br />`0`: `VIU0_DAT6`<br />`1`: `GPIO3_6`<br />`2`: `fephy_dbg_out6`<br />`3`: `VIU0_DAT7`<br /><br />**Group 9**<br />The specific multiplexing of the VIU0_DAT7 pin<br />`0`: `VIU0_DAT7`<br />`1`: `GPIO3_7`<br />`2`: `fephy_dbg_out7`<br />`3`: `VIU0_CLK` |

### `muxctrl_reg2`

Offset: `0x8`

VIU1_CLK pin mux control register

| Bits | Access | Name           | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
|------|--------|----------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `0`  | RW     | `muxctrl_reg2` | Simultaneously controls the 1st to the 9th group pins.<br />**Group 1**<br />The specific multiplexing of the VIU1_CLK pin<br />`0`: `VIU1_CLK`<br />`1`: `GPIO8_7`<br />`2`: Reserved<br />`3`: `VIU1_DAT0`<br /><br />**Group 2**<br />The specific multiplexing of the VIU1_DAT0 pin<br />`0`: `VIU1_DAT0`<br />`1`: `GPIO4_0`<br />`2`: `fephy_dbg_out8`<br />`3`: `VIU1_DAT1`<br /><br />**Group 3**<br />The specific multiplexing of the VIU1_DAT1 pin<br />`0`: `VIU1_DAT1`<br />`1`: `GPIO4_1`<br />`2`: `fephy_dbg_out9`<br />`3`: `VIU1_DAT2`<br /><br />**Group 4**<br />The specific multiplexing of the VIU1_DAT2 pin<br />`0`: `VIU1_DAT2`<br />`1`: `GPIO4_2`<br />`2`: `fephy_dbg_out10`<br />`3`: `VIU1_DAT3`<br /><br />**Group 5**<br />The specific multiplexing of the VIU1_DAT3 pin<br />`0`: `VIU1_DAT3`<br />`1`: `GPIO4_3`<br />`2`: `fephy_dbg_out11`<br />`3`: `VIU1_DAT4`<br /><br />**Group 6**<br />The specific multiplexing of the VIU1_DAT4 pin<br />`0`: `VIU1_DAT4`<br />`1`: `GPIO4_4`<br />`2`: `fephy_dbg_out12`<br />`3`: `VIU1_DAT5`<br /><br />**Group 7**<br />The specific multiplexing of the VIU1_DAT5 pin<br />`0`: `VIU1_DAT5`<br />`1`: `GPIO4_5`<br />`2`: `fephy_dbg_out13`<br />`3`: `VIU1_DAT6`<br /><br />**Group 8**<br />The specific multiplexing of the VIU1_DAT6 pin<br />`0`: `VIU1_DAT6`<br />`1`: `GPIO4_6`<br />`2`: `fephy_dbg_out14`<br />`3`: `VIU1_DAT7`<br /><br />**Group 9**<br />The specific multiplexing of the VIU1_DAT7 pin<br />`0`: `VIU1_DAT7`<br />`1`: `GPIO4_7`<br />`2`: `fephy_dbg_out15`<br />`3`: `VIU1_CLK` |

### `muxctrl_reg3`

Offset: `0xC`

VGA_HS pin mux control register

| Bits | Access | Name           | Description                                                                        |
|------|--------|----------------|------------------------------------------------------------------------------------|
| `0`  | RW     | `muxctrl_reg3` | The specific multiplexing of `VGA_HS` pins.<br />`0`: `GPIO2_0`<br />`1`: `VGA_HS` |

### `muxctrl_reg4`

Offset: `0x10`

VGA_VS pin mux control register

| Bits | Access | Name           | Description                                                                        |
|------|--------|----------------|------------------------------------------------------------------------------------|
| `0`  | RW     | `muxctrl_reg4` | The specific multiplexing of `VGA_VS` pins.<br />`0`: `GPIO1_5`<br />`1`: `VGA_VS` |

### `muxctrl_reg5`

Offset: `0x14`

AIO_MCLK pin mux control register

| Bits  | Access | Name           | Description                                                                                                                    |
|-------|--------|----------------|--------------------------------------------------------------------------------------------------------------------------------|
| `0-1` | RW     | `muxctrl_reg5` | The specific multiplexing of `AIO_MCLK` pins.<br />`0`: `AIO_MCLK`<br />`1`: `GPIO7_0`<br />`2`: `BOOT_SEL`<br />`3`: Reserved |

### `muxctrl_reg6`

Offset: `0x18`

AIO_BCLK_TX pin mux control register

| Bits | Access | Name           | Description                                                                                  |
|------|--------|----------------|----------------------------------------------------------------------------------------------|
| `0`  | RW     | `muxctrl_reg6` | The specific multiplexing of `AIO_BCLK_TX` pins.<br />`0`: `AIO_BCLK_TX`<br />`1`: `GPIO7_1` |

### `muxctrl_reg7`

Offset: `0x1C`

AIO_WS_TX pin mux control register

| Bits | Access | Name           | Description                                                                              |
|------|--------|----------------|------------------------------------------------------------------------------------------|
| `0`  | RW     | `muxctrl_reg7` | The specific multiplexing of `AIO_WS_TX` pins.<br />`0`: `AIO_WS_TX`<br />`1`: `GPIO7_2` |

### `muxctrl_reg8`

Offset: `0x20`

AIO_SD_TX pin mux control register

| Bits  | Access | Name           | Description                                                                                                                      |
|-------|--------|----------------|----------------------------------------------------------------------------------------------------------------------------------|
| `0-1` | RW     | `muxctrl_reg8` | The specific multiplexing of `AIO_SD_TX` pins.<br />`0`: `AIO_SD_TX`<br />`1`: `GPIO7_3`<br />`2`: `JTAG_SEL`<br />`3`: Reserved |

### `muxctrl_reg9`

Offset: `0x24`

AIO_BCLK_RX pin mux control register

| Bits | Access | Name           | Description                                                                                  |
|------|--------|----------------|----------------------------------------------------------------------------------------------|
| `0`  | RW     | `muxctrl_reg9` | The specific multiplexing of `AIO_BCLK_RX` pins.<br />`0`: `AIO_BCLK_RX`<br />`1`: `GPIO7_4` |

### `muxctrl_reg10`

Offset: `0x28`

AIO_WS_RX pin mux control register

| Bits | Access | Name            | Description                                                                              |
|------|--------|-----------------|------------------------------------------------------------------------------------------|
| `0`  | RW     | `muxctrl_reg10` | The specific multiplexing of `AIO_WS_RX` pins.<br />`0`: `AIO_WS_RX`<br />`1`: `GPIO7_5` |

### `muxctrl_reg11`

Offset: `0x2C`

AIO_SD_RX pin mux control register

| Bits | Access | Name            | Description                                                                              |
|------|--------|-----------------|------------------------------------------------------------------------------------------|
| `0`  | RW     | `muxctrl_reg11` | The specific multiplexing of `AIO_SD_RX` pins.<br />`0`: `AIO_SD_RX`<br />`1`: `GPIO7_6` |

### `muxctrl_reg12`

Offset: `0x30`

SPI_SCLK pin mux control register

| Bits | Access | Name            | Description                                                                            |
|------|--------|-----------------|----------------------------------------------------------------------------------------|
| `0`  | RW     | `muxctrl_reg12` | The specific multiplexing of `SPI_SCLK` pins.<br />`0`: `GPIO8_0`<br />`1`: `SPI_SCLK` |

### `muxctrl_reg13`

Offset: `0x34`

SPI_SDO pin mux control register

| Bits  | Access | Name            | Description                                                                                                                                                                                                                 |
|-------|--------|-----------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `0-2` | RW     | `muxctrl_reg13` | The specific multiplexing of `SPI_SDO` pins.<br />`0`: `PLL_TEST_OUT0`<br />`1`: `SPI_SDO`<br />`2`: `PLL_TEST_OUT1`<br />`3`: `PLL_TEST_OUT2`<br />`4`: `GPIO8_1`<br />`5`: Reserved<br />`6`: Reserved<br />`7`: Reserved |

### `muxctrl_reg14`

Offset: `0x38`

SPI_SDI pin mux control register

| Bits | Access | Name            | Description                                                                          |
|------|--------|-----------------|--------------------------------------------------------------------------------------|
| `0`  | RW     | `muxctrl_reg14` | The specific multiplexing of `SPI_SDI` pins.<br />`0`: `GPIO8_2`<br />`1`: `SPI_SDI` |

### `muxctrl_reg15`

Offset: `0x3C`

SPI_CSN0 pin mux control register

| Bits | Access | Name            | Description                                                                            |
|------|--------|-----------------|----------------------------------------------------------------------------------------|
| `0`  | RW     | `muxctrl_reg15` | The specific multiplexing of `SPI_CSN0` pins.<br />`0`: `GPIO8_3`<br />`1`: `SPI_CSN0` |

### `muxctrl_reg16`

Offset: `0x40`

SPI_CSN1 pin mux control register

| Bits  | Access | Name            | Description                                                                                                                   |
|-------|--------|-----------------|-------------------------------------------------------------------------------------------------------------------------------|
| `0-1` | RW     | `muxctrl_reg16` | The specific multiplexing of `SPI_CSN1` pins.<br />`0`: `GPIO8_4`<br />`1`: `SPI_CSN1`<br />`2`: `PWM_SVB`<br />`3`: Reserved |

### `muxctrl_reg17`

Offset: `0x44`

I2C_SDA pin mux control register

| Bits | Access | Name            | Description                                                                          |
|------|--------|-----------------|--------------------------------------------------------------------------------------|
| `0`  | RW     | `muxctrl_reg17` | The specific multiplexing of `I2C_SDA` pins.<br />`0`: `GPIO1_6`<br />`1`: `I2C_SDA` |

### `muxctrl_reg18`

Offset: `0x48`

I2C_SCL pin mux control register

| Bits | Access | Name            | Description                                                                          |
|------|--------|-----------------|--------------------------------------------------------------------------------------|
| `0`  | RW     | `muxctrl_reg18` | The specific multiplexing of `I2C_SCL` pins.<br />`0`: `GPIO1_7`<br />`1`: `I2C_SCL` |

### `muxctrl_reg19`

Offset: `0x4C`

UART1_RTSN pin mux control register

| Bits | Access | Name            | Description                                                                                |
|------|--------|-----------------|--------------------------------------------------------------------------------------------|
| `0`  | RW     | `muxctrl_reg19` | The specific multiplexing of `UART1_RTSN` pins.<br />`0`: `GPIO5_0`<br />`1`: `UART1_RTSN` |

### `muxctrl_reg20`

Offset: `0x50`

UART1_RXD pin mux control register

| Bits | Access | Name            | Description                                                                              |
|------|--------|-----------------|------------------------------------------------------------------------------------------|
| `0`  | RW     | `muxctrl_reg20` | The specific multiplexing of `UART1_RXD` pins.<br />`0`: `GPIO5_1`<br />`1`: `UART1_RXD` |

### `muxctrl_reg21`

Offset: `0x54`

UART1_CTSN pin mux control register

| Bits  | Access | Name            | Description                                                                                                                      |
|-------|--------|-----------------|----------------------------------------------------------------------------------------------------------------------------------|
| `0-1` | RW     | `muxctrl_reg21` | The specific multiplexing of `UART1_TXD` pins.<br />`0`: `GPIO5_2`<br />`1`: `UART1_CSTN`<br />`2`: `PWM_SVB`<br />`3`: Reserved |

### `muxctrl_reg22`

Offset: `0x58`

UART1_TXD pin mux control register

| Bits | Access | Name            | Description                                                                              |
|------|--------|-----------------|------------------------------------------------------------------------------------------|
| `0`  | RW     | `muxctrl_reg22` | The specific multiplexing of `UART1_TXD` pins.<br />`0`: `GPIO5_3`<br />`1`: `UART1_TXD` |

### `muxctrl_reg23`

Offset: `0x5C`

UART2_RXD pin mux control register

| Bits | Access | Name            | Description                                                                              |
|------|--------|-----------------|------------------------------------------------------------------------------------------|
| `0`  | RW     | `muxctrl_reg23` | The specific multiplexing of `UART2_RXD` pins.<br />`0`: `GPIO5_4`<br />`1`: `UART2_RXD` |

### `muxctrl_reg24`

Offset: `0x60`

UART2_TXD pin mux control register

| Bits | Access | Name            | Description                                                                              |
|------|--------|-----------------|------------------------------------------------------------------------------------------|
| `0`  | RW     | `muxctrl_reg24` | The specific multiplexing of `UART2_TXD` pins.<br />`0`: `GPIO5_5`<br />`1`: `UART2_TXD` |

### `muxctrl_reg25`

Offset: `0x64`

IR_IN pin mux control register

| Bits | Access | Name            | Description                                                                      |
|------|--------|-----------------|----------------------------------------------------------------------------------|
| `0`  | RW     | `muxctrl_reg25` | The specific multiplexing of `IR_IN` pins.<br />`0`: `GPIO7_7`<br />`1`: `IR_IN` |

### `muxctrl_reg26`

Offset: `0x68`

USB0_OVRCUR pin mux control register

| Bits | Access | Name            | Description                                                                                  |
|------|--------|-----------------|----------------------------------------------------------------------------------------------|
| `0`  | RW     | `muxctrl_reg26` | The specific multiplexing of `USB0_OVRCUR` pins.<br />`0`: `GPIO6_0`<br />`1`: `USB0_OVRCUR` |

### `muxctrl_reg27`

Offset: `0x6C`

USB0_PWREN pin mux control register

| Bits | Access | Name            | Description                                                                                |
|------|--------|-----------------|--------------------------------------------------------------------------------------------|
| `0`  | RW     | `muxctrl_reg27` | The specific multiplexing of `USB0_PWREN` pins.<br />`0`: `GPIO6_1`<br />`1`: `USB0_PWREN` |

### `muxctrl_reg28`

Offset: `0x70`

USB1_OVRCUR pin mux control register

| Bits | Access | Name            | Description                                                                                  |
|------|--------|-----------------|----------------------------------------------------------------------------------------------|
| `0`  | RW     | `muxctrl_reg28` | The specific multiplexing of `USB1_OVRCUR` pins.<br />`0`: `GPIO6_2`<br />`1`: `USB1_OVRCUR` |

### `muxctrl_reg29`

Offset: `0x74`

USB1_PWREN pin mux control register

| Bits | Access | Name            | Description                                                                                |
|------|--------|-----------------|--------------------------------------------------------------------------------------------|
| `0`  | RW     | `muxctrl_reg29` | The specific multiplexing of `USB1_PWREN` pins.<br />`0`: `GPIO6_3`<br />`1`: `USB1_PWREN` |

### `muxctrl_reg30`

Offset: `0x78`

HDMI_HOTPLUG pin mux control register

| Bits | Access | Name            | Description                                                                                    |
|------|--------|-----------------|------------------------------------------------------------------------------------------------|
| `0`  | RW     | `muxctrl_reg30` | The specific multiplexing of `HDMI_HOTPLUG` pins.<br />`0`: `GPIO6_4`<br />`1`: `HDMI_HOTPLUG` |

### `muxctrl_reg31`

Offset: `0x7C`

HDMI_CEC pin mux control register

| Bits | Access | Name            | Description                                                                            |
|------|--------|-----------------|----------------------------------------------------------------------------------------|
| `0`  | RW     | `muxctrl_reg31` | The specific multiplexing of `HDMI_CEC` pins.<br />`0`: `GPIO6_5`<br />`1`: `HDMI_CEC` |

### `muxctrl_reg32`

Offset: `0x80`

HDMI_SDA pin mux control register

| Bits | Access | Name            | Description                                                                            |
|------|--------|-----------------|----------------------------------------------------------------------------------------|
| `0`  | RW     | `muxctrl_reg32` | The specific multiplexing of `HDMI_SDA` pins.<br />`0`: `GPIO6_6`<br />`1`: `HDMI_SDA` |

### `muxctrl_reg33`

Offset: `0x84`

HDMI_SCL pin mux control register

| Bits | Access | Name            | Description                                                                            |
|------|--------|-----------------|----------------------------------------------------------------------------------------|
| `0`  | RW     | `muxctrl_reg33` | The specific multiplexing of `HDMI_SCL` pins.<br />`0`: `GPIO6_7`<br />`1`: `HDMI_SCL` |

### `muxctrl_reg34`

Offset: `0x88`

SATA_LED_N0 pin mux control register

| Bits | Access | Name            | Description                                                                                  |
|------|--------|-----------------|----------------------------------------------------------------------------------------------|
| `0`  | RW     | `muxctrl_reg34` | The specific multiplexing of `SATA_LED_N0` pins.<br />`0`: `GPIO2_1`<br />`1`: `SATA_LED_N0` |

### `muxctrl_reg35`

Offset: `0x8C`

SATA_LED_N1 pin mux control register

| Bits | Access | Name            | Description                                                                                  |
|------|--------|-----------------|----------------------------------------------------------------------------------------------|
| `0`  | RW     | `muxctrl_reg35` | The specific multiplexing of `SATA_LED_N1` pins.<br />`0`: `GPIO2_2`<br />`1`: `SATA_LED_N1` |

### `muxctrl_reg36`

Offset: `0x90`

ETH_LED1 pin mux control register

| Bits | Access | Name            | Description                                                                            |
|------|--------|-----------------|----------------------------------------------------------------------------------------|
| `0`  | RW     | `muxctrl_reg36` | The specific multiplexing of `ETH_LED1` pins.<br />`0`: `GPIO5_6`<br />`1`: `ETH_LED1` |

### `muxctrl_reg37`

Offset: `0x94`

ETH_LED0 pin mux control register

| Bits | Access | Name            | Description                                                                           |
|------|--------|-----------------|---------------------------------------------------------------------------------------|
| `0`  | RW     | `muxctrl_reg37` | The specific multiplexing of `GPIO5_7` pins.<br />`0`: `GPIO5_7`<br />`1`: `ETH_LED0` |

### `muxctrl_reg38`

Offset: `0x98`

GPIO0_0 pin mux control register

| Bits | Access | Name            | Description                                                                           |
|------|--------|-----------------|---------------------------------------------------------------------------------------|
| `0`  | RW     | `muxctrl_reg38` | The specific multiplexing of `GPIO0_0` pins.<br />`0`: `GPIO0_0`<br />`1`: `RMII_CLK` |

### `muxctrl_reg39`

Offset: `0x9C`

GPIO0_1 pin mux control register

| Bits | Access | Name            | Description                                                                             |
|------|--------|-----------------|-----------------------------------------------------------------------------------------|
| `0`  | RW     | `muxctrl_reg39` | The specific multiplexing of `GPIO0_1` pins.<br />`0`: `GPIO0_1`<br />`1`: `RMII_TX_EN` |

### `muxctrl_reg40`

Offset: `0xA0`

GPIO0_2 pin mux control register

| Bits | Access | Name            | Description                                                                            |
|------|--------|-----------------|----------------------------------------------------------------------------------------|
| `0`  | RW     | `muxctrl_reg40` | The specific multiplexing of `GPIO0_2` pins.<br />`0`: `GPIO0_2`<br />`1`: `RMII_TXD0` |

### `muxctrl_reg41`

Offset: `0xA4`

GPIO0_3 pin mux control register

| Bits | Access | Name            | Description                                                                            |
|------|--------|-----------------|----------------------------------------------------------------------------------------|
| `0`  | RW     | `muxctrl_reg41` | The specific multiplexing of `GPIO0_3` pins.<br />`0`: `GPIO0_3`<br />`1`: `RMII_TXD1` |

### `muxctrl_reg42`

Offset: `0x48`

GPIO0_4 pin mux control register

| Bits | Access | Name            | Description                                                                              |
|------|--------|-----------------|------------------------------------------------------------------------------------------|
| `0`  | RW     | `muxctrl_reg42` | The specific multiplexing of `GPIO0_4` pins.<br />`0`: `GPIO0_4`<br />`1`: `RMII_CRS_DV` |

### `muxctrl_reg43`

Offset: `0xAC`

GPIO0_5 pin mux control register

| Bits | Access | Name            | Description                                                                            |
|------|--------|-----------------|----------------------------------------------------------------------------------------|
| `0`  | RW     | `muxctrl_reg43` | The specific multiplexing of `GPIO0_5` pins.<br />`0`: `GPIO0_5`<br />`1`: `RMII_RXD0` |

### `muxctrl_reg44`

Offset: `0xB0`

GPIO0_6 pin mux control register

| Bits | Access | Name            | Description                                                                            |
|------|--------|-----------------|----------------------------------------------------------------------------------------|
| `0`  | RW     | `muxctrl_reg44` | The specific multiplexing of `GPIO0_6` pins.<br />`0`: `GPIO0_6`<br />`1`: `RMII_RXD1` |

### `muxctrl_reg45`

Offset: `0xB4`

GPIO0_7 pin mux control register

| Bits | Access | Name            | Description                                                                             |
|------|--------|-----------------|-----------------------------------------------------------------------------------------|
| `0`  | RW     | `muxctrl_reg45` | The specific multiplexing of `GPIO0_7` pins.<br />`0`: `GPIO0_7`<br />`1`: `RMII_RX_ER` |

### `muxctrl_reg46`

Offset: `0xB8`

GPIO1_0 pin mux control register

| Bits | Access | Name            | Description                                                                            |
|------|--------|-----------------|----------------------------------------------------------------------------------------|
| `0`  | RW     | `muxctrl_reg46` | The specific multiplexing of `GPIO1_0` pins.<br />`0`: `GPIO1_2`<br />`1`: `UART3_TXD` |

### `muxctrl_reg47`

Offset: `0xBC`

| Bits | Access | Name            | Description                                                                            |
|------|--------|-----------------|----------------------------------------------------------------------------------------|
| `0`  | RW     | `muxctrl_reg47` | The specific multiplexing of `GPIO1_1` pins.<br />`0`: `GPIO1_2`<br />`1`: `UART3_RXD` |

GPIO1_1 pin mux control register

### `muxctrl_reg48`

Offset: `0xC0`

| Bits | Access | Name            | Description                                                                            |
|------|--------|-----------------|----------------------------------------------------------------------------------------|
| `0`  | RW     | `muxctrl_reg48` | The specific multiplexing of `GPIO1_2` pins.<br />`0`: `GPIO1_2`<br />`1`: `TEMPER_DQ` |

GPIO1_2 pin mux control register

### `muxctrl_reg49`

Offset: `0xC4`

GPIO1_3 pin mux control register

| Bits | Access | Name            | Description                                                                       |
|------|--------|-----------------|-----------------------------------------------------------------------------------|
| `0`  | RW     | `muxctrl_reg49` | The specific multiplexing of `GPIO1_3` pins.<br />`0`: `GPIO1_3`<br />`1`: `MDCK` |

### `muxctrl_reg50`

Offset: `0xC8`

GPIO1_4 pin mux control register

| Bits | Access | Name            | Description                                                                       |
|------|--------|-----------------|-----------------------------------------------------------------------------------|
| `0`  | RW     | `muxctrl_reg50` | The specific multiplexing of `GPIO1_4` pins.<br />`0`: `GPIO1_4`<br />`1`: `MDIO` |