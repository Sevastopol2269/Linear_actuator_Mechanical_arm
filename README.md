# Gesture-Controlled Robotic Arm

A wired hand controller uses an MPU-6050 and a potentiometer to control two servos and two DC motor channels through an Arduino-compatible board.

**Patent status:** Patented. A reference link will be added when available.

![Original wiring diagram](docs/images/wiring-diagram.png)

![Project control flowchart](docs/images/control-flowchart.png)

*The flowchart is a conceptual overview, not a wiring diagram. Its smoothing step is not implemented in the current sketch, which uses threshold checks and waits 200 ms per loop.*

## Hardware

Reported hardware configuration:

- Arduino Uno R3, MPU-6050, and L298N dual motor driver.
- 300 RPM 12 V geared motor with a linear actuator; 150 RPM BO motor with a wheel for the base.
- MG996R elbow servo, MG90S gripper servo, and 470 kΩ potentiometer.
- PVC frame and jumper wires. The reported power setup uses an L7806 regulator for 6 V servo power and a 12 V, 2.33 A adapter; verify the current and thermal requirements of your actual components before using these ratings.

## Pin map

| Function | Arduino pin |
| --- | --- |
| Potentiometer wiper | A0 |
| Roll-controlled servo | D11 |
| Potentiometer-controlled servo | D10 |
| Motor A enable / direction | D9 / D8, D7 |
| Motor B enable / direction | D3 / D5, D4 |
| MPU-6050 | I2C (SDA, SCL) |

Use a motor driver rated for your motors. Power motors and servos from suitable external supplies, join their grounds to the controller ground, and do not power motors directly from Arduino pins. Check component voltage and current ratings before connecting power.

## Build and run

1. Install the Arduino IDE and the `MPU6050_light` library. `Wire` and `Servo` are included with the Arduino environment.
2. Open [`firmware/robotic_arm/robotic_arm.ino`](firmware/robotic_arm/robotic_arm.ino) and select the board and port for your hardware.
3. Upload the sketch. Keep the MPU-6050 still while startup calibration runs; the Serial Monitor uses **9600 baud**.
4. Test with the arm unloaded and keep clear of moving parts.

## Controls

- MPU-6050 roll above 30° or below -30° moves the D11 servo; the sketch uses a separate position below -45°.
- Pitch beyond ±30° drives motor channel B in opposite directions; near level, it stops.
- Yaw beyond ±30° drives motor channel A in opposite directions; near level, it stops.
- The potentiometer sets the D10 servo to 70° above an analog reading of 550 and 0° below it.

At exactly -45°, ±30°, or an analog reading of 550, the affected output keeps its previous value. These fixed thresholds are not safety limits; adjust the mechanism and control values for your build.

## Prototype

![Close-up of the robotic arm prototype](docs/images/prototype-closeup.png)

![Robotic arm prototype overview](docs/images/prototype-overview.png)

## Arduino IDE

The screenshots show the sketch in the Arduino IDE. The complete source is in [`firmware/robotic_arm/robotic_arm.ino`](firmware/robotic_arm/robotic_arm.ino).

![Arduino IDE showing initialization](docs/images/ide-initialization.png)

![Arduino IDE showing the control loop](docs/images/ide-control-loop.png)

## Repository layout

```text
firmware/robotic_arm/   Arduino sketch
docs/images/            Wiring diagram, flowchart, prototype, and IDE images
```
