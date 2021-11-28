# PD Micro Investigations

## Overview

In order to put an Apple Silicon Mac into DFU mode, a specific timing and key combo must be pressed. This is unreliable and can slow down deployment. It is also frustrating. It was discovered by [marcon](https://github.com/marcan) that an Apple Silicon Mac can be put into DFU mode using [USB-PD](https://www.usb.org/usb-charger-pd) commands. This page outlines how to get a Arduino based PD Micro to send the DFU command to an Apple Silicon Mac and send debug output to a Raspberry Pi 4.

## Parts Need

1. [PD Micro](https://www.crowdsupply.com/ryan-ma/pd-micro): This is a Ardunio Leonardo compatible device with a 32U4 processor and a [FUSB302](https://www.mouser.com/datasheet/2/149/FUSB302-769336.pdf) Controller.
2. [Raspberry PI 4](https://www.raspberrypi.com/products/raspberry-pi-4-model-b/): This is used to connect to the serial pins on the PD Micro and to provide power the Ardunio. 


