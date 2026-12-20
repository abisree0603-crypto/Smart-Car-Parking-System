# Testing and Validation

## Overview

The Smart Car Parking System combines hardware components, RFID identification, vehicle detection, automated gate control and IoT communication.

This document provides a checklist of the major areas to be tested.

## Testing Areas

| S.No. | Component / Function | Validation |
|---|---|---|
| 1 | RFID Reader | Check whether RFID cards are detected correctly |
| 2 | Ultrasonic Sensor | Verify vehicle distance detection |
| 3 | IR Sensor | Verify parking-slot detection |
| 4 | Servo Motor | Check gate movement and positioning |
| 5 | LCD Display | Verify displayed system information |
| 6 | LED Indicators | Check visual status indication |
| 7 | Arduino–ESP32 Communication | Verify serial data exchange |
| 8 | Firebase Connectivity | Check backend communication |
| 9 | Web Interface | Verify parking-related information updates |
| 10 | Reservation Communication | Check handling of the `RES:1` command |

## Integration Testing

The complete system should be checked to verify that:

- RFID input is processed by the Arduino.
- Sensor readings are received correctly.
- Gate control responds to the programmed conditions.
- LCD information is updated.
- Arduino and ESP32 exchange serial information.
- Firebase and the web interface communicate correctly.

## Testing Results

Actual test observations and measured results should be recorded here after validation.

**Note:** This document describes the testing plan. It does not claim that every test has passed.
