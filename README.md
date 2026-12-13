# Task A: PIR Motion Detection Security Alarm

**Wokwi Simulation:** https://wokwi.com/projects/482991658654919681

## Problem Statement
Continuous manual monitoring of a room or entry point is impractical, so an automated circuit is needed to detect movement. This task implements and tests a PIR motion detection system in Wokwi using an Arduino Uno and a PIR motion sensor to read movement as a digital signal.

## Components Used
| Sl. No. | Component | Quantity | Purpose |
| :---: | :--- | :---: | :--- |
| 1 | Arduino Uno | 1 | Reads the PIR sensor on digital pin 7 and prints the status to the Serial Monitor. |
| 2 | PIR Motion Sensor (`wokwi-pir-motion-sensor`) | 1 | Detects movement in front of it and drives its D (`OUT`) pin HIGH. |
| 3 | Jumper Wires | 3 | Connects `+` to `3.3V` (red), `D` to digital pin `7` (green), and `-` to `GND` (black). |
| 4 | Wokwi & Arduino IDE | Software | Simulates the circuit and compiles the Arduino sketch. |

## Implementation
Three jumper wires connect the PIR sensor to the Arduino Uno: `+` (`VCC`) goes to `3.3V`, `-` (`GND`) goes to `GND`, and `D` (`OUT`) goes to digital pin `7`. In `setup()`, `Serial.begin(9600)` opens the Serial Monitor at 9600 baud and `pinMode(7, INPUT)` sets pin `7` as an input. Inside `loop()`, `digitalRead(7)` reads the sensor pin and prints `1` or `0` to the Serial Monitor.

### Circuit Screenshot
![Circuit](screenshots/circuit.png)

### Arduino Code
![Code](screenshots/code.png)

## Results and Output
While the simulation runs idle in Wokwi, the Serial Monitor prints `0`. Triggering motion on the PIR sensor pulls `OUT` `HIGH` and changes the Serial Monitor output to `1`. Once the movement stops and the sensor's delay finishes, `OUT` drops back to `LOW` and prints `0`.

## Conclusion
Wiring `wokwi-pir-motion-sensor` directly to an Arduino Uno lets the board read movement as a `HIGH`/`LOW` signal on pin `7` and print it to the Serial Monitor. Testing in Wokwi confirmed the output switches to `1` during motion and returns to `0` when idle.

## Report
- [Task_A_Level2_Report.pdf](Task_A_Level2_Report.pdf)
