ARM has some generic IP blocks available for license. This allows a SoC manufacturer to essentially just import a
prebuilt block for their SoC.

This is the list of generic IP blocks I've found when working with the chips.

**REQUEST**: If you've done work on any of the HiSilicon SoC's, please help me out with this information based on what
you've encountered during your work. File a PR, and I'd love to update this!

## UART

When working on the `Hi3520D`, I found out that all the UART registers
are [`ARM PL011`](https://developer.arm.com/documentation/ddi0183/g/) devices.

## Timers

When working on the `Hi3520D`, I found out that all the timers on this SoC
are [`ARM SP804`](https://developer.arm.com/documentation/ddi0271/latest/) devices.

## Watchdog

When working on the `Hi3520D`, I found out that the watchdog on this SoC is
an [`ARM SP805`](https://developer.arm.com/documentation/ddi0270/b/) device.
