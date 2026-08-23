# FDT-01 Mk01 — System Architecture

## 1. Purpose

The FDT-01 Mk01 is an experimental mobile robotics platform designed for learning and developing skills in electronics, embedded systems, programming, robotics, and autonomous systems.

The project follows an incremental development approach: each subsystem will be designed, implemented, tested, and documented before adding more complex capabilities.

## 2. High-Level Architecture

The rover is divided into the following main subsystems:

- Power System
- Processing and Control
- Motor Control
- Sensors
- Communication
- Mechanical System
- Safety System

## 3. Processing and Control

The main controller of the rover is an ESP32 microcontroller.

The ESP32 will be responsible for:

- Motor control
- Sensor acquisition
- Battery monitoring
- Wireless communication
- Telemetry
- Safety functions
- High-level rover logic

## 4. Power System

The power system will provide the required electrical power to the rover subsystems.

The preliminary architecture is:

Battery → Protection → Power Distribution → Loads

The loads include:

- Motor drivers and motors
- ESP32
- Sensors
- Communication devices
- Auxiliary electronics

Voltage and current requirements will be defined after the electrical characteristics of the selected components have been analyzed.

## 5. Motor Control

The ESP32 will not directly power the motors.

Motor drivers will act as the power interface between the ESP32 and the motors.

The preliminary control chain is:

ESP32 → Motor Driver → Motors

## 6. Sensors

Sensors will be introduced incrementally.

Possible sensors include:

- Distance sensors
- Inertial Measurement Unit (IMU)
- Wheel encoders
- Battery voltage and current monitoring
- Environmental sensors

## 7. Communication

The first communication interfaces will use the wireless capabilities of the ESP32.

Possible interfaces include:

- Wi-Fi
- Bluetooth
- Serial communication

Future versions may introduce additional communication systems.

## 8. Safety

Safety will be considered from the beginning of the project.

Possible protections include:

- Fuse protection
- Reverse-polarity protection
- Battery voltage monitoring
- Motor overcurrent protection
- Software failsafe
- Emergency stop

## 9. Development Strategy

The rover will be developed incrementally.

Each major feature should follow this process:

1. Define requirements.
2. Design the solution.
3. Select components.
4. Implement the feature.
5. Test and validate it.
6. Document the results.
7. Integrate the feature into the stable system.