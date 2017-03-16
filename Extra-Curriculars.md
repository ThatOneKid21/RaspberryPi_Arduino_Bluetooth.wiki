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

### Project Useage
I used this multivibrator to show that each system could send and receive data. The python script I wrote has two functions: Blink an LED a given amount of times, and returning which light of the multivibrator is on. The LEDs are almost for show, to demonstrate to immediate onlookers what is going on, while also providing me a way of checking the functionality of the circuit without a DMM (Digital Multimeter). Each of these functions is coded in each of the systems, the python providing a familiar user interface and network functionality, while the arduino measures and returns values. This symbiotic relationship between each of the code structures allows the system to work. 