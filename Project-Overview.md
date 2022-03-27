# Overview

## Project Goals
We aim to understand and employ the minimal firmware requirements for developing a fully functional UART driver for the Beaglebone black. The process involves end-to-end development from hardware interfacing to registering devices and testing the same over an echo application. The goal is to ensure that seamless communication is established over the custom driver which is equipped with interrupt handling to increase responsiveness and function at industry standards

## Stretched Goals
1. Ioctl to modify UART driver configuration
1. Multiple Device Access

## Project Motivation
1. To understand the development of platform drivers 
1. To employ end-to-end hardware to software layer communication 


## Block Diagram


# Target Build System
We are using Buildroot in our project

# Hardware Platform
We are using Beaglebone Black for our project

# Open Source Projects Used
[Buildroot](https://buildroot.org/)

# Previously Discussed Content
1. Device Driver concepts
1. Buffer Handling

# New Content
1. Hardware-level configuration of UART driver
1. Device Tree Source Files 
1. Interrupt Handling for Device Drivers

# Shared Material
The wiki page for basic Buildroot build

# Source Code Organization
* Buildroot Repository will be hosted at https://github.com/cu-ecen-aeld/final-project-kamini2801
* Application/Driver Code will be hosted at https://github.com/cu-ecen-aeld/final-project-sanishkharade

# Group Overview
* Sanish Kharade 
  * Role:  Embedded Firmware Engineer
  * Email: sanish.kharade@colorado.edu
* Kamini Budke
  * Role:  Embedded Firmware Engineer
  * Email: kamini.budke@colorado.edu

# Project Schedule
You can view the project schedule [Project Schedule](https://github.com/cu-ecen-aeld/final-project-kamini2801/wiki/Project-Schedule)
