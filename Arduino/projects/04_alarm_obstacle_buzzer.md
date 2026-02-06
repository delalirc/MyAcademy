# Project 5.2: Simple Alarm (Obstacle + LED + Buzzer)

When the obstacle avoidance module detects something in front of it, turn on an LED and the buzzer. When clear, turn them off.

## Concepts

- Digital input from a module (obstacle sensor)
- Multiple outputs (LED + buzzer)
- Threshold behaviour: one state = alarm, other = idle

## Parts

- Arduino UNO R3, breadboard, USB cable, jumper wires
- 1× Obstacle avoidance module (IR)
- 1× LED + 220 Ω resistor
- 1× Active buzzer (or passive; we use simple on/off)

## Wiring (connection table)

| Arduino | Obstacle module |
|---------|------------------|
| **5V** | **VCC** |
| **GND** | **GND** |
| **Pin 2** | **OUT** (or signal) |

| Arduino | LED |
|---------|-----|
| **Pin 7** | 220 Ω → LED anode |
| **GND** | LED cathode |

| Arduino | Buzzer |
|---------|--------|
| **Pin 8** | Buzzer + (or one leg) |
| **GND** | Buzzer − (other leg) |

**Note**: Many obstacle modules output **LOW** when an obstacle is detected and **HIGH** when clear (or the opposite — check with Serial). The code below assumes **LOW = obstacle detected**. If yours is the opposite, swap the logic.

## Code (copy-paste)

```cpp
const int OBSTACLE_PIN = 2;
const int LED_PIN      = 7;
const int BUZZER_PIN   = 8;

void setup() {
  pinMode(OBSTACLE_PIN, INPUT);
  pinMode(LED_PIN, OUTPUT);
  pinMode(BUZZER_PIN, OUTPUT);
}

void loop() {
  int obstacle = digitalRead(OBSTACLE_PIN);

  // Common: LOW = obstacle detected
  if (obstacle == LOW) {
    digitalWrite(LED_PIN, HIGH);
    digitalWrite(BUZZER_PIN, HIGH);
  } else {
    digitalWrite(LED_PIN, LOW);
    digitalWrite(BUZZER_PIN, LOW);
  }
}
```

If your module uses **HIGH = obstacle**, use:

```cpp
  if (obstacle == HIGH) {
    digitalWrite(LED_PIN, HIGH);
    digitalWrite(BUZZER_PIN, HIGH);
  } else {
    ...
  }
```

## Upload and test

1. Upload the sketch.
2. Move your hand or an object in front of the sensor: LED and buzzer should turn on. Move away: they turn off.

## Optional: passive buzzer with tone

For a more noticeable alarm, use the **passive buzzer** and `tone()`:

```cpp
  if (obstacle == LOW) {
    digitalWrite(LED_PIN, HIGH);
    tone(BUZZER_PIN, 880);  // 880 Hz
  } else {
    digitalWrite(LED_PIN, LOW);
    noTone(BUZZER_PIN);
  }
```

## Next

- **Project 5.1**: Add DHT11 and print to Serial.
- **Project 5.3**: Soil moisture + LED/buzzer reminder.
- **Project 5.4**: Tilt switch + buzzer (security box).
