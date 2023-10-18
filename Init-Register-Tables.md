ARM has some generic IP blocks available for license. This allows a SoC manufacturer to essentially just import a
prebuilt block for their SoC.

This is the list of generic IP blocks I've found when working with the chips.

**REQUEST**: If you've done work on any of the HiSilicon SoC's, please help me out with this information based on what
you've encountered during your work. File a PR, and I'd love to update this!

## UART

When working on the `Hi3520D`, I found out that all the UART registers
are [`ARM PL011`](https://developer.arm.com/documentation/ddi0183/g/) devices.

<details>

<summary>Known Addresses</summary>

| Chip                          | Start Address | End Address  | Name  | Remarks                                                                    |
|-------------------------------|---------------|--------------|-------|----------------------------------------------------------------------------|
| `Hi3511`                      | `0x101F1000`  | `0x101F1FFF` | UART0 |                                                                            |
| `Hi3511`                      | `0x101F2000`  | `0x101F2FFF` | UART1 |                                                                            |
| `Hi3511`                      | `0x101F3000`  | `0x101F3FFF` | UART2 |                                                                            |
| `Hi3515`                      | `0x20090000`  | `0x2009FFFF` | UART0 |                                                                            |
| `Hi3515`                      | `0x200A0000`  | `0x200AFFFF` | UART1 |                                                                            |
| `Hi3515`                      | `0x200B0000`  | `0x200BFFFF` | UART2 |                                                                            |
| `Hi3515`                      | `0x200C0000`  | `0x200CFFFF` | UART3 |                                                                            |
| `Hi3516`                      | `0x20080000`  | `0x2008FFFF` | UART0 |                                                                            |
| `Hi3516`                      | `0x20090000`  | `0x2009FFFF` | UART1 |                                                                            |
| `Hi3516`                      | `0x200A0000`  | `0x200AFFFF` | UART2 |                                                                            |
| `Hi3516`                      | `0x200B0000`  | `0x200BFFFF` | UART3 |                                                                            |
| `Hi3518`                      | `0x20080000`  | `0x2008FFFF` | UART0 |                                                                            |
| `Hi3518`                      | `0x20090000`  | `0x2009FFFF` | UART1 |                                                                            |
| `Hi3518`                      | `0x200A0000`  | `0x200AFFFF` | UART2 | This space is available for the `Hi3518A`, and reserved for the `Hi3518C`. |
| `Hi3519`                      | `0x12100000`  | `0x12100FFF` | UART0 |                                                                            |
| `Hi3519`                      | `0x12101000`  | `0x12101FFF` | UART1 |                                                                            |
| `Hi3519`                      | `0x12102000`  | `0x12102FFF` | UART2 |                                                                            |
| `Hi3519`                      | `0x12103000`  | `0x12103FFF` | UART3 |                                                                            |
| `Hi3519`                      | `0x12104000`  | `0x12104FFF` | UART4 |                                                                            |
| `Hi3519V100`                  | `0x12100000`  | `0x12100FFF` | UART0 |                                                                            |
| `Hi3519V100`                  | `0x12101000`  | `0x12101FFF` | UART1 |                                                                            |
| `Hi3519V100`                  | `0x12102000`  | `0x12102FFF` | UART2 |                                                                            |
| `Hi3519V100`                  | `0x12103000`  | `0x12103FFF` | UART3 |                                                                            |
| `Hi3519V100`                  | `0x12104000`  | `0x12104FFF` | UART4 |                                                                            |
| `Hi3520`                      | `0x20090000`  | `0x2009FFFF` | UART0 |                                                                            |
| `Hi3520`                      | `0x200A0000`  | `0x200AFFFF` | UART1 |                                                                            |
| `Hi3520`                      | `0x200B0000`  | `0x200BFFFF` | UART2 |                                                                            |
| `Hi3520`                      | `0x200C0000`  | `0x200CFFFF` | UART3 |                                                                            |
| `Hi3520D`/`Hi3515A`/`Hi3515C` | `0x20080000`  | `0x2008FFFF` | UART0 |                                                                            |
| `Hi3520D`/`Hi3515A`/`Hi3515C` | `0x20090000`  | `0x2009FFFF` | UART1 |                                                                            |
| `Hi3520D`/`Hi3515A`/`Hi3515C` | `0x200A0000`  | `0x200AFFFF` | UART2 |                                                                            |
| `Hi3520D`/`Hi3515A`/`Hi3515C` | `0x200B0000`  | `0x200BFFFF` | UART3 |                                                                            |
| `Hi3531`                      | `0x20080000`  | `0x2008FFFF` | UART0 |                                                                            |
| `Hi3531`                      | `0x20090000`  | `0x2009FFFF` | UART1 |                                                                            |
| `Hi3531`                      | `0x200A0000`  | `0x200AFFFF` | UART2 |                                                                            |
| `Hi3531`                      | `0x200B0000`  | `0x200BFFFF` | UART3 |                                                                            |
| `Hi3535`                      | `0x20080000`  | `0x2008FFFF` | UART0 |                                                                            |
| `Hi3535`                      | `0x20090000`  | `0x2009FFFF` | UART1 |                                                                            |
| `Hi3535`                      | `0x200A0000`  | `0x200AFFFF` | UART2 |                                                                            |
| `Hi3535`                      | `0x200B0000`  | `0x200BFFFF` | UART3 |                                                                            |

</details>

## Timers

When working on the `Hi3520D`, I found out that all the timers on this SoC
are [`ARM SP804`](https://developer.arm.com/documentation/ddi0271/latest/) devices.

<details>

<summary>Known Addresses</summary>

| Chip                         | Start Address | End Address  | Name     |
|------------------------------|---------------|--------------|----------|
| `Hi3511`                     | `0x101E2000`  | `0x101E2FFF` | Timer0/1 |
| `Hi3511`                     | `0x101E3000`  | `0x101E3FFF` | Timer2/3 |
| `Hi3515`                     | `0x20000000`  | `0x2000FFFF` | Timer0/1 |
| `Hi3515`                     | `0x20010000`  | `0x2001FFFF` | Timer2/3 |
| `Hi3516`                     | `0x20000000`  | `0x2000FFFF` | Timer0/1 |
| `Hi3516`                     | `0x20010000`  | `0x2001FFFF` | Timer2/3 |
| `Hi3518`                     | `0x20000000`  | `0x2000FFFF` | Timer0/1 |
| `Hi3518`                     | `0x20010000`  | `0x2001FFFF` | Timer2/3 |
| `Hi3519`                     | `0x12000000`  | `0x12000FFF` | Timer0/1 |
| `Hi3519`                     | `0x12001000`  | `0x12001FFF` | Timer2/3 |
| `Hi3519`                     | `0x12002000`  | `0x12002FFF` | Timer4/5 |
| `Hi3519V100`                 | `0x12000000`  | `0x12000FFF` | Timer0/1 |
| `Hi3519V100`                 | `0x12001000`  | `0x12001FFF` | Timer2/3 |
| `Hi3519V100`                 | `0x12002000`  | `0x12002FFF` | Timer4/5 |
| `Hi3520`                     | `0x20000000`  | `0x2000FFFF` | Timer0/1 |
| `Hi3520`                     | `0x20010000`  | `0x2001FFFF` | Timer2/3 |
| `Hi3520`                     | `0x20020000`  | `0x2002FFFF` | Timer4/5 |
| `Hi3520`                     | `0x20030000`  | `0x2003FFFF` | Timer6/7 |
| `Hi3520`/`Hi3515A`/`Hi3515C` | `0x20000000`  | `0x2000FFFF` | Timer0/1 |
| `Hi3520`/`Hi3515A`/`Hi3515C` | `0x20010000`  | `0x2001FFFF` | Timer2/3 |
| `Hi3520`/`Hi3515A`/`Hi3515C` | `0x20130000`  | `0x2013FFFF` | Timer4/5 |
| `Hi3520`/`Hi3515A`/`Hi3515C` | `0x20140000`  | `0x2014FFFF` | Timer6/7 |
| `Hi3531`                     | `0x20000000`  | `0x2000FFFF` | Timer0/1 |
| `Hi3531`                     | `0x20010000`  | `0x2001FFFF` | Timer2/3 |
| `Hi3531`                     | `0x20130000`  | `0x2013FFFF` | Timer4/5 |
| `Hi3531`                     | `0x20140000`  | `0x2014FFFF` | Timer6/7 |
| `Hi3535`                     | `0x20000000`  | `0x2000FFFF` | Timer0/1 |
| `Hi3535`                     | `0x20010000`  | `0x2001FFFF` | Timer2/3 |
| `Hi3535`                     | `0x20130000`  | `0x2013FFFF` | Timer4/5 |
| `Hi3535`                     | `0x20140000`  | `0x2014FFFF` | Timer6/7 |

</details>

## Watchdog

When working on the `Hi3520D`, I found out that the watchdog on this SoC is
an [`ARM SP805`](https://developer.arm.com/documentation/ddi0270/b/) device.

<details>

<summary>Known Addresses</summary>

| Chip                         | Start Address | End Address  | Name     |
|------------------------------|---------------|--------------|----------|
| `Hi3511`                     | `0x101E1000`  | `0x101E1FFF` | WatchDog |
| `Hi3515`                     | `0x20040000`  | `0x2004FFFF` | WatchDog |
| `Hi3516`                     | `0x20300000`  | `0x2030FFFF` | WatchDog |
| `Hi3518`                     | `0x20040000`  | `0x2004FFFF` | WatchDog |
| `Hi3519`                     | `0x12080000`  | `0x1208FFFF` | WatchDog |
| `Hi3519V100`                 | `0x12080000`  | `0x1208FFFF` | WatchDog |
| `Hi3520`                     | `0x20040000`  | `0x2004FFFF` | WatchDog |
| `Hi3520`/`Hi3515A`/`Hi3515C` | `0x20040000`  | `0x2004FFFF` | WatchDog |
| `Hi3531`                     | `0x20040000`  | `0x2004FFFF` | WatchDog |
| `Hi3535`                     | `0x20040000`  | `0x2004FFFF` | WatchDog |

</details>
