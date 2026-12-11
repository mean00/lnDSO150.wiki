**Make sure you have cloned the submodules**

You 'll need make, cmake, rust (2024) and a toolchain for your target (arm or riscv)
I'd suggest using arm-gcc-2020q4 for arm, from here [xpack](https://github.com/xpack-dev-tools/arm-none-eabi-gcc-xpack/releases)



## 1- Build options

Use the preset : mkdir build && cd build &&  cmake --preset XXXX .. && make
with preset:
- normal for regular Jyetech
- gd32f3 for diy mod
- fnirsi for fnirsi boards (CH32F103 based)


The result will be : 
- an elf file with the name along lnDSO_M3_mod_hstep_72M.elf
- a bin file such as lnDSO_M3_mod_hstep_72M_USB.elf.checksumed.bin (mainly for DFU)
