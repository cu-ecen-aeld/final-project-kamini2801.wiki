# Overview
Device drivers are software interfaces that provide communication between user space and the physical hardware. In Linux, device drivers are generally in the form of Loadable Kernel Modules. This project aims to understand and employ the minimal firmware requirements for developing a fully functional UART driver for the Beaglebone black. The process involves end-to-end development from hardware interfacing to registering devices and testing the same over an echo application. The goal is to ensure that seamless communication is established over the custom driver which is equipped with interrupt handling to increase responsiveness and function at industry standards.

We used this custom UART driver combined with a socket application to create an authentication system for password verification. 

## Project Goals
1. To build a custom linux image using buildroot.
1. To implement a basic custom UART driver for the Beaglebone black board.
1. To create a basic echo application for testing the custom UART driver.


## Stretch Goals
The following goals are subject to change over the course of the project -
1. Implement a server client application to transfer data received over UART (completed)
1. To interface GPIO drivers for Beaglebone Black (completed)
1. Use ioctl to modify UART driver configuration
1. Implement multiple Device Access

## Project Motivation
1. To understand the development of platform drivers 
1. To employ end-to-end hardware to software layer communication 


## Block Diagram
![](https://github.com/cu-ecen-aeld/final-project-sanishkharade/blob/master/images/AESD-Project-Block-Diagram-final.png)

# Target Build System
We are using Buildroot as the build system in our project

# Hardware Platform
We are using Beaglebone Black for our project

# Open Source Projects
* [Buildroot](https://buildroot.org/)
* Reference for UART driver can be found [here](https://alexrhodes.io/blog/post/22/)

# Previously Discussed Content
1. Device Driver concepts
1. Buffer Handling
1. Custom linux image using buildroot 
1. Socket Application

# New Content
1. Hardware-level configuration of UART driver
1. Device Tree Source Files 
1. Interrupt Handling for Device Drivers
1. GPIO driver interfacing with Beaglebone Black

# Shared Material
NA

# Source Code Organization
* Buildroot Repository will be hosted at https://github.com/cu-ecen-aeld/final-project-sanishkharade
* Application/Driver Code will be hosted at https://github.com/cu-ecen-aeld/final-project-kamini2801

# Group Overview
* Sanish Kharade (Embedded Firmware Engineer) (Email: sanish.kharade@colorado.edu)
  * BBB Hardware bringup with buildroot
  * Transmission of Characters
  * Interrupt Handling
  * GPIO driver interfacing

* Kamini Budke (Embedded Firmware Engineer) (Email: kamini.budke@colorado.edu)
  * Loading Test modules to verify bringup functionality
  * Reception of Characters
  * Circular Buffer Modification
  * Socket Application


# Project Schedule
You can view the [Project Schedule](https://github.com/cu-ecen-aeld/final-project-kamini2801/wiki/Project-Schedule)
