# Overview
This project aims to develop and test communication between two Raspberry Pi 4 devices by using Buildroot to create a socket server on one and a socket client on the other. The motivation behind this project stems from the desire to explore low-level network programming and embedded system communication in a controlled environment. A key component of the project is the adaptation and extension of the "Assignment 5 Part 2: Buildroot Embedded Socket Server" from the course "Linux System Programming and Introduction to Buildroot." This assignment originally focused on creating a socket server for QEMU, which will be modified for compatibility with the Raspberry Pi 4 hardware. The project will include the development of a second Buildroot configuration for the socket client, ensuring both can communicate over a network once loaded onto their respective Raspberry Pi 4 units. The diagram below illustrates the intended hardware setup and communication flow between the server and client devices.

+----------------+     Network     +----------------+                                                                                                     
|                |---------------->|                |                                                                                                     
|  Raspberry Pi  |                 |  Raspberry Pi  |                                                                                                     
|    (Socket     |<----------------|    (Socket     |                                                                                                     
|     Server)    |                 |     Client)    |                                                                                                     
|                |                 |                |                                                                                                     
+----------------+                 +----------------+                                                                                                     


# Target Build System
The plan is to use Buildroot for both the socket server and client due to its simplicity and flexibility in building custom Linux systems for embedded devices.

# Hardware Platform
2 Raspberry Pi 4 Model B.

# Open Source Projects Used
Buildroot. 

# Previously Discussed Content
This project will build upon content covered in previous assignments, lectures, or book sections, particularly focusing on network programming, embedded Linux system configuration with Buildroot, and low-level device communication. Specifically, the adaptation of the "Assignment 5 Part 2: Buildroot Embedded Socket Server" for the Raspberry Pi 4 will serve as a foundational component.

# New Content
The project will explore new content areas including, but not limited to, cross-compilation for Raspberry Pi 4, advanced network programming techniques in an embedded context, and the integration of custom applications within the Buildroot framework.

# Shared Material
Portions of the project may leverage shared material or components from previous coursework, adhering to open-source guidelines and proper attribution. Specific details will be documented in the project repository.

# Source Code Organization

Buildroot Server Repository will be hosted at [TBD]
Buildroot Client Repository will be hosted at [TBD]


## Team project members:

Iván Hernánde Muñoz (IvanHdezMu)

# Schedule Page
TBD: Include link to shared schedule wiki page below.