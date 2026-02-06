# Arduino R3 Starter Kit — Zero to Hero Learning Path

A structured learning path using your **Arduino Basic Starter Kit** (UNO R3 with CH340). From IDE setup and kit familiarity to integrated projects using every component.

---

## Table of Contents

1. [IDE & Setup](#1-ide--setup)
2. [Kit Component Reference](#2-kit-component-reference)
3. [Learning Path Overview](#3-learning-path-overview)
4. [Level 0: Environment & First Upload](#level-0-environment--first-upload)
5. [Level 1: Outputs & Basics](#level-1-outputs--basics)
6. [Level 2: Inputs & Control](#level-2-inputs--control)
7. [Level 3: Sensors & Analog](#level-3-sensors--analog)
8. [Level 4: Displays, Sound & Modules](#level-4-displays-sound--modules)
9. [Level 5: Integrated Projects](#level-5-integrated-projects)
10. [Troubleshooting](#troubleshooting)

---

## 1. IDE & Setup

### Option A: Arduino IDE 2 (recommended for beginners)

- **Download**: [arduino.cc/en/software](https://www.arduino.cc/en/software) — get “Arduino IDE 2”.
- **Install**: Normal install for your OS. No extra compiler needed.
- **CH340 driver** (required for your board):  
  Your UNO R3 uses a **CH340** USB chip. On **macOS**: often works without a driver; if the board isn’t detected, install the CH340 driver from the board manufacturer or search “CH340 driver macOS”. On **Windows**: install the CH340 driver from the same source so the board shows as a COM port.
- **Board setup in IDE**:
  1. **Tools → Board → Arduino Uno**.
  2. **Tools → Port** → select the port that appears when you plug the board (e.g. `COM3` on Windows, `/dev/cu.usbserial-xxxx` on macOS).

### Option B: VS Code + PlatformIO

- **Install**: [platformio.org](https://platformio.org/) — install the “PlatformIO IDE” extension in VS Code.
- **New project**: “PlatformIO: New Project” → choose **Arduino Uno** and a folder.
- **CH340**: Same as above; driver may be needed for the board to appear.
- **Upload**: Use the PlatformIO “Upload” button or `pio run -t upload`.

**→ Step-by-step beginner guide for Option B (PlatformIO + CH340):** [PLATFORMIO_CH340_BEGINNER_GUIDE.md](PLATFORMIO_CH340_BEGINNER_GUIDE.md)

### Language you’ll use

- Arduino sketches are **C++** with Arduino-specific functions (`pinMode`, `digitalWrite`, `Serial`, etc.). No Rust in this path.

---

## 2. Kit Component Reference

Use this as a quick reference for every item in your kit: what it is, how it works, and how to connect it.

| Component | Qty | What it does | How to use / connect |
|-----------|-----|--------------|----------------------|
| **Arduino UNO R3 (CH340)** | 1 | Main board: ATmega328P, runs your code, provides 5 V, 3.3 V, GND, digital and analog pins. | Power via USB or barrel jack. Connect components to **GND**, **5V** or **3.3V**, and the pin numbers you use in code. |
| **Breadboard** | 1 | Solderless prototyping: horizontal rows (e.g. a–e and f–j) are connected; vertical bus strips (+, −) for power/GND. | Plug jumper wires and component legs into holes. Use + and − for 5 V and GND. |
| **USB cable (A to B)** | 1 | Powers the board and uploads code. | Connect Arduino “USB” socket to your computer. |
| **Jumper wires (M–M Dupont)** | 10 | Male-to-male for breadboard and Arduino headers. | Use to connect any pin on the Arduino to any row on the breadboard (or sensor/display pins). |
| **Resistors (3 kinds, 30 total)** | 30 | Limit current and divide voltage. Typical values in kits: **220 Ω** (red–red–brown), **1 kΩ** (brown–black–red), **10 kΩ** (brown–black–orange). | **LEDs**: 220 Ω in series with LED (either leg). **Buttons**: 10 kΩ as pull-down (between button and GND) or pull-up. **Analog sensors**: often 10 kΩ for voltage dividers. |
| **LEDs (Red / Green / Yellow)** | 5 each | Output: light when current flows (with correct polarity). | **Long leg = anode (+)** to resistor, then to digital pin (or 5 V via pin). **Short leg = cathode (−)** to GND. Always use a series resistor (e.g. 220 Ω). |
| **RGB LED** | 1 | One LED with 4 legs: common cathode (or anode) + R, G, B. | Common leg to GND (or 5 V); R, G, B each through ~220 Ω to three digital pins. Use PWM pins (3, 5, 6, 9, 10, 11) for color mixing. |
| **Push buttons** | 6 | Mechanical switch: closes when pressed. | One side to a digital pin; other side to GND. Use 10 kΩ pull-up (pin to 5 V) or pull-down (switch to GND, 10 kΩ from pin to GND) so the pin has a defined state when not pressed. |
| **Potentiometer (10 kΩ)** | 1 | Variable resistor; knob changes resistance. | Outer pins to 5 V and GND; middle pin (wiper) to an **analog** pin (e.g. A0). Read with `analogRead()`. |
| **1-digit 7-segment display** | 1 | Shows digits 0–9 via 7 segments (+ optional decimal). | Common anode or common cathode: common to 5 V or GND; each segment through ~220 Ω to a digital pin. You’ll need 7–8 pins; use a segment map in code. |
| **Passive buzzer** | 1 | Makes tone by varying frequency. | One leg to a digital pin (PWM capable is fine), other to GND. Use `tone(pin, frequency)` and `noTone(pin)`. |
| **Active buzzer** | 1 | Fixed tone when powered. | One leg to digital pin, other to GND. `digitalWrite(HIGH)` = beep, `LOW` = off. No frequency control. |
| **Tilt switch** | 1 | Ball or mercury switch: opens/closes with orientation. | Use like a button: one side to digital pin, other to GND; pull-up or pull-down resistor so the pin is defined when switch is open. |
| **Thermistor** | 1 | Resistance changes with temperature. | In a voltage divider with a fixed resistor (e.g. 10 kΩ); divider output to an analog pin. Convert ADC value to temperature with Steinhart–Hart or a simple lookup. |
| **DHT11** | 1 | Digital temperature and humidity sensor (single wire data). | VCC → 5 V, GND → GND, DATA → one digital pin. Use the DHT library; often needs a 4.7–10 kΩ pull-up on DATA. |
| **Water level sensor module** | 1 | Strip with exposed traces; conductance changes with water level. | VCC, GND, and analog (or digital) output to Arduino. Output to an analog pin; higher water = higher reading. |
| **Soil moisture sensor module** | 1 | Two probes; resistance depends on soil moisture. | VCC, GND, and analog (or digital) output. Analog output to A0 (or similar); higher moisture = higher (or lower, depending on module) reading. |
| **Obstacle avoidance module** | 1 | IR LED + receiver; detects reflection (e.g. object in front). | VCC, GND, and output (often digital). Output to digital pin; LOW or HIGH when obstacle detected (check module marking). |
| **Sound sensor module** | 1 | Microphone + circuitry; output reflects sound level. | VCC, GND, and analog/digital output. Analog to an analog pin for “volume” level; digital for threshold trigger. |

**Pin reminder (Arduino Uno)**  
- **Digital**: 0–13 (pins 0, 1 used by Serial). PWM: 3, 5, 6, 9, 10, 11.  
- **Analog**: A0–A5 (can also be used as digital 14–19).

---

## 3. Learning Path Overview

| Level | Focus | Main components | Goal |
|-------|--------|------------------|------|
| **0** | Setup | Board, USB, IDE | First blink, serial working |
| **1** | Outputs | Resistors, LEDs, breadboard | Blink, patterns, RGB, 7-segment |
| **2** | Inputs | Buttons, potentiometer, tilt | Digital/analog input, control flow |
| **3** | Sensors | DHT11, thermistor, soil, water, obstacle, sound | Real-world data and thresholds |
| **4** | Outputs+ | Buzzer, 7-segment, modules | Sound and display in projects |
| **5** | Integration | Multiple components | Full mini-projects (alarm, monitor, etc.) |

---

## Level 0: Environment & First Upload

**Goal**: Install IDE, install CH340 driver if needed, upload “Blink”, open Serial Monitor.

### Steps

1. Install Arduino IDE 2 (or PlatformIO).
2. Install CH340 driver so the board appears as a port.
3. Connect the board with the USB cable. Select **Board: Arduino Uno** and the correct **Port**.
4. Open **File → Examples → 01.Basics → Blink**.
5. Click **Upload** (arrow button). The built-in LED on the board (pin 13) should blink.

**No extra wiring** — this uses the onboard LED.

### Verify Serial

- In the sketch, add in `setup()`: `Serial.begin(9600);`
- In `loop()`, add: `Serial.println("Hello");` and a `delay(1000);`
- Upload, then open **Tools → Serial Monitor**, set baud rate to **9600**. You should see “Hello” every second.

---

## Level 1: Outputs & Basics

### Project 1.1: Single LED blink (external)

**Concepts**: `pinMode`, `digitalWrite`, `delay`, breadboard, current limiting.

**Wiring**

| Arduino | Component |
|---------|-----------|
| GND | Breadboard − (then to LED cathode/short leg) |
| Pin 7 | 220 Ω resistor → LED anode (long leg) |

**Code (minimal)**

```cpp
void setup() { pinMode(7, OUTPUT); }
void loop() {
  digitalWrite(7, HIGH);
  delay(500);
  digitalWrite(7, LOW);
  delay(500);
}
```

### Project 1.2: Three LEDs (traffic light pattern)

**Wiring**: Red LED + 220 Ω → pin 9; Yellow → pin 10; Green → pin 11. All cathodes to GND.

**Code idea**: Turn one on at a time in sequence (red → yellow → green → yellow) with delays to simulate a traffic light.

### Project 1.3: RGB LED

**Wiring**: Common cathode RGB: common to GND; R, G, B legs each via 220 Ω to pins 9, 10, 11 (PWM).

**Code idea**: Use `analogWrite(pin, value)` with 0–255 to mix colors (e.g. red, green, blue, yellow, cyan, magenta, white).

### Project 1.4: 7-segment display (0–9 counter)

**Wiring**: Depends on common anode vs common cathode. Typical:  
- Common to 5 V (common anode) or GND (common cathode).  
- Segments a–g (and dp if used) each through 220 Ω to digital pins (e.g. 2–8).  
Look up the pinout of your specific display (datasheet or kit guide).

**Code idea**: Define a byte array for which segments are ON for digits 0–9; in `loop()`, cycle through 0–9 every second and set the pins accordingly.

---

## Level 2: Inputs & Control

### Project 2.1: Button toggles LED

**Concepts**: Digital input, pull-down resistor, optional debouncing.

**Wiring**

| Arduino | Component |
|---------|-----------|
| Pin 2 | One side of button |
| GND | Other side of button; also 10 kΩ from pin 2 to GND (pull-down) |

LED (with 220 Ω) on pin 7 as in 1.1.

**Code idea**: `pinMode(2, INPUT);` In `loop()`, if `digitalRead(2) == HIGH`, toggle a state variable and flip the LED; add a short delay or simple debounce so one press = one toggle.

### Project 2.2: Potentiometer controls blink rate

**Wiring**: Pot outer pins to 5 V and GND; wiper (middle) to A0. LED on pin 7 with 220 Ω.

**Code**: `int v = analogRead(A0);` map `v` (0–1023) to a delay range (e.g. 50–500 ms) and use that in `delay()` for the LED blink.

### Project 2.3: Tilt switch as input

**Wiring**: Same as button — tilt switch between a digital pin (e.g. 2) and GND; 10 kΩ pull-down. Use tilt to turn an LED on/off or change a pattern.

---

## Level 3: Sensors & Analog

### Project 3.1: DHT11 temperature and humidity

**Wiring**: DHT11 VCC → 5 V, GND → GND, DATA → pin 4 (and often 4.7–10 kΩ from DATA to 5 V).

**Code**: Install “DHT sensor library” and “Adafruit Unified Sensor” from Library Manager. Read temperature and humidity; print to Serial every 2 seconds.

### Project 3.2: Thermistor temperature

**Wiring**: Thermistor in series with 10 kΩ between 5 V and GND; junction to A0. (Or thermistor to A0 and 10 kΩ to 5 V — same idea: voltage divider.)

**Code**: `analogRead(A0)`, then use a thermistor equation or lookup table to get temperature; print to Serial.

### Project 3.3: Soil moisture (analog)

**Wiring**: Module VCC → 5 V, GND → GND, AO (analog out) → A0.

**Code**: `analogRead(A0)`, map or threshold to “dry / moist / wet” and print. Useful for Level 5 plant monitor.

### Project 3.4: Water level sensor

**Wiring**: VCC, GND, and analog output to 5 V, GND, A0.

**Code**: Read A0; higher water level = higher (or lower) value; print or use for Level 5 water alarm.

### Project 3.5: Obstacle avoidance (digital)

**Wiring**: VCC, GND, OUT to 5 V, GND, digital pin (e.g. 2).

**Code**: `digitalRead(2)` — typically LOW when obstacle detected. Use to trigger LED or buzzer.

### Project 3.6: Sound sensor

**Wiring**: VCC, GND, analog out to A0 (or digital out to a digital pin for threshold).

**Code**: Read A0 for “volume” or use digital out for clap/trigger; print or use in Level 5.

---

## Level 4: Displays, Sound & Modules

### Project 4.1: Buzzer melodies (passive buzzer)

**Wiring**: Passive buzzer: one leg to pin 8, other to GND.

**Code**: `tone(8, 262); delay(200); noTone(8);` — 262 Hz is middle C. Build a short melody (array of frequencies and durations).

### Project 4.2: Active buzzer alarm

**Wiring**: Active buzzer between pin 8 and GND.

**Code**: `digitalWrite(8, HIGH)` to beep, `LOW` to silence. Combine with obstacle or sound sensor for a simple alarm.

### Project 4.3: 7-segment + potentiometer

**Wiring**: 7-segment as in 1.4; potentiometer to A0.

**Code**: Map `analogRead(A0)` to 0–9 and show that digit on the 7-segment (or 0–9 then scale to 0–99 with two digits if you had a second display).

---

## Level 5: Integrated Projects

These use multiple kit parts and tie together inputs, sensors, outputs, and (where applicable) sound/display.

### Project 5.1: Environment monitor (Serial dashboard)

**Components**: DHT11, thermistor (optional), soil or water sensor (optional).  
**Output**: Serial only.  
**Goal**: Print temperature, humidity, and optionally soil/water level in a loop; format clearly (e.g. “Temp: 24 C, Humidity: 60%, Soil: 450”).

### Project 5.2: Simple alarm (obstacle or sound)

**Components**: Obstacle avoidance **or** sound sensor, LED, active or passive buzzer.  
**Wiring**: Sensor output to digital (or analog with threshold); LED to one pin; buzzer to another.  
**Goal**: When obstacle detected or sound above threshold, turn on LED and buzzer; when clear, turn off.

### Project 5.3: Plant watering reminder

**Components**: Soil moisture sensor, LED(s), optional buzzer.  
**Wiring**: Soil AO to A0; green LED for “OK”, red for “water me”; optional buzzer.  
**Code**: If moisture below threshold, light red LED and beep every few seconds; above threshold, green LED only.

### Project 5.4: “Security” box (tilt + buzzer)

**Components**: Tilt switch, passive buzzer, LED.  
**Wiring**: Tilt as in 2.3; buzzer and LED on two pins.  
**Goal**: When tilt is detected (box moved), sound alarm and flash LED for a few seconds.

### Project 5.5: Multi-sensor station

**Components**: DHT11, potentiometer, 7-segment, RGB LED, button.  
**Goal**: Button cycles mode: show temperature digit on 7-segment, or humidity; potentiometer sets threshold; RGB color indicates range (e.g. blue = cold, red = hot). Combines digital/analog input, one sensor, and two output types.

---

## Troubleshooting

| Problem | Check |
|--------|--------|
| Board not found / wrong port | CH340 driver; try another USB cable (data-capable); try another USB port. |
| Upload fails | Correct board (Arduino Uno) and port; close other serial tools; press reset once right after “Uploading…” appears. |
| LED doesn’t light | Polarity (long leg = anode); 220 Ω in series; pin number in code matches wiring. |
| Button always HIGH or always LOW | Wiring (one side to pin, other to GND); pull-down or pull-up resistor; correct pin in code. |
| Analog readings noisy | Stable 5 V and GND; short wires; optional small capacitor (0.1 µF) from analog pin to GND. |
| DHT11 fails to read | DATA pull-up resistor (4.7–10 kΩ); don’t use long wires; check VCC/GND; try different digital pin. |
| 7-segment wrong segments | Verify common anode vs cathode and pinout; match segment letters (a–g) to your pins in code. |

---

## Next Steps After the Kit

- **More displays**: LCD I2C, OLED (I2C/SPI).  
- **Motors**: Servo, DC motor with driver (not in this kit).  
- **Communication**: Second Arduino (UART), ESP8266/ESP32 (Wi‑Fi), nRF24 (radio).  
- **Enclosures**: 3D print or cardboard for your Level 5 projects.  
- **C++**: Deeper C++ (classes, state machines) to structure larger sketches.

Use this path in order: do Level 0, then 1.1 → 1.2 → … and only move to the next level when the current one feels comfortable. Your kit has everything needed to go from zero to hero with the Arduino UNO R3.
