# Project 3.1: DHT11 Temperature & Humidity (Serial Monitor)

Read temperature and humidity from the DHT11 and print them in the Serial Monitor.

## Concepts

- Using a library (DHT sensor library)
- Serial output for “dashboard” style monitoring
- Wiring a 3-pin sensor (VCC, GND, DATA)

## Parts

- Arduino UNO R3, breadboard, USB cable, jumper wires
- 1× DHT11 module (3 pins: VCC, GND, DATA)
- 1× 4.7 kΩ or 10 kΩ resistor (optional but recommended: pull-up on DATA)

## Wiring (connection table)

| Arduino | DHT11 module |
|---------|--------------|
| **5V** | **VCC** (or +) |
| **GND** | **GND** (or −) |
| **Pin 4** | **DATA** (or OUT/S) |

**Pull-up**: Connect a 4.7 kΩ or 10 kΩ resistor between **DATA** and **5V** (same 5V as VCC). Some modules have this on the board; if not, add it on the breadboard.

## Code (copy-paste)

Install the library first:

1. In Arduino IDE: **Sketch → Include Library → Manage Libraries**.
2. Search for **“DHT sensor library”** by Adafruit → **Install**.
3. If prompted, also install **“Adafruit Unified Sensor”**.

```cpp
#include <DHT.h>

#define DHTPIN 4
#define DHTTYPE DHT11

DHT dht(DHTPIN, DHTTYPE);

void setup() {
  Serial.begin(9600);
  dht.begin();
}

void loop() {
  float h = dht.readHumidity();
  float t = dht.readTemperature();

  if (isnan(h) || isnan(t)) {
    Serial.println("DHT read failed");
    delay(2000);
    return;
  }

  Serial.print("Temperature: ");
  Serial.print(t);
  Serial.print(" °C  |  Humidity: ");
  Serial.print(h);
  Serial.println(" %");

  delay(2000);  // DHT11 needs ~1–2 s between reads
}
```

## Upload and test

1. Upload the sketch.
2. Open **Tools → Serial Monitor**, set baud rate to **9600**.
3. You should see lines like: `Temperature: 24.00 °C  |  Humidity: 55.00 %` every 2 seconds.

If you see “DHT read failed”, check: VCC/GND, DATA to Pin 4, pull-up resistor, and that you’re not using a DHT22 with `DHTTYPE DHT11` (use `DHT22` in that case).

## Next

- Use this in **Project 5.1** (environment monitor) or **5.5** (multi-sensor station with 7-segment and RGB).
