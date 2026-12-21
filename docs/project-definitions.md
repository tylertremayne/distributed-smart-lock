# Project Definitions

## 1. Problem Statement
The existing mechanical locking system requires physical inspection to verify its state and manual operation to engage or disengage the locking mechanism. Consequently, users must bee physically present at the door to verify or modify its state. This limitation prevents users from confirming that the door is locked after leaving the premises without returning to the door or relying on another individual.
## 2. Motivation 
The motivation for this project is to improve the convenience and accessibility of residential access control. Enabling users to remotely verify and modify a lock's state could reduce unnecessary travel and alleviate uncertainty regarding whether a door has been secured. Additionally, reducing dependence on physical keys could minimize inconveniences associated with lost or misplaced keys. 

## 3. Project Objectives
The objective of this project is to design and implement an electronic door locking system that enables authorized users to remotely engage and disengage a locking mechanism through a web-based application. The system will provide real-time feedback regarding the position of the locking mechanism and whether the door is open or closed.

## 4. Learning Objectives
- Implement bidirectional serial communication between two microcontrollers using the UART protocol.
- Develop a web-based application that enables users to issue commands and monitor system status through a interactive interface.
- Establish bidirectional wireless communication between a web-based application and a microcontroller using WIFI and HTTP.
- Develop modular embedded firmware in C and C++ utilizing GPIO, timers, interrupts, and finite state machines. 
- Configure and utilize command-line development tools to compile, build, and flash embedded firmware.
- Integrate electronic control circuitry, mechanical actuators, and position sensors to implement a feedback-based locking mechanism.

## 5. Project Scope
The scope of this project encompasses the design, development,
integration, and testing of a battery-powered electronic door
locking system accessible through a web-based application.

### 5.1 In Scope
- Remote engagement and disengagement of a mechanical locking mechanism.
- Web-based monitoring of the physical lock state and door position.
- Wireless communication between a smartphone and the embedded system.
- Bidirectional communication between two microcontrollers.
- Password-based user authentication.
- Battery-powered operation.
- Functional testing, performance evaluation, and technical documentation.

### 5.2 Out of Scope
- Native mobile application development for iOS or Android.
- Biometric authentication, including fingerprint and
  facial recognition.
- Commercial manufacturing and mass production.
- Integration with third-party home automation platforms.
- Custom printed circuit board fabrication.
- Permanent structural modifications to the existing door.
- Commercial security certification.

## 6. Engineering Constraints
The development of the initial prototype is subject to the following physical, electrical, financial, and scheduling constraints.

| ID | Category| Constraint |
|----|---------|------------|
| EC-001 | Physical | Maximum enclosure dimensions of 6 x 6 x 3 inches. |
| EC-002 | Electrical | Battery powered |
| EC-003 | installation | No permanent modifications to the surrounding area. |
| EC-004 | Financial | No expendtiure specified. |
| EC-005 | Schedule | Functional prototype within 14 days. |
| EC-006 | Hardware | Must utilize the STM32 and Arduino R4 WIFI development boards. |
