# Overview
![image](https://github.com/user-attachments/assets/72674fc2-aa12-44e3-a06f-dc44ad700c4a)

This project will develop a wildlife monitoring application for the STM32MP1 platform. The application will be triggered by a motion sensor, capturing a photo when motion is detected.  An AI model will then analyze the image to identify the presence of wildlife animals. The results of the analysis will be made accessible to users through a web application interface. This system provides a low-power, automated solution for remote wildlife monitoring.

# Target Build System
The target build system is yocto

# Hardware Platform
The target platform is the stm32mp1-platform. It comes with the required yocto layers provided by st:
- https://github.com/STMicroelectronics/meta-st-stm32mp.git
- https://github.com/STMicroelectronics/meta-st-openstlinux.git

# Open Source Projects Used
TBD, unclear yet

# Previously Discussed Content
Within this project, the following previously discussed topics will be covered:
- Linux device drivers
- Sockets and information exchanges, with servers and/or (mobile) devices
- automated build systems (yocto)
- automated testing

# New Content
- Data exchange between SoC <-> peripherals via I2C, SPI, AXI or similar
- Powermanagement of embedded devices
- Image processing and classification on embedded devices
- Bootloaders of embedded uCs on the SoC

# Shared Material
TBD

# Source Code Organization
Buildroot or Yocto Repository will be hosted at https://github.com/kjkuhn/aesd-final-project-assignment-kjkuhn

Right now only one single repo is planned

# Group Overview
@kjkuhn

# Schedule Page
[Final Project Schedule Page](https://github.com/users/kjkuhn/projects/2/views/3)
