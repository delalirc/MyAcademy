# Arduino R3 Starter Kit — MyAcademy

Learning materials for the **Arduino Basic Starter Kit** (UNO R3 with CH340). C++ and Arduino IDE; no Rust.

## Contents

| File | Description |
|------|-------------|
| **ARDUINO_R3_LEARNING_PATH.md** | Full zero-to-hero path: IDE setup, kit component reference, levels 0–5, troubleshooting |
| **PLATFORMIO_CH340_BEGINNER_GUIDE.md** | Step-by-step: VS Code + PlatformIO + CH340 driver (Option 2), from install to first upload |
| **projects/** | Step-by-step projects with wiring tables and code |

## Quick start

1. Install [Arduino IDE 2](https://www.arduino.cc/en/software) and the **CH340 driver** for your OS.
2. Open **ARDUINO_R3_LEARNING_PATH.md** and follow **Level 0** (first upload + Serial).
3. Do **Level 1** projects in order (single LED → traffic lights → RGB → 7-segment).
4. Use **projects/** for detailed wiring and copy-paste sketches.

## Kit at a glance

- **Board**: Arduino UNO R3 (CH340)
- **Breadboard**, USB cable, jumper wires (M–M)
- **Outputs**: LEDs (red/green/yellow ×5 each), RGB LED, 7-segment, passive/active buzzer
- **Inputs**: Buttons (6), potentiometer (10K), tilt switch
- **Sensors**: DHT11, thermistor, soil moisture, water level, obstacle avoidance, sound

All projects in this folder are designed to use only these components.
