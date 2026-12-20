# Hardware Connections

This document describes the pin connections used in the Smart Car Parking System.

## 1. RFID Reader (MFRC522)

| MFRC522 Pin | Arduino Pin |
|---|---|
| SDA / SS | D10 |
| SCK | D13 |
| MOSI | D11 |
| MISO | D12 |
| RST | D9 |

## 2. Ultrasonic Sensor

| Sensor Pin | Arduino Pin |
|---|---|
| TRIG | D7 |
| ECHO | D8 |

## 3. IR Sensor

| Sensor Pin | Arduino Pin |
|---|---|
| OUT | D2 |

The IR sensor uses an active-LOW output.

## 4. Servo Motor

| Servo Wire | Arduino Pin |
|---|---|
| Signal | D6 |

The servo is controlled using 0° and 90° positions.

## 5. LED Indicators

| LED | Arduino Pin |
|---|---|
| LED 1 | D4 |
| LED 2 | D5 |
| LED 3 | A0 |

## 6. LCD Display

| Parameter | Configuration |
|---|---|
| Interface | I2C |
| I2C Address | 0x3E |

## 7. Arduino–ESP32 Communication

| Parameter | Configuration |
|---|---|
| Communication | Serial (UART) |
| Baud Rate | 9600 |
| Interface | A2/A1 converter |

The Arduino and ESP32 exchange information through serial communication. The reservation command `RES:1` is used in the project communication.

**Note:** Verify voltage levels, common ground and the converter's wiring before powering the circuit. Do not connect 5 V signals directly to ESP32 GPIO pins.
