### Trigorilla 1.1
If you have installed one of the new Trigorilla 1.1, the servo pins are inverted and it needs further changes to use BLTouch.
Check the upper right corner of the board for "Trigorilla 1.1". Also check the servo pins, if you have Trigorilla 1.1 the pin header is pre soldered to "S1"

![Trigorilla 1.1][trigorilla11]
![Trigorilla 1.1 Pins][trigorilla11pins]

### Changes for Trigorilla 1.1
Go into "pins_TRIGORILLA_14.h" and edit lines 98-112 to this: 

```
#ifdef NUM_SERVOS
  #define SERVO0_PIN 5

  #if NUM_SERVOS > 1
    #define SERVO1_PIN 4
  #endif

  #if NUM_SERVOS > 2
    #define SERVO2_PIN 11
  #endif

  #if NUM_SERVOS > 3
    #define SERVO3_PIN 6
  #endif
#endif
```

[trigorilla11]: https://kore.cc/i3mega/download/images/blt/wiki/trigorillav1_1-small.jpg "Trigorilla 1.1"
[trigorilla11pins]: https://kore.cc/i3mega/download/images/blt/wiki/trigorillav1_1-servopins.jpg "Trigorilla 1.1 Pins"