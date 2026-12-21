# System Architecture

## 1. System Block Diagram
```mermaid
flowchart TD
    A[Web Browser] <--> |wifi| B[Router]
    B <--> |wifi| C[Arduino UNO r4 wifi]
    C <--> |UART| D[STM32]
    D  --> |PWM| E[Servo Motor]
    E  --> F[Locking Mechanism]
    G[Lock Position Sensor] --> |GPIO| D
    H[Door Position Sensor] --> |GPIO| D
    I[Battery and Power Regulation] --> C
    I --> D
    I --> E
```

## 2. Subsystem Responsibilities

### Arduino UNO R4 WiFi
- Host the web-based user interface.
- Manage wireless network communication.
- Authenticate users.
- Transmit commands to the STM32 through UART.
- Receive and display system status.

### STM32 Nucleo-F4 model
- Generate PWM signals for servo motor control.
- Monitor lock and door position sensors.
- Execute received commands.
- Report measured system status through UART.

# Early Development

## Hardware and Firmware Development

```mermaid
flowchart TD
    A[STM32] <--> |Return LOCKED| B[Arduino]
    B <--> |Send LOCK| A
```