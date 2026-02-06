# Project 5.3: Plant Watering Reminder

Use the soil moisture sensor to turn on a “water me” LED (and optional buzzer) when the soil is dry.

## Concepts

- Analog input (`analogRead`)
- Threshold comparison
- Combining sensor + LED + optional buzzer

## Parts

- Arduino UNO R3, breadboard, USB cable, jumper wires
- 1× Soil moisture sensor module (VCC, GND, AO)
- 1× Red LED + 220 Ω (needs water)
- 1× Green LED + 220 Ω (OK)
- Optional: active buzzer

## Wiring (connection table)

| Arduino | Soil moisture module |
|---------|----------------------|
| **5V** | **VCC** |
| **GND** | **GND** |
| **A0** | **AO** (analog output) |

| Arduino | Red LED (water me) |
|---------|---------------------|
| **Pin 7** | 220 Ω → red LED anode |
| **GND** | red LED cathode |

| Arduino | Green LED (OK) |
|---------|-----------------|
| **Pin 8** | 220 Ω → green LED anode |
| **GND** | green LED cathode |

| Arduino | Buzzer (optional) |
|---------|--------------------|
| **Pin 9** | Buzzer + |
| **GND** | Buzzer − |

**Note**: Some modules give **high** ADC when dry, others when wet. You may need to swap the logic below or adjust `DRY_THRESHOLD` after reading values in Serial.

## Code (copy-paste)

```cpp
const int MOISTURE_PIN = A0;
const int RED_LED_PIN  = 7;   // needs water
const int GREEN_LED_PIN = 8;  // OK
const int BUZZER_PIN   = 9;   // optional

// Tune after testing: open Serial Monitor, read values when dry vs wet
const int DRY_THRESHOLD = 400;   // below this = dry (adjust for your sensor)
const unsigned long BEEP_INTERVAL_MS = 3000;  // beep every 3 s when dry

unsigned long lastBeep = 0;

void setup() {
  pinMode(RED_LED_PIN, OUTPUT);
  pinMode(GREEN_LED_PIN, OUTPUT);
  pinMode(BUZZER_PIN, OUTPUT);
  Serial.begin(9600);
}

void loop() {
  int raw = analogRead(MOISTURE_PIN);

  if (raw < DRY_THRESHOLD) {
    // Dry: red on, green off, optional beep
    digitalWrite(RED_LED_PIN, HIGH);
    digitalWrite(GREEN_LED_PIN, LOW);
    if (millis() - lastBeep > BEEP_INTERVAL_MS) {
      digitalWrite(BUZZER_PIN, HIGH);
      delay(100);
      digitalWrite(BUZZER_PIN, LOW);
      lastBeep = millis();
    }
  } else {
    // Moist enough: green on, red off, buzzer off
    digitalWrite(RED_LED_PIN, LOW);
    digitalWrite(GREEN_LED_PIN, HIGH);
    digitalWrite(BUZZER_PIN, LOW);
    lastBeep = millis();
  }

  Serial.print("Moisture: ");
  Serial.println(raw);
  delay(500);
}
```

**Calibrate**: Put the probe in dry soil and in wet soil, watch Serial. Set `DRY_THRESHOLD` between those values (e.g. if dry ≈ 300 and wet ≈ 600, use 400).

## Upload and test

1. Insert the soil sensor probes into a pot (or a cup of dry/wet soil for testing).
2. Upload and open Serial Monitor: note the values.
3. Adjust `DRY_THRESHOLD` so red LED and beep appear when you consider the soil “dry”.

## Next

- **Project 5.1**: Add DHT11 and print temp/humidity to Serial.
- **Project 5.5**: Multi-sensor station (DHT11 + pot + 7-segment + RGB).
