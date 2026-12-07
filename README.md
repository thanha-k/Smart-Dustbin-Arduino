# Smart Dustbin using Arduino

An automatic smart dustbin that detects nearby objects using an ultrasonic sensor and opens its lid using a servo motor.
## Picture of the working model
![Smart Dustbin](Dustbin%20pic.jpeg)

## Components Used
- Arduino
- Ultrasonic Sensor (HC-SR04)
- Servo Motor
- Connecting wires
- Dustbin

## Working
1. The ultrasonic sensor measures the distance of an object.
2. If an object is detected within 20 cm, the servo motor opens the lid.
3. If no object is detected within the set distance, the lid closes automatically.

## Code
The Arduino source code is available in `smart_dustbin.ino`.

## Project Status
Basic automatic lid-opening and closing functionality.
