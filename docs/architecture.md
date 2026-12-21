# System Architecture

## 1. System Block Diagram

```mermaid
flowchart TD
    A[Web Browser] <--> [wifi] B[Router]
    B <--> [wifi] C[Arduino UNO r4 wifi]
    C <--> [UART] D[STM32]
    D  --> [PWM] E[Servo Motor]
    E  --> F[Locking Mechanism]
    G[Lock Position Sensor] --> |GPIO| D
    H[Door Position Sensor] --> |GPIO| D
    I[Battery and Power Regulation] --> C
    I --> D
    I --> E
```