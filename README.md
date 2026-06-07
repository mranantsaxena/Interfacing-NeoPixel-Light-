# Interfacing-NeoPixel-Light-

Simulation Link : https://www.tinkercad.com/things/8fnIl55JJyM-interfacing-neopixel-light?sharecode=YnOrTc5GOghFL-JXGMR-hkPMC-CQOOP-Hc5tlUkBF60


This repository features an Arduino project demonstrating how to interface and control a WS2812B NeoPixel LED strip. Simulated in Tinkercad, the C++ code uses the Adafruit NeoPixel library to generate a dynamic RGB color-wipe effect. It serves as a foundational project for exploring embedded systems, addressable lighting, and timing protocols.

## 🚀 Features
* **Addressable Control:** Individually controls 4 WS2812B LEDs using a single data pin.
* **Dynamic Animations:** Implements a custom `colorWipe` function for sequential RGB lighting effects.
* **Simulation-Ready:** Fully designed and tested in the Tinkercad environment, ensuring safe validation before hardware deployment.

## 🛠️ Hardware Requirements
If you are building this physically, you will need:
* 1x Arduino Uno (or compatible microcontroller)
* 1x WS2812B NeoPixel LED Strip (4 pixels used in simulation)
* Jumper Wires
* *Recommended for physical hardware:* 300-500Ω Resistor (Data line) and 1000µF Capacitor (Power lines).

## 🔌 Circuit Pinout
| Arduino Pin | NeoPixel Pin | Wire Color (Simulation) | Description |
| :--- | :--- | :--- | :--- |
| **5V** | 5V / VCC | Red | Provides power to the LED strip. |
| **GND** | GND | Green | Common ground connection. |
| **Digital Pin 6** | DIN (Data In) | Yellow | Transmits control signals to the LEDs. |

## 💻 Software & Libraries
This project relies on the **Adafruit NeoPixel Library**. 
* **In Tinkercad:** The library is natively supported. Simply `#include <Adafruit_NeoPixel.h>` at the top of your sketch.
* **In Arduino IDE:** Go to `Sketch` -> `Include Library` -> `Manage Libraries`, search for "Adafruit NeoPixel", and install it.

## 🧠 Technical Concepts Explored
* **Embedded System Interfacing:** Connecting and driving external peripherals via microcontrollers.
* **Strict Timing Protocols:** Understanding how WS2812B LEDs require precise 800 kHz bit-banged signals, handled via the Adafruit library.
* **Memory Management:** Modifying data in the microcontroller's RAM (`setPixelColor`) before pushing it to the hardware (`show`).

## ⚙️ How to Run
1. Open the [Tinkercad](https://www.tinkercad.com/) simulation environment.
2. Recreate the circuit using the pinout table above.
3. Paste the `sketch.ino` code into the code editor.
4. Click **Start Simulation** to observe the RGB color-wipe effect.
