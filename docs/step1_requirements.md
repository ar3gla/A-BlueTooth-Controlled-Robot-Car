# Step 1 – Requirements & System Design

## 1. Functional Requirements

- **RQ-01:** The system uses UART1 to communicate with the HC-05 Bluetooth module in both AT command mode and data communication mode.
- **RQ-02:** The setup program configures the HC-05 module with a custom name, baud rate of 57600/8/1/odd parity, a non-default passcode, and slave mode via AT commands.
- **RQ-03:** The setup program provides a user interface through a serial terminal (Tera Term) that displays prompts and echoes AT command responses from the HC-05 module.
- **RQ-04:** The robot car supports two operating modes, Mode 1 (Demo) and Mode 2 (Free Driving), and we use the onboard switch 1 to switch the modes.
- **RQ-05:** In Mode 1, the car executes defined movement patterns ('8', 'C', 'S', 'Z') based on single characters received over Bluetooth, then stops after completing each pattern.
- **RQ-06:** In Mode 2, the car responds to  directional and speed commands ('F', 'B', 'L', 'R', 'S', 'U', 'D') received over Bluetooth.
- **RQ-07:** The onboard green LED turns on when in Mode 1 and the blue LED turns on when in Mode 2.
- **RQ-08:** Both DC motors are controlled using hardware PWM signals for speed.
- **RQ-09:** The system pairs and communicates wirelessly with a smartphone or PC Bluetooth terminal application.

## 2. Constraints

- **CN-01:** We must use the TM4C123.
- **CN-02:** Bluetooth communication runs through UART1 on the TM4C123.
- **CN-03:** The HC-05 is the only Bluetooth module used and only supports one connection at a time.
- **CN-04:** The L298N motor driver is to interface the MCU and motors.
- **CN-05:** Motors are controlled using hardware PWM 
- **CN-06:** The HC-05 enters command mode only if EN/KEY is connected to 3.3V–5V before the board powers up
- **CN-07:** The HC-05 must be configured with a custom name, 57600 baud rate, 8 data bits, 1 stop bit, odd parity, a non-default passcode, and set to slave mode.
- **CN-08:** Mode indication and user input use only the onboard LEDs and switches
- **CN-09:** The system is powered by a battery pack of at least 6 AA batteries 

## 3. System Design

### 3.1 Hardware Plan

**GPIO Assignments:**
- UART1 TX → HC-05 RX
- UART1 RX → HC-05 TX
- EN/KEY pin → 3.3V or 5V
- HC-05 VCC → VBUS (5V), GND → GND
- PWM outputs → L298N IN1, IN2, IN3, IN4 
- Onboard Switch 1 → mode toggle input
- Green LED → Mode 1 indicator
- Blue LED → Mode 2 indicator

**Peripherals Used:**
- UART1 — Bluetooth communication with HC-05
- UART0 — PC serial terminal communication (setup program only)
- PWM module — motor speed control
- GPIO — LED outputs, switch input, motor direction signals

**External Components:**
- HC-05 Bluetooth module
- L298N Motor Driver Controller
- 2x DC motors
- Robot car chassis
- 6+ AA battery pack

### 3.2 Software Architecture

**Module 1 – HC-05 Setup Program**
- Initializes UART0 (PC terminal) and UART1 (Bluetooth module) at 38400 baud
- Prints a welcome and instruction prompt to the serial terminal on startup
- Enters a superloop that reads AT commands typed by the user in Tera Term, forwards them to the HC-05 over UART1, and prints the response back to the terminal
- Handles basic string I/O using newline-terminated input

**Module 2 – Bluetooth Robot Car Program**
- Initializes UART1 at 57600 baud to match the new HC-05 config, along with PWM and GPIO for LEDs and the mode switch
- Starts in Mode 1 (Demo) with the green LED on by default
- Switch 1 polling or ISR toggles between Mode 1 and Mode 2 and updates the LED state accordingly
- Bluetooth receive handler reads incoming characters and routes them to either the demo handler or free-drive handler
- Demo module contains timed movement sequences for figure-8, circle, square, and zigzag patterns
- Drive module directly maps received characters to motor direction and speed commands
- Motor driver module abstracts L298N control by setting PWM duty cycle and direction pins for each motor

## 4. Design Justification
UART1 was chosen for Bluetooth communication, using hardware PWM for motor control instead of software delays keeps timing to the hardware separate and keeps motor speed consistent, and doesn't block the CPU from handling incoming Bluetooth commands at the same time. Software PWM would probably cause the car to stutter or miss commands mid-pattern. The project is split into two separate programs because the HC-05 requires EN/KEY pulled high to enter command mode, so keeping it separate avoids accidentally running setup commands during normal car operation. The two-mode design uses a physical switch so the car always starts in a known state regardless of whether a phone is connected.

## 5. AI Verification Summary

**What AI was used for:**
AI was used to help draft and organize this report.

**What was verified:**
All requirements and constraints were checked against the project spec.

**What was accepted:**
The module breakdown, constraint list, and system design were accepted as correct.

