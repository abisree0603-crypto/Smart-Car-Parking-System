# System Workflow

## Overview

The Smart Car Parking System combines RFID identification, sensor-based vehicle detection, automated gate control and IoT connectivity.

## Working Sequence

1. The system starts and initializes the Arduino, ESP32 and connected hardware.
2. An RFID card is presented to the MFRC522 reader.
3. The Arduino reads and processes the RFID information.
4. Reservation-related information is exchanged using serial communication.
5. The ultrasonic sensor measures the distance to detect vehicle presence.
6. The IR sensor monitors the parking-slot condition.
7. Based on the control logic, the servo motor operates the parking gate.
8. The LCD displays relevant system information.
9. The ESP32 communicates parking-related information to the Firebase-connected web interface.

## Communication Flow

- RFID reader → Arduino: RFID card information.
- Sensors → Arduino: Vehicle and slot detection inputs.
- Arduino → Servo motor: Gate control signal.
- Arduino → LCD: Display information.
- Arduino ↔ ESP32: Serial communication.
- ESP32 ↔ Firebase: IoT data communication.
- Web interface ↔ Firebase: Parking-related information.

## System Objective

To provide a connected parking solution that combines hardware automation with web-based monitoring and reservation-related communication.
