# Project 1.1: Single LED Blink (External)

First circuit on the breadboard: one LED and a resistor, controlled by code.

## Concepts

- `pinMode()`, `digitalWrite()`, `delay()`
- Breadboard layout
- Current limiting with a resistor (220 Ω)
- LED polarity (long leg = anode, short leg = cathode)

## Parts

- Arduino UNO R3, breadboard, USB cable
- 1× LED (any color)
- 1× 220 Ω resistor (red–red–brown–gold)
- 2× jumper wires (M–M)

## Wiring (connection table)

| From | To |
|------|----|
| Arduino **GND** | Breadboard **−** (blue strip) |
| Arduino **Pin 7** | One leg of **220 Ω** resistor |
| Other leg of **220 Ω** | **LED anode** (long leg) |
| **LED cathode** (short leg) | Breadboard **−** (same strip as GND) |

**Breadboard tip**: Plug GND into one hole of the − strip; plug the LED cathode into another hole on the same − strip. They are connected by the strip.

## Schematic (text)

```
     Pin 7 ----[220Ω]---- LED (long leg) ---- LED (short leg) ---- GND
```

## Code (copy-paste)

```cpp
const int LED_PIN = 7;

void setup() {
  pinMode(LED_PIN, OUTPUT);
}

void loop() {
  digitalWrite(LED_PIN, HIGH);   // LED on
  delay(500);                    // 500 ms
  digitalWrite(LED_PIN, LOW);    // LED off
  delay(500);
}
```

## Upload and test

1. Connect the board via USB, select **Arduino Uno** and the correct **Port**.
2. Paste the code, click **Upload**.
3. The external LED should blink every 0.5 s. If it doesn’t, check: LED polarity, resistor in series, Pin 7 and GND connections.

## Next

- **Project 1.2**: Three LEDs (traffic light) — same idea, pins 9, 10, 11.
