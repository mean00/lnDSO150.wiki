**Make sure you have cloned the submodules**

You 'll need make, cmake and a toolchain for your target (arm or riscv)
I'd suggest using arm-gcc-2020q4 for arm, from here [xpack](https://github.com/xpack-dev-tools/arm-none-eabi-gcc-xpack/releases)

## 1- Edit platform config 
Give the path to the toolchain

## 2- Edit mcuSelect.cmake 
Select your chip

If you are using the default chip (STM32F103) the settings are : 

        SET(LN_ARCH            "ARM" CACHE INTERNAL "")

        SET(LN_MCU             "M3"  CACHE INTERNAL "")

        SET(LN_MCU_FLASH_SIZE  128   CACHE INTERNAL "")

        SET(LN_MCU_RAM_SIZE    20    CACHE INTERNAL "")

Don't enable picolibc if you dont have it installed

You can also set LN_MCU_SPEED to overclock/underclock the MCU
For example : 

        SET(LN_MCU_SPEED 96000000  CACHE INTERNAL "")

/!\ With a STM32F103 chip, if you are not using a 72Mhz clock, you'll loose USB /!\

## 3- build

        mkdir build && cd build && cmake .. && make

The result will be an elf file with the name along lnDSO_M3_mod_hstep_72M.elf

If need be, convert it to a bin file 

        arm-none-eabi-objcopy -Obinary thefile.elf thefile.bin
