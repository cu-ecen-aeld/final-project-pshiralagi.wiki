## Overview
This course has presented ideas in Embedded Linux which have been reinforced by the assignments we have covered through the semester, giving us a thorough understanding of these topics. In this project my goal is to get some practical experience with some of the ideas presented in the lectures but not covered by our assignments.
The system represented in the figure below consists of two subsystems which act as motion detection and temperature monitoring systems. Subsystem 1 acts as the data producer, it runs three separate processes, one to detect motion and activate an LED, one to read data from the temperature sensor (producer process), and the other to implement socket programming (consumer process). Data read from the temperature sensor is passed to the socket process through shared memory, a form of inter-process communication (IPC). This data is then passed to the second subsystem (consumer subsystem) via a socket which displays temperature on a monitor.

![System Block Diagram](https://drive.google.com/uc?export=view&id=1cubJlsXQ7H2WAN4afstS3csQOkdAuBtr)

### Target Build System
Buildroot will be the target build system on both subsystems.

### Hardware Platform
Raspberry Pi's will be used as hardware platforms to run Linux.

I have requested two Raspberry Pi's along with a USB cable and SD card for each from the department.

### Open Source Projects Used
At this time I do not intend on using any open source content.

### Previously Discussed Content
I plan to use the aesdsocket content partially, making necessary modifications to send accelerometer data received over IPC between the two Raspberry Pi's.

### New Content
I will modify buildroot to run Linux on the Raspberry Pi. Additionally, I will implement a form of IPC to send data between the process implementing driver reads and the process running the socket on subsystem 1 and I2C communication between the Raspberry Pi and temperature sensor.

### Shared Material
There is no shared material present in this project.

### Source Code Organization

Buildroot Repository will be hosted at (https://github.com/cu-ecen-5013/final-project-pshiralagi)

Application code will be hosted in in a repository at (https://github.com/cu-ecen-5013/final-project-pshiralagi-1)

I acquired 1 additional repository for application code.

### Schedule Page
[Link to schedule page](https://github.com/cu-ecen-5013/final-project-pshiralagi/wiki/Final-Project-Assignment-Schedule-Page)

### Student Video Demo
[Link to video demo wiki page](https://github.com/cu-ecen-5013/final-project-pshiralagi/wiki/Pavan's-Final-Project-Video)