# Welcome to the ESP32-S3 Modular Synthesizer Project!

This project aims to create a flexible, powerful, and open-source digital modular synthesizer. Instead of a single monolithic processor, it uses a network of ESP32-S3 microcontrollers, each potentially handling a specific synthesis task, communicating via dedicated audio and control buses.

## Philosophy

* **Modularity:** True hardware and software modularity allowing for expansion and customization.
* **Flexibility:** Virtual patching controlled by a central unit, combined with per-module configuration options.
* **Open Source:** Sharing hardware designs (KiCad planned) and software (ESP-IDF based) under permissive licenses.
* **Performance:** Leveraging the dual-core processing power, FPU, and peripheral capabilities of the ESP32-S3 for real-time audio.

## Key Features

* Distributed architecture using multiple ESP32-S3 MCUs.
* High-quality digital audio routing via I2S TDM.
* Per-module OLED display and encoder for local configuration (e.g., I2C address) and feedback.
* Central controller with color display for virtual patching and global control.
* OSC and MIDI support planned via USB and/or Wi-Fi.

For a deeper dive into how these pieces fit together, please see the [[Architecture Overview]] page.

## Current Status

*(As of April 30, 2025)*

The project is currently in the **detailed design and early prototyping phase**. Key focus areas include:

* Establishing robust I2S TDM clock synchronization and multi-channel data transfer between ESP32-S3 modules.
* Developing the core firmware for the Central Controller, including the main UI, I2C master logic, and patch management.
* Prototyping the per-module UI system using SSD1306 displays and rotary encoders on a dedicated I2C bus.
* Designing initial versions of the backplane and module carrier boards.

## Navigating the Wiki

Use the sidebar or the links below to explore the project documentation:

* [[Architecture Overview]]: A detailed look at the hardware and software architecture, communication protocols, and system design.
* [[Getting Started]]: A guide for developers wanting to set up the build environment, compile firmware, and contribute.
* **(Planned) Module Documentation:** Detailed information on specific module types (Oscillator, Filter, FX, etc.).
* **(Planned) Hardware Documentation:** Schematics, PCB layouts, and Bill of Materials (BOMs).

## Contributing

This is an open-source project, and contributions are welcome! Please see our (Planned) `CONTRIBUTING.md` file for guidelines. For now, feel free to open an Issue for any questions, bug reports, or feature suggestions.
