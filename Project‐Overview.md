# Overview
This project aims to develop and test communication between two Raspberry Pi 4 devices by using Buildroot to create a socket server on one and a socket client on the other. The motivation behind this project stems from the desire to explore low-level network programming and embedded system communication in a controlled environment. A key component of the project is the adaptation and extension of the "Assignment 5 Part 2: Buildroot Embedded Socket Server" from the course "Linux System Programming and Introduction to Buildroot." This assignment originally focused on creating a socket server for QEMU, which will be modified for compatibility with the Raspberry Pi 4 hardware. The project will include the development of a second Buildroot configuration for the socket client, ensuring both can communicate over a network once loaded onto their respective Raspberry Pi 4 units. The diagram below illustrates the intended hardware setup and communication flow between the server and client devices.

(Block diagram to be included here, showing two Raspberry Pi 4 devices connected via a network, with one acting as a socket server and the other as a socket client.)


# Target Build System
I plan to use Buildroot for both the socket server and client due to its simplicity and flexibility in building custom Linux systems for embedded devices.

# Hardware Platform
The hardware platform for this project will be the Raspberry Pi 4 Model B. We will modify the existing Buildroot configuration to support this platform, taking into account the specific requirements for running a socket server and client. Documentation and resources from the Raspberry Pi Foundation and the Buildroot community will be utilized to ensure compatibility.

Hardware sourcing: The project will use two Raspberry Pi 4 Model B units. These will be sourced personally by the project members.

# Open Source Projects Used
Beyond the base platform buildroot packages used in assignments, this project may incorporate additional open-source software for network communication and testing purposes, details of which will be finalized as the project progresses.

# Previously Discussed Content
This project will build upon content covered in previous assignments, lectures, or book sections, particularly focusing on network programming, embedded Linux system configuration with Buildroot, and low-level device communication. Specifically, the adaptation of the "Assignment 5 Part 2: Buildroot Embedded Socket Server" for the Raspberry Pi 4 will serve as a foundational component.

# New Content
The project will explore new content areas including, but not limited to, cross-compilation for Raspberry Pi 4, advanced network programming techniques in an embedded context, and the integration of custom applications within the Buildroot framework.

# Shared Material
Portions of the project may leverage shared material or components from previous coursework, adhering to open-source guidelines and proper attribution. Specific details will be documented in the project repository.

# Source Code Organization
TBD: Modify the content below:

Buildroot Server Repository will be hosted at [TBD]
Buildroot Client Repository will be hosted at [TBD]

# Group Overview
TBD: Fill in this section for group projects, delete it for individual projects

## Team project members:

TBD: list members.  List high level role in the project for each member

# Schedule Page
TBD: Include link to shared schedule wiki page below.