# Project 2.1: Button Toggles LED

Use a push button as digital input: each press toggles the LED on or off.

## Concepts

- `INPUT` pins, `digitalRead()`
- Pull-down resistor (10 kΩ) so the pin is LOW when the button is released
- Simple software debouncing (delay after reading) so one press = one toggle

## Parts

- Arduino UNO R3, breadboard, USB cable, jumper wires
- 1× push button
- 1× 10 kΩ resistor (brown–black–orange)
- 1× 220 Ω resistor
- 1× LED

## Wiring (connection table)

| From | To |
|------|----|
| Arduino **GND** | Breadboard **−** strip (two places: one for LED, one for button circuit) |
| Arduino **5V** | (not used; we use pull-down) |
| Arduino **Pin 2** | One side of **push button**; also to one leg of **10 kΩ** |
| Other leg of **10 kΩ** | Breadboard **−** (GND) |
| Other side of **push button** | Breadboard **−** (GND) |
| Arduino **Pin 7** | **220 Ω** → **LED anode** (long leg) |
| **LED cathode** | Breadboard **−** (GND) |

When the button is **not** pressed: Pin 2 is pulled to GND via 10 kΩ → `LOW`.  
When **pressed**: Pin 2 is connected to GND through the button (still LOW if the other side is GND — see note).

**Important**: With the wiring above, when you press the button you connect Pin 2 to GND, so Pin 2 stays LOW. For the button to give HIGH when pressed, use this instead: one button leg to **5V**, the other leg to **Pin 2**, and 10 kΩ from **Pin 2 to GND** (pull-down). Then when the button is pressed, Pin 2 sees 5V (HIGH); when released, 10 kΩ pulls it to GND (LOW). Use the code below for that configuration.

**Recommended wiring for “HIGH when pressed”**:

| From | To |
|------|----|
| Arduino **5V** | One side of **push button** |
| Other side of **push button** | Arduino **Pin 2**; also one leg of **10 kΩ** |
| Other leg of **10 kΩ** | GND |
| Arduino **Pin 7** | 220 Ω → LED anode |
| LED cathode | GND |

## Code (copy-paste)

```cpp
const int BUTTON_PIN = 2;
const int LED_PIN    = 7;
const int DEBOUNCE_MS = 80;

int ledState = LOW;           // current LED state
int lastButtonState = LOW;
unsigned long lastDebounceTime = 0;

void setup() {
  pinMode(BUTTON_PIN, INPUT);
  pinMode(LED_PIN, OUTPUT);
  digitalWrite(LED_PIN, ledState);
}

void loop() {
  int reading = digitalRead(BUTTON_PIN);

  if (reading != lastButtonState) {
    lastDebounceTime = millis();
  }

  if ((millis() - lastDebounceTime) > DEBOUNCE_MS) {
    if (reading == HIGH) {
      ledState = (ledState == LOW) ? HIGH : LOW;
      digitalWrite(LED_PIN, ledState);
      lastDebounceTime = millis(); // avoid toggling again while held
    }
  }

  lastButtonState = reading;
}
```

If your wiring gives **LOW when pressed** (button between Pin 2 and GND, 10 kΩ from Pin 2 to 5V as pull-up), then change the condition to `if (reading == LOW)` where we check for a press.

## Upload and test

1. Upload the sketch. Press the button: LED should toggle on/off. Hold the button: it should only toggle once per press (debounce).

## Next

- **Project 2.2**: Potentiometer controls blink rate.
- **Project 2.3**: Tilt switch (same idea as button).
