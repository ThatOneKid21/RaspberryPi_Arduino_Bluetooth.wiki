This is a simple but thorough guide to setting up a serial connection between a Raspberry Pi 3 (with built in bluetooth) and an arduino with a HC 05 or 06 Bluetooth module.

## Background

![](https://github.com/ThatOneKid21/RaspberryPi_Arduino_Bluetooth/blob/master/File_000.jpeg)

The main piece of hardwear that I am interfacing with is the HC 05. It is a bluetooth module with quite a few features. It can enable AT mode with a button press and has pins to accommodate transfer and reception, power and ground, bluetooth state (Slave vs Master), and a spare enable pin. This project will not require the use of the state nor enable pins because we will not need to deal with the state of the module and it does not change. 

The arduino side will be controlling a blinking led with a simple circuit, as well as reading and returning the current state of an oscillating astable multivibrator circuit. To do this it will read in a string constantly and when it receives a specific string 'abcd', it returns the current state of the ASMV circuit to the serial monitor. If the input is an int, it blinks an LED by calling the default arduino blink method (int) number of times. 

The Raspberry Pi side will be interfacing with the user, prompting for inputs to the arduino system. The python script is comprised of multiple 'while' loops that control the state of the system, while sending requests to the arduino via the bluetoothSerial.write("*input string*"). It will also output the serial monitor of the arduino in the Raspbian terminal since the serial connection is shared by each platform. This is the method of data transfer on which the entire project relies. 

## Purpose and Goal

The purpose of this project is to stand as a base for other DIY Bluetooth projects and NOT to 'WOW' with spectacular intricacy or complex circuits. This is designed to be the most basic, modern guide for a Bluetooth connection between an Arduino and a Raspberry Pi. In my digging around the internet, I found one simalar project [[1]](http://www.uugear.com/portfolio/bluetooth-communication-between-raspberry-pi-and-arduino/) circa 2014 with outdated software that has been phased out by Raspbian updates and changes to their Git file trees. I solved these problems by finding newer software to relace it and learning how to use it. What I have learned and accomplished in this project will be used in my final project and group project, creating a Python based webserver on the RPi to accompany and control its Arduino companion. 



