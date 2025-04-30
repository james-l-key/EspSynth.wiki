# System Architecture

This document details the hardware and software architecture of the ESP32-S3 Modular Synthesizer. The core concept is a distributed system where multiple ESP32-S3 microcontrollers collaborate to perform synthesis tasks.

## Core Components

1.  **Central Controller Module:**
    * **MCU:** ESP32-S3 (N32R8V recommended: 32MB Flash, 8MB PSRAM)
    * **Role:** The system's brain. Manages the main user interface (SSD1336 Color Display, Pots, Buttons), handles the virtual patch matrix, acts as the I2C Master for the main control bus (using TCA9548A multiplexers), manages module discovery/mapping, and serves as the gateway for external control (OSC/MIDI via USB/Wi-Fi).

2.  **Processing Modules (Osc, Filter, FX, LFO, Mixer, etc.):**
    * **MCU:** ESP32-S3 (N8R2 or N32R8V, depending on complexity)
    * **Role:** Performs specific DSP functions.
    * **Audio:** Connects to the I2S TDM bus as a **slave**, receiving/transmitting audio data in assigned time slots.
    * **Control:** Connects to the main I2C bus as a **slave** with a unique, configurable address (stored in NVS, default via sdkconfig).
    * **Local UI:** Features a local SSD1306 OLED display and rotary encoder(s) connected to the module's ESP32-S3 via a **secondary, independent I2C bus** (ESP32 acts as master). Used for configuration (e.g., setting I2C address) and status display.

3.  **I/O Modules:**
    * **ADC Input Module:** Interfaces external hardware ADC (e.g., PCM1808), digitizes audio, and transmits it onto the I2S TDM bus (as a slave). Configured via the main I2C bus.
    * **Audio Line Output Module:** Interfaces hardware DAC (UDA1334A). Receives the final audio mix via I2S TDM (as a slave). **Crucially, the ESP32-S3 on this module generates the master MCLK, BCLK, and WS signals** for the entire I2S TDM bus.

## Communication Protocols

### I2S TDM (Audio Bus)

* **Purpose:** Transports multiple channels of digital audio between modules efficiently.
* **Topology:** A shared bus on the backplane.
* **Clocking:** The `Audio Line Output Module`'s ESP32-S3 acts as the **I2S Master**, generating MCLK, BCLK, and WS signals distributed to all other modules. All other modules operate as **I2S Slaves**, synchronizing to these clocks.
* **Data:** Uses Time-Division Multiplexing. The backplane may carry one or more data lines (SD). The Central Controller assigns specific TDM "slots" (time windows) on these data lines for each module's input and output via configuration commands over I2C.

*(Diagram placeholder - A block diagram showing modules connected to I2S bus, with clocks originating from Output module would be useful here)*

### I2C (Control Buses)

1.  **Main Control Bus:**
    * **Purpose:** Configuration commands, patch routing instructions, parameter updates from Central Controller to modules.
    * **Topology:** Central Controller (Master) <-> TCA9548A Mux <-> All Modules (Slaves).
    * **Addressing:** Each module has a unique 7-bit I2C address on this bus. Addresses are configurable via the module's local UI and stored in NVS (with a default fallback set via `sdkconfig`). The Central Controller must select the correct multiplexer channel and use the correct slave address to communicate.

2.  **Local Display Bus (Per Module):**
    * **Purpose:** Communication between a processing module's ESP32-S3 and its dedicated SSD1306 display.
    * **Topology:** Module ESP32-S3 (Master) <-> Local SSD1306 (Slave).
    * **Benefit:** Isolates display traffic, preventing interference with the main control bus and simplifying addressing (display uses its standard fixed address, e.g., 0x3C).

### OSC / MIDI (External Control)

* Interfaced via the Central Controller, which translates incoming messages into internal I2C commands for the relevant modules. Supported via USB OTG (as device or host) and/or Wi-Fi (IP network).

## Patching System

* The Central Controller presents a virtual patch matrix to the user via its UI.
* When a patch is made (e.g., connecting Oscillator output to Filter input), the Central Controller determines the required I2S TDM slot assignments.
* It then sends I2C configuration commands to the involved modules (e.g., telling the Oscillator to output on TDM slot X, and the Filter to input from TDM slot X).
* This dynamically configures the audio data flow across the I2S bus.
