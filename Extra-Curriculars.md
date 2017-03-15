## Astable Multivibrator
![](https://github.com/ThatOneKid21/RaspberryPi_Arduino_Bluetooth/blob/master/alAZ3o.gif)

As an extra to my project, I created an astable multivibrator. This is circuit that was commonly used and is still somewhat applicable today where parts (i.e. timers, mosfets, relays) are unavaliable. It is a square wave generator that uses 2 BJTs, two capacitors, 4 resistors, and a DC voltage source. Square waves are very nice to deal with in computer engineering so why not throw in a basic square wave generator. 

![](https://upload.wikimedia.org/wikipedia/commons/6/6a/Transistor_Multivibrator.svg)

This is a schematic of the kind of multivibrator I created, where square waves can be measured on the positive side of each capacitor and are inverses of one another. I played around with the parts quite a bit because it is a very delicate circuit to deal with, and the capacitors must charge and discharge correctly to achieve this switching effect. 

### Parts: 
* 2 x LEDs
* 2 x 10uF Electrolytic Capacitors
* 2 x 1kΩ Resistors
* 2 x 100kΩ Resistors
* 2 x 2N3904 BJTs (borrowed from Miami University)
* 5V DC Source
