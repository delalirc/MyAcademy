# Project 1.4: 7-Segment Display — Count 0 to 9

Drive a single-digit 7-segment display to show 0–9 in a loop.

## Concepts

- Multiple digital outputs (one per segment)
- Byte patterns for digits (which segments are ON for 0, 1, … 9)
- Common anode vs common cathode wiring

## Parts

- Arduino UNO R3, breadboard, USB cable, jumper wires
- 1× single-digit 7-segment display
- 7× 220 Ω resistors (one per segment) — or 1 shared if you use a current-limiting driver; for simplicity we use one per segment

## Pinout (generic 7-segment)

Most 10-pin single-digit displays have two rows of 5 pins. Segments are usually lettered:

```
  aaa
 f   b
  ggg
 e   c
  ddd   dp
```

**You must check your display’s datasheet or kit sheet** to see which physical pin is a, b, c, d, e, f, g and common. Common anode = common pin to 5V; common cathode = common to GND.

**Example mapping** (replace with your actual pinout):  
Assume pins 1–10 on the display. Often: 1=E, 2=D, 3=COM, 4=C, 5=G, 6=DP, 7=B, 8=A, 9=F, 10=G (or similar). So we connect:

- Arduino pins 2–8 → segments a,b,c,d,e,f,g (each via 220 Ω).
- Common (e.g. pin 3) → 5V for common anode, or GND for common cathode.

The code below uses a **common cathode** layout and assumes:

- Segment **a** → Arduino 2, **b** → 3, **c** → 4, **d** → 5, **e** → 6, **f** → 7, **g** → 8.

If your display is **common anode**, we’ll invert the segment logic in code (turn segments OFF for 1, ON for 0).

## Wiring (connection table) — common cathode example

| Arduino pin | Through 220 Ω | 7-segment segment |
|-------------|----------------|-------------------|
| 2 | 220 Ω | a |
| 3 | 220 Ω | b |
| 4 | 220 Ω | c |
| 5 | 220 Ω | d |
| 6 | 220 Ω | e |
| 7 | 220 Ω | f |
| 8 | 220 Ω | g |
| GND | — | COM (common) |

For **common anode**: COM → 5V; in code use `segmentOn = LOW` and `segmentOff = HIGH`.

## Code (copy-paste) — common cathode

Segment order: a, b, c, d, e, f, g. Each byte is 0babcdefg (1 = segment ON).

```cpp
const int SEG_PINS[] = {2, 3, 4, 5, 6, 7, 8};
const int N_SEG = 7;

// Bit pattern for 0-9: a=bit0, b=bit1, ..., g=bit6 (common cathode: 1=ON)
const byte DIGITS[] = {
  0b0111111, // 0
  0b0000110, // 1
  0b1011011, // 2
  0b1001111, // 3
  0b1100110, // 4
  0b1101101, // 5
  0b1111101, // 6
  0b0000111, // 7
  0b1111111, // 8
  0b1101111  // 9
};

void setup() {
  for (int i = 0; i < N_SEG; i++)
    pinMode(SEG_PINS[i], OUTPUT);
}

void showDigit(int n) {
  if (n < 0 || n > 9) return;
  byte pat = DIGITS[n];
  for (int i = 0; i < N_SEG; i++)
    digitalWrite(SEG_PINS[i], (pat >> i) & 1);
}

void loop() {
  for (int i = 0; i <= 9; i++) {
    showDigit(i);
    delay(800);
  }
}
```

If your physical order is different (e.g. pin 2 = g, pin 3 = f, …), either reorder `SEG_PINS[]` to match your wiring or reorder the bits in `DIGITS[]` to match your pin order.

**Common anode**: In `showDigit`, set segment pin to `!((pat >> i) & 1)` (or use `LOW` for ON and `HIGH` for OFF).

## Upload and test

1. Wire according to **your** display’s pinout (a–g and COM).
2. If a digit looks wrong, swap segment wires or fix the bit order in `DIGITS`.
3. You should see 0, 1, 2, … 9 repeating.

## Next

- **Project 4.3**: Potentiometer sets value 0–9 and show it on the 7-segment.
- **Project 5.5**: Show DHT11 temperature or humidity digit on the 7-segment.
