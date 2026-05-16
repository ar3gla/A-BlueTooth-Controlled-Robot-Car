# CECS 447 – Project 3: Bluetooth Controlled Robot Car

**Course:** CECS 447 - Embedded Systems  
**Project:** Project 3 – A Bluetooth Controlled Robot Car  
**Instructor:** Min He  
**Author:** Alfredo Regla  
**Institution:** California State University, Long Beach

---

## Overview

A Bluetooth-controlled robot car built on the TM4C123 microcontroller. The system uses an HC-05 Bluetooth module over UART1 to receive wireless commands from a smartphone or PC terminal and control two DC motors via the L298N motor driver using hardware PWM.

### Operating Modes

| Mode | Trigger | Description |
|------|---------|-------------|
| Mode 1 (Demo) | SW1 | Executes predefined movement patterns (`8`, `C`, `S`, `Z`) per received character |
| Mode 2 (Free Drive) | SW1 | Responds to live directional commands (`F`, `B`, `L`, `R`, `S`, `U`, `D`) |

- Green LED on in Mode 1, Blue LED on in Mode 2

---

## Repository Structure

```
├── src/
│   ├── main.c                  # Application entry point
│   ├── module_test.c           # Module-level test harness
│   ├── startup.s               # TM4C123 startup assembly
│   ├── tm4c123gh6pm.h          # TM4C123 register definitions
│   ├── drivers/
│   │   ├── module1_driver.c
│   │   └── module1_driver.h
│   └── modules/
│       ├── module1_features.c
│       └── module1_features.h
├── keil/
│   └── Project.uvprojx         # Keil MDK project file
├── docs/
│   ├── step1_requirements.md
│   ├── step2_module_design.md
│   ├── step3_integration_report.md
│   ├── ai_log.md
│   └── traceability.csv
├── evidence/
│   ├── Step2_ModuleTests/
│   └── Step3_SystemTests/
└── report/
    └── project_report.md
```

---

## Hardware

- TM4C123GH6PM LaunchPad
- HC-05 Bluetooth module (UART1, 57600 baud, 8/1/odd parity)
- L298N dual H-bridge motor driver
- 2× DC motors
- Smartphone or PC Bluetooth terminal
