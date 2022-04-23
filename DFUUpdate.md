
# DFU mode

You must have a bootloader and a USB connector plugin


# Enter DFU
There are 3 ways to enter DFU : 
- Automatically: If the firmware is detected as being corrupted you'll go automatically to DFU
- DFU-util will reboot the DSO into DFU mode
- If you press the "OK" button while powering on the DSO, it will go to DFU mode

# DFU update

You can now update or reflash the product using dfu-util for example

` dfu-util -d 1d50:6021  -s 0x08002000:leave -D xxxxx.bin `

Ignore the dfu-util error at the end, then reboot the unit.
