# Firmware Documentation

## Overview

The Smart Car Parking System uses Arduino and ESP32 for hardware control and IoT communication.

## Arduino Firmware

The Arduino acts as the main hardware controller.

Its responsibilities include:

- Reading RFID cards through the MFRC522 module.
- Processing vehicle identification and reservation inputs.
- Reading ultrasonic sensor data.
- Monitoring the IR sensor.
- Controlling the servo motor for gate operation.
- Updating the LCD display.
- Controlling LED indicators.
- Communicating with the ESP32 through serial communication.

## ESP32 Firmware

The ESP32 handles the IoT communication part of the project.

Its responsibilities include:

- Establishing Wi-Fi connectivity.
- Communicating with the Arduino.
- Supporting communication with the Firebase-connected web interface.
- Handling parking-related information exchanged with the web application.

## Serial Communication

| Parameter | Configuration |
|---|---|
| Communication | UART |
| Baud Rate | 9600 |
| Reservation Command | `RES:1` |

The `RES:1` command is used for reservation-related communication.

## Firmware Development

The firmware is developed using the Arduino development environment.

The Arduino and ESP32 programs work together to coordinate hardware operations and web connectivity.

## Source Code

Firmware source files will be added to this folder.
