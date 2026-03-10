# Pico Dual-Sensor Proximity Monitor 📏

This project implements a dual-sensor distance monitoring system using a **Raspberry Pi Pico**. It simultaneously reads acoustic data from an Ultrasonic sensor (HC-SR04) and optical data from a VL53L1X Time-of-Flight (ToF) laser sensor. If an object breaches a defined threshold on either sensor, the system triggers a proximity warning.

A major feature of this repository is a **pure Raspberry Pi Pico C/C++ SDK port** of the Adafruit VL53L1X driver. All Arduino dependencies (`Wire.h`, `Arduino.h`, `delay()`) have been completely stripped out and replaced with native Pico hardware I2C and timing functions (`i2c_write_blocking`, `sleep_ms`, etc.).

## ✨ Features
* **Dual-Sensor Fusion:** Combines acoustic (Ultrasonic) and optical (ToF) distance sensing for reliable, complementary obstacle detection.
* **Pure Pico SDK:** Built entirely using the official Raspberry Pi Pico C/C++ SDK. No Arduino core or wrappers are required.
* **Custom VL53L1X Driver:** Includes a heavily modified Adafruit VL53L1X library optimized for native Pico I2C.
* **Non-Blocking ToF Reads:** Utilizes the VL53L1X's `dataReady()` polling and interrupt clearing to prevent the MCU from locking up while waiting for laser pulses.

## 🛠️ Hardware Requirements
* Raspberry Pi Pico (RP2040 or RP2350)
* VL53L1X Time-of-Flight (ToF) Sensor Breakout
* HC-SR04 (or compatible) Ultrasonic Distance Sensor
* Jumper wires & Breadboard

## 🔌 Pin Configuration

| Component | Pin Name | Pico GPIO Pin | Notes |
| :--- | :--- | :--- | :--- |
| **Ultrasonic** | TRIG | `GP0` | Configured as Output |
| **Ultrasonic** | ECHO | `GP1` | Configured as Input |
| **VL53L1X** | XSHUT | `GP25` | Sensor Reset / Shutdown Pin |
| **VL53L1X** | SDA | `GP28` | I2C0 SDA (Requires internal/external Pull-up) |
| **VL53L1X** | SCL | `GP29` | I2C0 SCL (Requires internal/external Pull-up) |

> **Note:** The proximity thresholds are currently configured in the code to **15 cm** for the ultrasonic sensor and **150 mm** for the ToF sensor.

## 🚀 How It Works
1. **Hardware Initialization:** The system configures the GPIO pins for the ultrasonic trigger/echo and initializes hardware `i2c0` at 400kHz for the ToF sensor.
2. **Sensor Boot:** The VL53L1X is hard-reset via the `XSHUT` pin, configured with STMicroelectronics' recommended initialization registers, and commanded to start ranging.
3. **Main Loop (100ms interval):**
   * **Ultrasonic:** Fires a 10µs acoustic pulse and measures the echo return time to calculate distance in centimeters.
   * **Time-of-Flight:** Polls the I2C status register. If a new laser measurement is ready, it fetches the distance in millimeters and clears the hardware interrupt to allow the next reading.
   * **Logic:** Evaluates both readings. If either value is below the safety threshold, it outputs a `WARNING: TOO CLOSE!` message to the standard I/O via USB/UART.

## 🧰 Build Instructions
1. Ensure you have the [Raspberry Pi Pico SDK](https://github.com/raspberrypi/pico-sdk) installed and configured.
2. Clone this repository.
3. Create a `build` directory and compile using CMake and Ninja:
   ```bash
   mkdir build
   cd build
   cmake ..
   ninja
