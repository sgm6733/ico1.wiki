# Introduction
The iCOMOX DA (Data Acquisition) Eval Kit (part number SRT-COMOX-SM-EVK) demonstrates data acquisition from the sensors and a basic signal processing analysis (in the time and frequency domains). The kit is composed of four elements:
* One iCOMOX
* One iCOMOX Wireless USB Dongle
* One USB cable
* PC Software: iCOMOX Monitor

# Prerequisites
* PC with at least two available USB ports, running Windows

# Architecture
* The iCOMOX Product contains the sensors and is mounted on the monitored equipment
* There are two ways to connect the iCOMOX Product to a PC:
  * The iCOMOX Product may be wireless connected to the PC by connecting the wireless USB dongle to the PC. The iCOMOX Product must be battery powered in this configuration
  * The iCOMOX Product may connected to the PC by a USB cable which provides both the communications and the power for the iCOMOX Product.
* The iCOMOX Monitor PC SW provides a Graphical User Interface (GUI) to communicate with the sensors pack. 

## Block Diagram
![](https://github.com/sgm6733/ico1/blob/master/images/iCOMOX_DA_eval_kit_block_diagram.jpg)

# Quick Start Setup
The following general steps explain setup for the kit but you should refer to the user guide (LINK COMING SOON) for further detail.
## Hardware Setup
* Review Mounting Kit
* Insure Battery is installed
* Connect the iCOMOX to computer via USB

## Software Setup
* Install the environment: Download and install FTDI driver, Serial Mux, and iCOMOX Monicor software (first time only)
* Launch iCOMOX Monitor
* Check for firmware updates and install as needed
* (Description of working demo COMING SOON)
* Modify source code, recompile, load, and test.

# Reference documentation
* [BOM](https://github.com/sgm6733/ico1/blob/master/board_design/COMOX-VER1-17-12-2018.xlsx)
* [Schematics](https://github.com/sgm6733/ico1/blob/master/board_design/Schematics-iCOMOX-Smart-Mash-REV2-13-05-2019-02.pdf)
* [iCOMOX Product Brief](http://static6.arrow.com/aropdfconversion/62464b95c1d4716aff98912ee0d064181abe7842/iCOMOX_Product%20Brochure_May1-original.pdf)