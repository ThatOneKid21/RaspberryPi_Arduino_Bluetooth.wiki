## Common Problems

* Arduino sketch won't upload
- Check that your Rx and Tx wires are disconnected

* Module light won't turn on
- Make sure you supply it with 5V

* Blinking LED won't blink
- Make sure the LED is inserted the correct way (try flipping it around)

## Problems I Ran Into

* RFCOMM port errors
- Play around with RFCOMM settings. My python script was saying that RFCOMM could not be accessed and after messing with some of the settings and following the advice of various links which can be found [here](https://github.com/ThatOneKid21/RaspberryPi_Arduino_Bluetooth/wiki/Resources-and-Documentation)

* RPi Crashing 
- This is an itermittant problem caused by the script not closing propperly and the sdcard running out of space. It usually takes an hour or so after first running the script on a 16gb sd card for the rpi to give up. This was fixed by updating python and raspbian.

* Bluez-util
- This is an outdated and no long supported version of bluetooth utilities. The new utility can be run by typing bluetoothctl into the terminal. This will give updates on how the bluetooth module on the Pi is functioning and the HC modules connection status. 
