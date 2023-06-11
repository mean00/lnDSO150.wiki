The vanilla DSO150 is using the same pins to send data to the screen and to read the rotary encoder.
The pins are reconfigured on the fly from input to output and back depending on the usage.

It means that if the screen is being refreshed, some rotary events are missed or delayed.
That will make the rotary encoder feels unresponsive.

There is a very simple modification to do to make it much better : Connect them to PB14/PB15, which are not used.
That way we wont miss rotary event whatever the screen is doing and we can use plain pin interrupts

This is the simplest way to do it 


![screenshot](https://github.com/mean00/lnDSO150/blob/master/wiki/dso_usb3.png?raw=true "usb")

Move away R5 and R6, so that you can revert the modification by putting them back (they are 1kOhms resistors)
Connect them to PB14/PB16

If you use the small PCB to hold the rotary encoder, the pins to connect are the Two on the **left**.