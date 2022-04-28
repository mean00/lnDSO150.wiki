The vanilla DS0150 is using the same pins to send data to the screen and to control the rotary encoder, exclusively/

The problem is that if you miss one rotary event, you'll miss the rotation altogether, hence the poor reponsiveness of the unit

There is a very simple modification to do to make it much better : 



- Cut the 2 dupont below the 2 left pins of the daughter board (it probably works without cutting)
- Connect them to PB14/PB15

That way we wont miss rotary event whatever the screen is doing

Option 1 : Solder on the rotary encoder itself
------------

![screenshot](https://github.com/mean00/lnDSO150/blob/master/wiki/rot2b.jpg?raw=true "front")

Option 2 : Solder on connector
------------


![screenshot](https://github.com/mean00/lnDSO150/blob/master/wiki/rot3.jpg?raw=true "front")
