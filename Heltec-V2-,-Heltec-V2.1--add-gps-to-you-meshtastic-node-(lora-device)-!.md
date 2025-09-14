_.. this applies based on the current firmware from meshtastic (these devices are unsupported already).. see compiled firmwares on the main page here !_

Pretty simple task 
a few tools needed and parts : 
- soldering iron (T100 or something small is best suited)
- a gps module + wires that come with it (like the ones we use on quadcopters) i used an old one for testing 
- patience and cofee or tea ☕

pins to solder to in this case : 
pins are described here for my [heltec board v2.1](https://github.com/meshtastic/firmware/blob/master/variants/esp32/heltec_v2.1/variant.h)

`#undef GPS_RX_PIN`
`#undef GPS_TX_PIN`
`#define GPS_RX_PIN 36`
`#define GPS_TX_PIN 33`

<img width="1700" height="600" alt="image" src="https://github.com/user-attachments/assets/78b0bafa-35e9-4dde-bc1c-d40b368d501f" />
