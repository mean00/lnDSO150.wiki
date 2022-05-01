The vanilla DSO150 is using the same pins to send data to the screen and to read the rotary encoder.
The pins are reconfigured on the fly from input to output and back depending on the usage.

It means that if the screen is being refreshed, some rotary events are missed or delayed.
That will make the rotary encoder feels unresponsive.

There is a very simple modification to do to make it much better : Connect them to PB14/PB15, which are not used.
That way we wont miss rotary event whatever the screen is doing and we can use plain pin interrupts

**You have to disconnect the rotary pins from PCB, else  you'll get noise from the LCD **
( it is easy to revert if you want to)

You have 2 options : 
- Cut the 2 left riser pin

![screenshot](https://github.com/mean00/lnDSO150/blob/master/wiki/rot2b.jpg?raw=true "front")

- Cut below the top left and top right pins on the rotary encoder itself to separate it from the PCB tracks

(the other wires are for the debug interface)

![screenshot](https://github.com/mean00/lnDSO150/blob/master/wiki/rot3.jpg?raw=true "front")
