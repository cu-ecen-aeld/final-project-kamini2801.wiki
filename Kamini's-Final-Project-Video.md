# Overview
This page provide's an overview of Sanish Kharade's contribution to the AESD Final Project - Password Authetication using Custom UART Driver

# Video Outline
Video link: https://youtu.be/i9LoI8wCCa8

The video demonstrates:
1. Project Overview
2. Building kernel images and modules for Beaglebone Black
3. Custom UART Driver Development
4. Application for testing custom driver
5. Socket Client Communication
6. Hardware demo

# Challenges
1. Loading platform device driver module (UART driver): The BBB was able to the kernel object but we could not see it registered as a device driver. We had to use a compatible string in our source code and add that to our patch file for the BBB to register the driver as a device.
2. Establishing socket communication: I faced issues getting the client host to connect with the server BBB since the BBB wasn't initially giving an IP. That issue was resolved by keeping just the drop bear package and omitting the ssh package in BUildroot

# Lessons Learned
1. Delving into platform device drivers helped me understand how the physical layer is interfaced with the application layer
2. Writing the tests for the driver helped me understand the flow of data in a driver even better
2. Socket Communication helped me understand networking crossing hardware platforms 
