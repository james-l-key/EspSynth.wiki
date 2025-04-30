# Getting Started with Development

This guide is intended for developers who want to compile, flash, and modify the firmware for the ESP32-S3 Modular Synthesizer modules.

## Prerequisites

### Hardware

* **Minimum:**
    * 1x ESP32-S3 Development Board with USB-C (e.g., ESP32-S3-DevKitC-1-N32R8V for Central Controller testing).
    * 1x ESP32-S3 Development Board (e.g., ESP32-S3-DevKitC-1-N8R2 for a basic module).
    * Appropriate USB-C cables for flashing and power.
    * A stable 5V power supply capable of powering multiple DevKits if testing interactions.
* **Recommended:**
    * JTAG Debugger compatible with ESP32-S3 (e.g., ESP-PROG) for easier debugging.
    * Components for testing specific modules (e.g., SSD1306 display, rotary encoder, audio DAC/ADC breakouts).
    * Basic wiring tools (jumper wires, breadboard).

### Software

* **Git:** For cloning the repository.
* **ESP-IDF (Espressif IoT Development Framework):** This project relies heavily on ESP-IDF.
    * Follow Espressif's official **[ESP-IDF Programming Guide](https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/get-started/index.html)** for installation instructions specific to your OS (Windows, macOS, Linux).
    * Ensure you install **version X.Y.Z** *(Update with the specific ESP-IDF version the project targets)* or later, including all prerequisites (CMake, Python, Ninja, etc.).
    * Make sure the required toolchains for ESP32-S3 are installed.

## Setup Instructions

1.  **Clone the Repository:**
    ```bash
    # Replace [Repo URL] with the actual URL of your Git repository
    git clone --recursive [Repo URL]
    cd esp32-s3-modular-synth # Or your repository's root directory name
    ```
    *(Note: Use `--recursive` if your project uses Git submodules, for example, for a shared menu library)*

2.  **Set up ESP-IDF Environment:**
    * Navigate to your `esp-idf` directory.
    * Run the environment script (this needs to be done for every new terminal session):
        * Linux/macOS: `. ./export.sh`
        * Windows: `export.bat`

3.  **Build and Flash Firmware (Example: Central Controller):**
    * Navigate to the specific module's firmware directory:
        ```bash
        cd firmware/central_controller # Adjust path as necessary
        ```
    * **Set Target:** Tell ESP-IDF you are building for ESP32-S3:
        ```bash
        idf.py set-target esp32s3
        ```
    * **(Optional) Configure:** Open the project configuration menu:
        ```bash
        idf.py menuconfig
        ```
        * Review settings under `Component config` -> `ESP32-S3 Modular Synth` (or similar).
        * Configure Wi-Fi credentials if needed (`Component config` -> `ESP WiFi`).
        * Set default I2C addresses if applicable for the module.
        * Save and exit.
    * **Build:** Compile the firmware:
        ```bash
        idf.py build
        ```
    * **Flash:** Connect your ESP32-S3 board via USB and upload the firmware (replace `/dev/ttyUSB0` or `COM3` with your board's serial port):
        ```bash
        # Linux example
        idf.py -p /dev/ttyUSB0 flash
        # Windows example
        idf.py -p COM3 flash
        ```
    * **Monitor:** View serial output:
        ```bash
        # Linux example
        idf.py -p /dev/ttyUSB0 monitor
        # Windows example
        idf.py -p COM3 monitor
        ```
        (Press `Ctrl+]` to exit the monitor).

## Next Steps

* Start by building and flashing the `Central Controller` firmware.
* Try building and flashing firmware for a simple processing module (e.g., `Oscillator`).
* Explore the source code in the `firmware/` directory.
* Refer to the [[Architecture Overview]] for understanding module interactions.

Happy Hacking!
