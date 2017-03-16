## What You Need (Bare minimum)

* Arduino Uno (or [similar](http://www.taydaelectronics.com/arduino-uno-r3-board-mega328.html))

* [Raspberry Pi 3](https://www.amazon.com/Raspberry-Pi-RASPBERRYPI3-MODB-1GB-Model-Motherboard/dp/B01CD5VC92) (or any RPi with a Bluetooth adptr)

* [Raspbian](https://www.raspberrypi.org/downloads/raspbian/) installed on a micro SD card (8gb or more)

* [HC 05](https://www.amazon.com/HC-05-Bluetooth-Pass-through-Wireless-Communication/dp/B01G9KSAF6) or [HC 06](http://www.taydaelectronics.com/hc-06-bluetooth-transceiver-module.html ) Bluetooth Module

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

If you have a Raspberry Pi 3, you are in luck because you will not have to set up a bluetooth adapter, which can be a real pain because not all adapters play nice with RPi. I used my RPi 3 with Raspbian installed and bluetooth was already installed and ready to use. The first thing that needs to be done is installing Python. Using the terminal:

`sudo apt-get install python-serial`

Next, download and save the file in this repo entitled [Led_ASMV_Reading.py](https://github.com/ThatOneKid21/RaspberryPi_Arduino_Bluetooth/blob/master/Led_ASMV_Reading.py) in the pi folder (top folder)

To run the code enter the following into the terminal:

`python Led_ASMV_Reading.py`

The arduino will need to be set up before the code can do anything

While you are at it, go ahead and pair the HC 05 module with the Pi by clicking on the bluetooth icon in the top right corner and clicking on pair. 

## Arduino Setup

The first and most important step is to make sure that the wiring is correct. This is what tripped me up the most. Make sure the correct wires go to and from the bluetooth module and the LED is not inserted backwards.

Next, download the [arduino sketch](https://github.com/ThatOneKid21/RaspberryPi_Arduino_Bluetooth/blob/master/sketch_feb24a/sketch_feb24a.ino) from this repo. Make sure it is in an appropriately titled folder, else it may have problems running. 

### When uploading the sketch, unplug the Rx and Tx wires from the bluetooth module before uploading the sketch
Not doing so will cause the upload to fail.

Upload the sketch, run the python code and you should be blinking lights to your heart's content!