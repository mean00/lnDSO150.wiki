The following MCU are supported by changing mcuSelect.cmake (text file) : 
* STM32F103 (normal jyetech)
* GD32F303 (DIY mod, the GD32F303 is much faster)
* CH32F103 (Limited support) : Used on FNIRSI clones. Limitation is caused by either hw changes from FNIRSI or limited flash on that chip.

If you have a MCU with only 64 kB of flash (GD32F103 or CH32F103) be sure to build
with
-DUSE_SMALLFOOTPRINT=1

That will disable usb , font antialising and some graphics so it fits in 64 kB