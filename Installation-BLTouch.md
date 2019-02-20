### What is needed?  
- BLTouch or a clone  
- BLTouch Mount - [Link](https://www.thingiverse.com/thing:2824005)  
- Wires for wiring  

### BLTouch Mount
Due to the heat in the print head, the holder should also be able to withstand the heat. I had my holder printed with ABS, but PETG is supposed to work as well.

### Assembly
The holder can be screwed directly to the top cover of the printhead. Make sure that the holder is mounted and screwed as far away from the hot end as possible. 
 
![BLTouch Mount 01][mount01]

In order for the BLTouch to work correctly, you must also check the path of the BLTouch pin. In the extended state the pin must be lower than the nozzle, in the retracted state the pin must be above the nozzle. You may therefore need to adjust the height of the holder with washers. 
 
![BLTouch Mount 01][mount02]

### Wiring
- Remove the printhead cover and the interface board and solder the two pins as shown in the picture.

![wiring][wiring]

- Assemble the BLTouch signal and ground (black and white) with a 2-pole Dupont connector or solder it directly on the pins shown above.  
- Use cables and lay them parallel to the rest of the cable chain up to the inside of the case to the mainboard.
- Connect the cables with the marked contacts (pin header is marked and already soldered).  

![trigorilla][trigorilla]

- Ready! :-)  

[mount01]: https://kore.cc/i3mega/download/images/blt/wiki/mount01.jpg "BLTouch Mount 01"
[mount02]: https://kore.cc/i3mega/download/images/blt/wiki/mount02.jpg "BLTouch Mount 01"
[wiring]: https://kore.cc/i3mega/download/images/blt/wiki/hotend.jpg "wiring"
[trigorilla]: https://kore.cc/i3mega/download/images/blt/wiki/trigorilla.jpg "trigorilla"

### Quelle
Tutorial - [DerDominik](https://github.com/DerDominik/Marlin-AnycubicI3Mega-BLTouch/wiki)  
BLTouch Mount - https://www.thingiverse.com/thing:2824005  
BLTouch wiring - https://www.thingiverse.com/groups/anycubic-i3-mega/forums/general/topic:29250 respectively https://www.thingiverse.com/asset:77951