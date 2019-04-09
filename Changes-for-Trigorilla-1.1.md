### Trigorilla 1.1
If you have installed one of the new Trigorilla 1.1, the servo pins are inverted and it needs further changes to use BLTouch.
Check the upper left corner of the board for "Trigorilla 1.1". Also check the servo pins, if you have Trigorilla 1.1 the pin header is pre soldered to "S1"

![Trigorilla 1.1][trigorilla11]
![Trigorilla 1.1 Pins][trigorilla11pins]

### Changes for Trigorilla 1.1
Go into "configuration.h" and edit line 1964 to this: 

```
#define TRIGORILLA_VERSION 1
```

[trigorilla11]: https://kore.cc/i3mega/download/images/blt/wiki/trigorillav1_1-small.jpg "Trigorilla 1.1"
[trigorilla11pins]: https://kore.cc/i3mega/download/images/blt/wiki/trigorillav1_1-servopins.jpg "Trigorilla 1.1 Pins"