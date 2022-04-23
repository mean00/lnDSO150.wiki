
# Introduction

The CH32F103 chip only has 64 kB of flash, so no booloader, no DFU update and no fancy graphics



## Flashing with blackmagic

You'll have to replace /dev/XXXX by the port the blackmagic is connected to


`arm-none-eabi-gdb -ex "target extended-remote /dev/XXXXX" -ex "monitor swdp_scan" -ex "attach 1" -ex "mon option erase" -ex "load ch32DSO150.elf" -ex "compare-sections" -ex "set confirm off" -ex "file ch32DSO150.elf"`

Reboot, you should see the splash screen


## Flashing with stlink v2

Download the stlink utilities ( as of now https://github.com/stlink-org/stlink/releases/tag/v1.6.1 )
Take the **stlink-1.6.1-x86_64-w64-mingw32.zip** version if you are running a recent windows (64 bits).

Fetch the 2 binaries for you (probably stm32f1 bootloader and app) then :

`st-flash write ch32DSO.bin     0x8000000`


## Reverting to vanilla/stock formware (STLink v2)
Download firmware from jyetech and unzip it

Power the board through SWD, or power it on normally without 3.3v on the SWD interface, not both!

`st-flash --format ihex write 113-15001-064.hex`

(replace the xxxx.hex by the correct name)

You shouldnt have issue with serial number as we dont modify the e2prom, but i'm not 100% sure
