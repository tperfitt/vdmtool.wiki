# PD Micro Investigations

## Overview

In order to put an Apple Silicon Mac into DFU mode, a specific timing and key combo must be pressed. This is unreliable and can slow down deployment. It is also frustrating. It was discovered by [marcon](https://github.com/marcan) that an Apple Silicon Mac can be put into DFU mode using [USB-PD](https://www.usb.org/usb-charger-pd) commands. This page outlines how to get a Arduino based PD Micro to send the DFU command to an Apple Silicon Mac and send debug output to a Raspberry Pi 4.

## Parts Need

1. [PD Micro](https://www.crowdsupply.com/ryan-ma/pd-micro): This is a Ardunio Leonardo compatible device with a 32U4 processor and a [FUSB302](https://www.mouser.com/datasheet/2/149/FUSB302-769336.pdf) Controller.
	2. 5V Power Supply. You can use a 5V pin from the Raspberry PI or a 5V power supply.
2. (Optional) [Raspberry PI 4](https://www.raspberrypi.com/products/raspberry-pi-4-model-b/): This is used to connect to the serial pins on the PD Micro and to provide power the Ardunio. 
3. (Optional. Only need if connecting Raspberry PI for debug) Resistors. 3.3k and 1.6k. These resistors are used to drop the voltage from 5V to 3.3V to protect the PI in case the Arduino pulls the pin to 5V. See this [forum post](https://forums.raspberrypi.com/viewtopic.php?t=83858) for more information. 

## Flashing Firmware

1. Clone the repository at [https://github.com/tperfitt/vdmtool](https://github.com/tperfitt/vdmtool) and open the pdmicro.ino in the pdmicro folder in the Arduino IDE.
2. Plug in the PD Micro to the computer running the Arduino IDE and select the Arduino Leonardo board and the correct serial device (usually something like /dev/cu.XXXX).
3. Flash the firmwware by pressing command-U to upload the firmware to the PD-Micro.

## Connect Power
1. From a 5V power supply, connect 5V to VBUS and ground to GND as shown below:
![PIN out of PD Micro](https://www.crowdsupply.com/img/c951/pd-micro-pinout-small_png_project-body.jpg)

## Put into DFU mode
2. Connect a USB-C to USB-C cable between the target Apple Silicon Mac [DFU port](https://support.apple.com/guide/apple-configurator-2/revive-or-restore-an-intel-based-mac-apdebea5be51/mac) and the USB port on the PD Micro. It will go into DFU mode within a few seconds. If it is booted up, it will immediately go into DFU mode. If not, you may have to power it on (if is a mac mini).

3. Disconnect the Arduino and connect to the Mac that is running Apple Configurator 2. Open Apple Configurator 2 and the Mac in DFU mode should show up.

## How this works

USB-C has the ability to manage power direction (if a device requires power or provides power and at what voltage. To do this, it uses a protocol called USB-PD. To use USB-PD, USB-C has two lines (CC1 and CC2) that determine cable orientation, initial setup for host or device, and communications for increase voltage requests. USB-PD also provides for custom messages called Vendor Defined Messages, or VDM for short. Apple has defined messages for controlling Apple devices over USB-PD and this protocol is called ACE. There is some indepth writeups [here](https://blog.t8012.dev/ace-part-1/) and [here](https://github.com/AsahiLinux/docs/wiki/HW:USB-PD). 

The ardunio sketch and associated library is able to communicate the ACE messages. There are 2 very interesting messages:

1. Reboot: 5AC8012,0105,80000000
2. DFU: 5AC8012,0106,80010000

The pdmicro sketch sends the DFU command when the port goes into ready state:


	case STATE_READY: {
		enter_dfu();
		delay(5000);
		STATE(IDLE);
		break;
	}
	
The enter DFU sends the hex code:

	uint32_t vdm[] = { 0x5AC8012, 0x0106, 0x80010000 };
	int hdr = PD_HEADER(PD_DATA_VENDOR_DEF, 1, 1, 0, sizeof(vdm) / 4, PD_REV20, 0);
	fusb302_tcpm_transmit(0, TCPC_TX_SOP_DEBUG_PRIME_PRIME, hdr, vdm);
