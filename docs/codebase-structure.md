# ZMK Keyboard Firmware Codebase Structure (Revised)

```mermaid
graph TD
    Z[Zephyr RTOS] -->|build system| A[zmk-for-keyboards]
    A --> B[config/]
    A --> C[modules/]
    A --> D[zephyr/]
    A --> E[zmk/]
    A --> F[zmk-nice-oled/]
    A --> G[build/]
    
    Z --> Z1[Architecture Support]
    Z --> Z2[Kernel Services]
    Z --> Z3[Driver Model]
    
    E --> E1[app/]
    E1 --> E11[src/]
    E11 --> E111[backlight.c]
    E11 --> E112[behavior.c]
    E11 --> E113[keymap.c]
    E11 --> E114[main.c]
    E11 --> E115[events/]
    E11 --> E116[settings/]
    E11 --> E117[studio/]
    
    style Z fill:#9f9,stroke:#333
    style E fill:#bbf,stroke:#333
```

## Table of Contents
- [Project Structure Overview](#project-structure-overview)
- [Zephyr RTOS](#zephyr-rtos)
- [ZMK Application Module](#zmk-application-module)

## Project Structure Overview
The project is built on top of the Zephyr Real-Time Operating System (RTOS). The Zephyr build system compiles the core OS along with application modules to create the final firmware.

## Zephyr RTOS
- Provides core operating system services
- Architecture support for multiple processor families
- Hardware abstraction layer (HAL) and driver model
- Power management and real-time scheduling

## ZMK Application Module
Located at `zmk/`, this module contains the keyboard-specific firmware:
- `app/src/`: Core application logic
  - `backlight.c`: Keyboard backlight control
  - `behavior.c`: Key behavior implementations
  - `keymap.c`: Key mapping configuration
  - `main.c`: Application initialization (note: system entry point is in Zephyr)
  - `events/`: Keyboard event handling
  - `settings/`: Persistent configuration management
  - `studio/`: Zephyr Studio integration

## Other Modules
- `zmk-nice-oled/`: Provides OLED display support through a Zephyr module definition (`module.yml`)