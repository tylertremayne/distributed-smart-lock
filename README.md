# Distributed Smart Lock

**Author:** Tyler Tremayne  
**Discipline:** Electrical Engineering  
**Project Status:** In Development

## Overview

An embedded electromechanical door locking system designed
to enable remote operation and position monitoring through
a smartphone-accessible web interface.

## Project Objectives

- Enable remote locking and unlocking.
- Monitor mechanical lock and door position.
- Support authenticated access for multiple users.
- Maintain a timestamped history of locking events.
- Provide battery-powered operation.

## Hardware Architecture

| Component | Responsibility |
|-----------|----------------|
| STM32 Nucleo-F401RE | Electromechanical control |
| Arduino UNO R4 WiFi | Network communication and web interface |

## Design Specifications

| Parameter | Target |
|-----------|--------|
| Response Time | < 7 seconds |
| Battery Endurance | >= 24 hours |
| Maximum Dimensions | 6 x 6 x 3 inches |
| Mechanical Endurance Test | 35 consecutive cycles |
| Installation | Non-invasive |

## Development Tools

- C / C++
- PowerShell
- Visual Studio Code
- Git
- CMake
- Arduino CLI

## Documentation

Detailed engineering documentation will be added
throughout the development process.
