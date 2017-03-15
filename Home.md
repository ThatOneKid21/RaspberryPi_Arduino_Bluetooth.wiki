This is a simple but thorough guide to setting up a serial connection between a Raspberry Pi 3 (with built in bluetooth) and an arduino with a HC 05 or 06 Bluetooth module appropriately connected.

## Background



## What you will need (Bare minimum)

* Arduino Uno (or similar)
    http://www.taydaelectronics.com/arduino-uno-r3-board-mega328.html
* Raspberry Pi 3 (or any RPi with a Bluetooth adptr)
    https://www.amazon.com/Raspberry-Pi-RASPBERRYPI3-MODB-1GB-Model-Motherboard/dp/B01CD5VC92
* Raspbian installed on a micro SD card (8gb or more)
* HC 05 or HC 06 Bluetooth Module
    https://www.amazon.com/HC-05-Bluetooth-Pass-through-Wireless-Communication/dp/B01G9KSAF6 or 
    http://www.taydaelectronics.com/hc-06-bluetooth-transceiver-module.html 
* Micro-USB power supply for RPi 
* Breadboard and jumper wires
* PC or Mac with Arduino IDE installed
* Monitor, HDMI cable, Keyboard and Mouse (for RPi)
* Internet connection on RPi 
* 45 min - 1 hr spare time
* This guide

## Purpose and Goal

The purpose of this project is to stand as a base for other DIY Bluetooth projects and NOT to 'WOW' with spectacular intricacy or complex circuits. This is designed to be the most basic, modern guide for a Bluetooth connection between an Arduino and a Raspberry Pi. In my digging around the internet, I found one simalar project [1] circa 2012 with outdated software that has been phased out by Raspbian updates and changes to their Git file trees. I solved these problems by finding newer software to relace it and learning how to use it. What I have learned and accomplished in this project will be used in my final project and group project, creating a Python based webserver on the RPi to accompany and control its Arduino companion. 

## Getting Started

