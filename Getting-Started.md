## What You Need (Bare minimum)

* Arduino Uno (or [similar](http://www.taydaelectronics.com/arduino-uno-r3-board-mega328.html))

* [Raspberry Pi 3](https://www.amazon.com/Raspberry-Pi-RASPBERRYPI3-MODB-1GB-Model-Motherboard/dp/B01CD5VC92) (or any RPi with a Bluetooth adptr)

* [Raspbian](https://www.raspberrypi.org/downloads/raspbian/) installed on a micro SD card (8gb or more)

* [HC 05](https://www.amazon.com/HC-05-Bluetooth-Pass-through-Wireless-Communication/dp/B01G9KSAF6) or [HC 06](http://www.taydaelectronics.com/hc-06-bluetooth-transceiver-module.html ) Bluetooth Module(http://www.taydaelectronics.com/hc-06-bluetooth-transceiver-module.html )

* Micro-USB power supply for RPi 

* Breadboard, jumper wires, and LED for testing

* PC or Mac with [Arduino IDE](https://www.arduino.cc/en/main/software) installed

* Monitor, HDMI cable, Keyboard and Mouse (for RPi)

* Internet connection on RPi 

* 45 min - 1 hr spare time

* This guide!

## Circuit Setup

The first thing we need to do is set up a circuit for the Arduino to run. Starting with an end goal in mind is usually a good idea. This is the simple circuit we are going to build with the end goal of blinking an LED a certain number of times. 

The first step in this process is to seat the Bluetooth module to the board. 
![](https://github.com/ThatOneKid21/RaspberryPi_Arduino_Bluetooth/blob/master/Step_1.png)
For the Bluetooth module to be able to access the serial terminal, it needs to be connected to the Transmit and Receiving terminals on the Arduino. For the UNO, the default is Digital 0 for Receiving (Rx) and Digital 1 for Transmitting (Tx). 
Connect the Bluetooth module node marked Rx to the Digital 1 port (Tx) and the node marked Tx to the Digital 0 port (Rx). This gives the Bluetooth module direct access to the serial terminal, enabling it to transmit and receive data. To power up the module, connect the VCC node to the 5V pin on the Arduino and the GND node to any GND pin on the Arduino.
![](https://github.com/ThatOneKid21/RaspberryPi_Arduino_Bluetooth/blob/master/Step_2.png) 
Next we will wire an LED to blink via a digital output pin. Connect a wire from a digital output pin (I chose 9 for this example) to a spot on the bread board. Next connect the anode of the LED (the longer side) to the same node as the wire, a resistor in series with the LED (to the cathode), and then the resistor to ground. Current will always flow through a diode from anode to cathode, but never from cathode to anode; so if your LED does not light up later on, make sure your LED is wired in the correct direction. 
![](https://github.com/ThatOneKid21/RaspberryPi_Arduino_Bluetooth/blob/master/Step_3.png)
Pro Tip: A good way to remember the direction current flows through a diode is to remember that Ana chases Cats. Like Ana, the current runs toward her Cat. Ana chases Cats :P 

If everything goes correctly, you should see a small red blinking light on your module once you connect the 5V pin. This means the device is on but not currently connected to anything. When the device is paired and connected, the light flashes intermittantly about once every 8-10 seconds, but right now it should look like this, if not, the module may be defective or power might not be reaching the device. 

![](https://github.com/ThatOneKid21/RaspberryPi_Arduino_Bluetooth/blob/master/LLi9H3.gif)

## Raspberry Pi Setup
If you have a Raspberry Pi 3, you are in luck because you will not have to set up a bluetooth adapter, which can be a real pain because not all adapters play nice with RPi. I used my RPi 3 with Raspbian installed and bluetooth was already installed and ready to use. 

## Arduino Setup


## Completed Project
