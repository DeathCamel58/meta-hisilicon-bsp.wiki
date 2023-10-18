Datasheets for various HiSilicon SoC's can be found on the [datasheets](https://github.com/DeathCamel58/meta-hisilicon-bsp/wiki/Datasheets) page.

The ARM IP blocks that I've found being used can be found [here](https://github.com/DeathCamel58/meta-hisilicon-bsp/wiki/Generic-ARM-IP-Blocks)

Documentation of HiSilicon's custom IP block for SPI NAND flash can be found [here](https://github.com/DeathCamel58/meta-hisilicon-bsp/wiki/Storage-Flash-Controller).

Additional stuff in the sidebar.

Here's some other useful repositories:
* [hisi-initregtable-go-parser](https://github.com/OpenHisiIpCam/hisi-initregtable-go-parser) - The vendor's U-Boot code has an `init_registers()` function that will iterate over a register table appended to U-Boot to set a bunch of the registers. Useful for finding out what vendor is doing to init the SoC.
* [registers-description](https://github.com/OpenHisiIpCam/registers-description), which is a repo of HiSilicon SystemRDL files, and a convenient web UI for documented registers. This is a WIP, and there's going to be missing information, but they take PRs (like the one I did).


If I run across other repositories that are useful, I'll link them here.