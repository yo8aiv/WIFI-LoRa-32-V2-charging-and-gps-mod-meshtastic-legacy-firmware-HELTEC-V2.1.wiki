_.. this applies based on the current firmware from meshtastic (these devices are unsupported already).. see compiled firmwares on the main page here !_

Pretty simple task 
a few tools needed and parts : 
- soldering iron (T100 or something small is best suited)
- a gps module + wires that come with it (like the ones we use on quadcopters) i used an old one for testing 
- patience and cofee or tea ☕

pins to solder to in this case : 
pins are described here for my [heltec board v2.1](https://github.com/meshtastic/firmware/blob/master/variants/esp32/heltec_v2.1/variant.h)

>> #undef GPS_RX_PIN
>>
>> #undef GPS_TX_PIN
>>
>> #define GPS_RX_PIN 36
>>
>> #define GPS_TX_PIN 33
>>

_pins have to be inverted in some cases for this to work, example : RX GPS to TX device_
<img width="543" height="324" alt="image" src="https://github.com/user-attachments/assets/55c2bd06-39c5-4b4b-9691-cd18b51dc99f" />

___if board doesn't boot only add 36 to RX, leeaving TX empty___
___(it seems to be conflicting with something in this firmware)___

<img width="820" height="397" alt="gpsmodWIFI-LoRa-32-heltecV2 1" src="https://github.com/user-attachments/assets/6afc9a76-a010-4593-a9f2-19f27187fec5" />
 
and there's the result !
<img width="446" height="161" alt="gpsmodHeltecv2" src="https://github.com/user-attachments/assets/1f55df80-d89d-47c6-a9fd-b5f9cfd1171e" />


Good luck ... and let me know if you need some help !!