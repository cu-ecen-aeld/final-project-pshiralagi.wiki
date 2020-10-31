## Overview
This course has presented ideas in Embedded Linux which have been reinforced by the assignments we have covered through the semester, giving us a thorough understanding of these topics. In this project my goal is to get some practical experience with some of the ideas presented in the lectures but not covered by our assignments.
The system represented in the figure below consists of two subsystems. Subsystem 1 acts as the data producer, it runs two separate processes, one to read data from the accelerometer (producer process) and the other to implement socket programming (consumer process). Data read from the accelerometer is passed to the socket process through a form of inter-process communication (IPC). This data is then passed to the second subsystem (consumer subsystem) which displays the data through UART on the terminal of a computer.

![System Block Diagram](https://drive.google.com/uc?export=view&id=<1BCDpbLHlkt1XPTrQYFI3Bs8rWlC0_iQ0>)

Target Build System
TBD: Mention whether you plan to use buildroot or Yocto.

Hardware Platform
TBD: Mention hardware platform you plan to use. Include additional detail about how you plan to support with your build platform, including links to relevant documentation, if not in the list of currently Supported Hardware.

TBD: Mention the number and type of boards you would like to borrow from the department for your project or if you plan to source the hardware yourself.

Open Source Projects Used
TBD: Mention any open source project content you intend to use with the project, beyond the base platform buildroot/yocto packages already used in assignments.

Previously Discussed Content
TBD: Mention any content covered in previous assignments, lectures, or book sections you plan to use with the project as a basis. For instance, if you plan to use the aesdsocket or aesdchar componets either partially or completely.

New Content
TBD: Mention the new content you plan to cover with your assignment, separating between items we've discussed in class already but not included in previous assignments and items we have not yet discussed in class.

Shared Material
TBD: Detail any portion of the project leveraged from other coursework or using components from previous semesters by yourself or others.

Source Code Organization
TBD: Modify the content below:

Buildroot or Yocto Repository will be hosted at [TBD]

ApplicationX code will be hosted in in a repository at [TBD]

We request X additional repositories for application Y and Z.

Group Overview
TBD: Fill in this section for group projects, delete it for individual projects

Team project members:
TBD: list members. List high level role in the project for each member

Schedule Page
TBD: Include link to shared schedule wiki page below.