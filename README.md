# Automatic sliding door with Arduino and MATLAB

An HC-SR04 sensor measures distance near a doorway. MATLAB uses a 50 cm detection threshold to control a DC motor through an Arduino Uno and L298N motor driver.

[Open the project report](github%20mathlab%20work.docx) · DOCX

## Control sequence

1. **Measure** — The Arduino interfaces with the ultrasonic sensor to obtain a distance reading.
2. **Decide** — MATLAB compares the reading with the detection threshold.
3. **Actuate** — The Arduino passes motor commands to the L298N, which drives the motor.

## Suggested verification

Compare readings at 40 cm and 60 cm to exercise both sides of the threshold. Then test near 50 cm to see whether small fluctuations cause repeated switching. A separate opening and closing threshold could reduce that behaviour.

The uploaded report describes a prototype. There are no standalone MATLAB or Arduino files or recorded test results in the repository.

[Explore the standalone Arduino distance meter](https://github.com/vaishnavikm12/arduino-ultrasonic-distance-meter)

---

[Explore my other projects](https://github.com/vaishnavikm12/vaishnavikm12#readme)
