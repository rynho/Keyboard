# Keyboard
Design a 3D printed hot-swappable mechanical keyboard.

### Mainly following 68key layout, with some tweak:
1. Adding a Layer key to make it 69 keys.
2. On row 5, Space 6U, others 1U. Put Fn between left Ctrl and Win, put Layer between right Alt and Ctrl.
3. Make the four navigation key on last column Home, PgUp, PgDn, End.
4. Fn + Backspace = Del; Fn + Home = Ins.

```
+-----------------------------------------------------------------------------------------------------+
|  [USB-C]  [RP2040-Zero + GP16 Layer RGB]      [74HC138 + 8 Status LEDs (Y0..Y7)]      [ROTARY KNOB] |  <- Row 0 (Top Bezel)
+-----------------------------------------------------------------------------------------------------+
| Esc |  1 |  2 |  3 |  4 |  5 |  6 |  7 |  8 |  9 |  0 |  - |  = |   Backspace (2u)    |    Home     |  <- Row 1 (16u)
| Tab(1.5)|  Q |  W |  E |  R |  T |  Y |  U |  I |  O |  P |  [ |  ] |    \ | (1.5u)   |    PgUp     |  <- Row 2 (16u)
| Caps(1.75)|  A |  S |  D |  F |  G |  H |  J |  K |  L |  ; |  ' |    Enter (2.25u)   |    PgDn     |  <- Row 3 (16u)
| LShift(2.25)|  Z |  X |  C |  V |  B |  N |  M |  , |  . |  / | RShift(1.75)  |  Up   |    End      |  <- Row 4 (16u)
| LCtrl| Fn | Win|LAlt|            Space (6u)          |RAlt|Layer|RCtrl| Left  | Down  |    Right    |  <- Row 5 (16u)
+-----------------------------------------------------------------------------------------------------+
```

### Layer function:
|Physical Top Row Key | Base Layer (0) | Hold Fn (Layer 1) | Hold Layer (Layer 15) |
|---------------------|----------------|-------------------|-----------------------|
|Esc / `              | KC_ESC         | KC_GRV (~)        | TO(0) (Reset to Base)|
|1 – 0                | 1 – 0          | F1 – F10          | TO(1) – TO(10) (Layers 1–10)|
|-                    | - (_)          | F11               | TO(11) (Layer 11)|
|= (+)                | = (+)          | F12               | TO(12) (Layer 12)|


### RP2040-Zero Master Pin Assignment:
The Waveshare RP2040-Zero has 20 easy-to-solder edge pins (GP0–GP15, GP26–GP29) plus backside pads (GP17–GP25).
Assigning 12 GP pins following Japanese Duplex Wiring (6*6*2=72, each round scan twice: from Col to Row, and Row to Col) to key matrix: 69 real keys. Assign 3 pins to Rotary Encoder (Push, A, B); and another 3 pins to 3-8 decoder.

|Function            | RP2040-Zero Pin(s)     | Notes|
|--------------------|------------------------|------|
|Matrix Rows (6)     | GP0 – 5                | Supports 8 logical rows|
|Matrix Cols (6)     | GP6 – 11               | 6 x 6 x 2 = 72 keys (fits 69 keys)|
|Spare               | GP12, 13               | Available for future buzzer, OLED or under-glow RGB|
|M6701 Encoder       | GP14, 15, 26           | GP14=Push, GP15=A, GP26=B|
|Decoder (74HC138)   | GP27 - 29 (A0, A1, A2) | 3-bit address for 8 status/ring LEDs|
|Layer Indicator RGB | GP16                   | Built-in WS2812 RGB LED (0 extra pins)|


### 6 x 6 Japanese Duplex Matrix (69/72 slots used)
- Table A - Left Half (33 keys): Forward Diodes (COL2ROW) — Black stripe (cathode) faces the Row wire (GP0–GP5).

| | Col 0 (GP6) | Col 1 (GP7) | Col 2 (GP8) | Col 3 (GP9) | Col 4 (GP10) | Col 5 (GP11) |
|--|--|--|--|--|--|--|
| Row 0 (GP0) | Esc | 1 | 2 | 3 | 4 | 5 |
| Row 1 (GP1) | Tab | Q | W | E | R | T |
| Row 2 (GP2) | Caps | A | S | D | F | G |
| Row 3 (GP3) | LShift | Z | X | C | V | B |
| Row 4 (GP4) | LCtrl | Fn | Win | LAlt | Space (6u) | 6 |
| Row 5 (GP5) | Y | H | N | (Spare) | (Spare) | (Spare) |

(Note: Putting 6, Y, H, N into Row 4/5 of the Left Half keeps the physical split clean right between columns 6/Y/H/N and 7/U/J/M!)

- Table B: Right Half — Reverse Diodes (ROW2COL, Stripe → Col Wire) — 36 keys

| | Col 0 (GP6) | Col 1 (GP7) | Col 2 (GP8) | Col 3 (GP9) | Col 4 (GP10) | Col 5 (GP11) |
|--|--|--|--|--|--|--|
|Row 0 (GP0) | 7 | 8 | 9 | 0 | - | = |
|Row 1 (GP1) | U | I | O | P | [ | ] |
|Row 2 (GP2) | J | K | L | ; | ' | Enter |
|Row 3 (GP3) | M | , | . | / | RShift | Up |
|Row 4 (GP4) | RAlt | Layer (69th) | RCtrl | Left | Down | Right |
|Row 5 (GP5) | Bksp | \ | Home (Row 1 nav) | PgUp (Row 2 nav) | PgDn (Row 3 nav) | End (Row 4 nav) |

(And your MT6701 Rotary Encoder connects directly to GP14 (PUSH), GP15 (A), and GP26 (B)—completely outside the 6 × 6 matrix!)
            

### 8-LED Decoder (Y0–Y7) Display Map:
With 8 multiplexed LEDs plus solid vs. slow-blink states in QMK, you have massive visual bandwidth:
• Y0 & Y1 (Lock Indicators):
  - Y0 Solid = Caps Lock
  - Y1 Solid = Num Lock
  - Y0 + Y1 Solid = Scroll Lock
  - (Bonus: Y0 Blink = Win-Lock / Gaming Mode)

• Y2–Y5 (4-Bit Binary Encoder Mode 0–15):
  - Displays up to 16 encoder modes (0000 to 1111), plus solid vs. slow blink can double that to 32 modes
  - Solid = Coarse step, Blink = Fine step

• Y6 & Y7 (2-Bit System / Macro Statuses):
  - Y6 Solid/Blink = Dynamic Macro Recording / Playback active
  - Y7 Solid/Blink = OS Mode (Windows vs. Mac) or Auto-Shift / Caps Word active


### Quick Full BOM Checklist (Plus Extras)
• 1× Waveshare RP2040-Zero
• 1× 74HC138 3-to-8 Decoder IC (DIP-16 package is easiest for breadboard/hand-wiring)
• 8× 3mm or 5mm LEDs (for your Y0–Y7 status/encoder binary indicators) + 1× 330Ω resistor
• 69× Kailh MX Hot-Swap Sockets (or Mill-Max sockets)
• 1× MT6701-STD Pressable Rotary Encoder + Knob
• 69× 1N4148 Through-Hole Diodes (buy 100)
• ~3–4 meters of 24–28 AWG solid-core or silicone-insulated hookup wire


### MT6701 Hall Encoder Knob:
Run this short Arduino sketch before soldering Pin 2 (MODE) to Pin 4 (GND).

Temporary Programming Wiring (RP2040-Zero → MT6701 5-Pin Header)
• 5V (VBUS pin on RP2040-Zero) → VDD (Important: MT6701 requires 4.5V–5.5V on VDD to permanently burn settings into its internal EEPROM; 3.3V only changes volatile registers until power-off!)
• GND → GND
• GP4 (I²C0 SDA) → SDA
• GP5 (I²C0 SCL) → SCL

```
#include <Wire.h>

#define MT6701_ADDR 0x06

void writeReg(uint8_t reg, uint8_t val) {
  Wire.beginTransmission(MT6701_ADDR);
  Wire.write(reg);
  Wire.write(val);
  Wire.endTransmission();
  delay(5);
}

uint8_t readReg(uint8_t reg) {
  Wire.beginTransmission(MT6701_ADDR);
  Wire.write(reg);
  Wire.endTransmission(false);
  Wire.requestFrom(MT6701_ADDR, (uint8_t)1);
  return Wire.available() ? Wire.read() : 0;
}

void setup() {
  Serial.begin(115200);
  while (!Serial) delay(10);

  // Set I2C pins for RP2040-Zero (GP4 = SDA, GP5 = SCL)
  Wire.setSDA(4);
  Wire.setSCL(5);
  Wire.begin();

  Serial.println("Configuring MT6701 for 24 PPR ABZ Quadrature Mode...");

  // 1. Set ABZ_RES (Registers 0x30 & 0x31, 10-bit value = PPR - 1)
  // For 24 PPR -> 24 - 1 = 23 (0x017)
  // Reg 0x30 [1:0] = upper 2 bits of ABZ_RES (0x00)
  // Reg 0x31 [7:0] = lower 8 bits of ABZ_RES (23 = 0x17)
  uint8_t reg30 = readReg(0x30) & 0xFC; // Preserve upper bits (HYST/direction)
  writeReg(0x30, reg30 | 0x00);
  writeReg(0x31, 23);

  // 2. Burn settings permanently into EEPROM (requires 5V on VDD!)
  // Send EEPROM programming key sequence: 0x09 <- 0xB3, then 0x0A <- 0x05
  writeReg(0x09, 0xB3);
  writeReg(0x0A, 0x05);
  delay(600); // Wait >500ms for EEPROM write cycle to complete

  Serial.println("Done! Disconnect power, solder Pin 2 (MODE) to Pin 4 (GND), and switch VDD to 3.3V.");
}

void loop() {}
```

After Running the Script:
1. Unplug USB so the MT6701 power-cycles and reloads its newly burned EEPROM.
2. Solder Pin 2 (MODE) → Pin 4 (GND) on the SOP-8 chip (and tack your wire onto Pin 5 PUSH).
3. Switch VDD to 3V3 on the RP2040-Zero for normal keyboard operation, and connect SDA (A) → GP15, SCL (B) → GP26, and PUSH → GP14.


Caution:
When the magnet gets too close (typically < 0.5 mm air gap with a standard N35/N52 neodymium magnet), the peaks of those sine and cosine waves flatten out (clip).
1. 3D-Printed Isolation Ceiling (0.4 mm–0.6 mm thick): Print a 0.4 mm or 0.6 mm roof (2–3 layers at 0.2 mm layer height) over the MT6701 chip.
2. Resting Air Gap (~1.0 mm–1.2 mm total from IC top to magnet bottom): Gives clean, jitter-free rotation without dropping below the minimum field threshold.
3. Pressed Air Gap (~0.5 mm–0.6 mm against your printed roof): Brings the 3 mm magnet close enough to reliably cross the MT6701's PUSH threshold without hitting saturation.
4. Tight Centering (±0.2 mm): Because a 3 mm magnet has a smaller uniform field sweet spot than a 6 mm magnet, make sure your 3D-printed knob shaft guides it cleanly without side-to-side wobble (e.g., using a 3 mm inner-diameter MR63ZZ or 683ZZ miniature ball bearing, or a snug greased PETG sleeve).




### MT6701 Magnet Testing:
According to the MagnTek MT6701 documentation, the chip's internal registers update immediately over I²C (without burning EEPROM), and the EEPROM has limited write cycles—so calibrating live first and burning once at the end is the best approach.

How to Live-Test Magnet Range & PUSH Threshold Before Burning EEPROM

1. Test Without Burning (3.3V or 5V on VDD):
   • Omit the EEPROM burn commands (0x09 and 0x0A). Any values you write to the configuration registers take effect immediately in volatile memory until power is removed.
2. Measure Usable Rotation Distance (Angle Smoothness):
   • Read the 14-bit angle registers (0x03 and 0x04) in a continuous loop while spinning your 3 mm × 2 mm magnet at different heights (using 0.2 mm 3D-printed spacer shims or playing cards).
   • What to look for: Find the minimum and maximum height where the raw count (0–16383) increments smoothly across a full 360° turn without stalling near peaks (saturation) or jumping erratically (too weak).
3. Calibrate the PUSH Trigger Height (Pin 5):
   • The MT6701's PUSH function detects rapid Z-axis magnetic field amplitude changes (\(\sqrt{A_{\sin }^{2}+A_{\cos }^{2}}\)) and drives Pin 5 (PUSH) low when the change crosses the programmed threshold.
   • Connect Pin 5 (PUSH) to a spare RP2040 GPIO (INPUT_PULLUP) during your I²C test so the Serial Monitor prints "PUSH TRIGGERED!" live as you press the magnet from your resting shim height down to your stop shim height.
   • Adjust the PUSH sensitivity/threshold register over I²C until pressing down triggers Pin 5 reliably every time without false-triggering during normal rotation.
4. Burn EEPROM Once (5V on VDD):
   • Once you have verified your exact shim heights (resting_gap and stop_gap), 24 PPR resolution, and PUSH threshold, make sure VDD is at 5V (4.5V–5.5V) and trigger the EEPROM burn sequence once.


Interactive Calibration Sketch (Test First, Type 'B' in Serial Monitor to Burn)
```
#include <Wire.h>

#define MT6701_ADDR 0x06
#define PUSH_TEST_PIN 6  // Connect MT6701 Pin 5 (PUSH) here during test

void writeReg(uint8_t reg, uint8_t val) {
  Wire.beginTransmission(MT6701_ADDR);
  Wire.write(reg);
  Wire.write(val);
  Wire.endTransmission();
  delay(5);
}

uint8_t readReg(uint8_t reg) {
  Wire.beginTransmission(MT6701_ADDR);
  Wire.write(reg);
  Wire.endTransmission(false);
  Wire.requestFrom(MT6701_ADDR, (uint8_t)1);
  return Wire.available() ? Wire.read() : 0;
}

uint16_t readAngle14Bit() {
  Wire.beginTransmission(MT6701_ADDR);
  Wire.write(0x03); // ANGLE_H (0x03) & ANGLE_L (0x04)
  Wire.endTransmission(false);
  Wire.requestFrom(MT6701_ADDR, (uint8_t)2);
  if (Wire.available() < 2) return 0;
  uint8_t h = Wire.read();
  uint8_t l = Wire.read();
  return ((uint16_t)h << 6) | (l >> 2); // 0..16383
}

void setup() {
  Serial.begin(115200);
  while (!Serial) delay(10);

  pinMode(PUSH_TEST_PIN, INPUT_PULLUP);
  Wire.setSDA(4);
  Wire.setSCL(5);
  Wire.begin();

  // Configure 24 PPR (24 - 1 = 23) in volatile registers first (NO EEPROM burn yet)
  uint8_t reg30 = readReg(0x30) & 0xFC;
  writeReg(0x30, reg30 | 0x00);
  writeReg(0x31, 23);

  Serial.println("Live Test Mode: Rotate & press magnet. Send 'B' to burn EEPROM (requires 5V VDD).");
}

void loop() {
  uint16_t raw = readAngle14Bit();
  float deg = (raw * 360.0f) / 16384.0f;
  bool pushed = (digitalRead(PUSH_TEST_PIN) == LOW);

  Serial.print("Angle: ");
  Serial.print(deg, 1);
  Serial.print(" deg | Raw: ");
  Serial.print(raw);
  Serial.print(" | PUSH Pin: ");
  Serial.println(pushed ? "ACTIVE (LOW)" : "Idle");

  if (Serial.available()) {
    char cmd = Serial.read();
    if (cmd == 'B' || cmd == 'b') {
      Serial.println("Burning EEPROM now (ensure VDD = 5V)...");
      writeReg(0x09, 0xB3);
      writeReg(0x0A, 0x05);
      delay(650); // Datasheet requires >600ms window
      Serial.println("EEPROM Burn Complete! Power cycle and ground Pin 2 (MODE).");
    }
  }
  delay(80);
}
```
