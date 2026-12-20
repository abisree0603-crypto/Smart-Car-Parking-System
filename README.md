# Smart Car Parking System

**An IoT-based smart parking system integrating RFID authentication, vehicle detection, automated gate control and real-time parking information through a web interface.**

**Project Status:** Completed

---

## 1. Project Overview

The Smart Car Parking System is an IoT-based project designed to simplify vehicle parking management through automated identification, parking slot detection and remote monitoring.

The system combines Arduino and ESP32 to coordinate hardware operations and communication with a web-based interface. RFID technology is used for vehicle identification and reservation handling, while sensors monitor parking slot availability.

The system also incorporates automated gate control and a real-time parking information interface to improve parking management.

---

## 2. Key Features

- RFID-based vehicle identification.
- Parking reservation handling.
- Ultrasonic sensor-based vehicle detection.
- IR sensor-based parking slot detection.
- Automatic gate control using a servo motor.
- LCD display for parking information.
- ESP32-based communication.
- Firebase-connected web interface.
- Real-time parking status updates.

---

## 3. System Architecture

The system uses Arduino for hardware operations and ESP32 for communication with the web application.

### Working Process

1. The RFID reader detects and reads the RFID card.
2. The Arduino processes the RFID information.
3. Reservation information is communicated between the hardware and web interface.
4. The ultrasonic and IR sensors monitor vehicle and parking slot conditions.
5. The servo motor controls the parking gate.
6. The LCD displays relevant parking information.
7. The ESP32 communicates parking information to the web application through the configured connection.

---

## 4. Hardware Components

| Component | Purpose |
|---|---|
| Arduino Board | Main hardware control |
| ESP32 | Communication with the web application |
| MFRC522 RFID Module | RFID card identification |
| RFID Card | User or vehicle identification |
| Ultrasonic Sensor | Vehicle detection |
| IR Sensor | Parking slot detection |
| Servo Motor | Automated gate control |
| LCD Display | Displays parking information |
| LEDs | Visual status indication |

---

## 5. Hardware Pin Connections

### RFID – MFRC522

| RFID Pin | Arduino Pin |
|---|---|
| SDA | D10 |
| SCK | D13 |
| MOSI | D11 |
| MISO | D12 |
| RST | D9 |

### Ultrasonic Sensor

| Sensor Pin | Arduino Pin |
|---|---|
| TRIG | D7 |
| ECHO | D8 |

### Other Components

| Component | Arduino Pin |
|---|---|
| IR Sensor | D2 |
| Servo Motor | D6 |
| LED 1 | D4 |
| LED 2 | D5 |
| LED 3 | A0 |

**LCD I2C Address:** `0x3E`

---

## 6. Communication

Arduino and ESP32 communicate through serial communication.

| Parameter | Configuration |
|---|---|
| Communication | UART Serial |
| Baud Rate | 9600 |
| Interface | Arduino–ESP32 |
| Level Conversion | A2/A1 converter |

The ESP32 handles communication between the hardware system and the web application.

---

## 7. RFID Reservation Logic

RFID-based reservation handling is an important part of the system.

The reservation status is communicated through the serial command:

`RES:1`

This allows the system to coordinate reservation information with the hardware control logic.

The RFID-based reservation workflow is retained alongside sensor-based parking detection.

---

## 8. Web Interface and Firebase

The web interface provides access to parking information and reservation-related updates.

Firebase is used as the backend for communicating parking information between the hardware and the website.

The interface supports the display and management of parking-related information.

---

## 9. Technologies Used

| Category | Technology |
|---|---|
| Microcontroller | Arduino |
| Wireless Controller | ESP32 |
| Programming Language | C/C++ |
| Embedded Development | Arduino IDE |
| RFID | MFRC522 |
| Sensors | Ultrasonic and IR |
| Communication | UART Serial |
| Backend | Firebase |
| Interface | Web Application |

---

## 10. Project Outcomes

The project demonstrates the integration of embedded systems, RFID technology, sensors and IoT communication for smart parking management.

Key outcomes include:

- Automated vehicle identification.
- RFID-based reservation handling.
- Sensor-based parking detection.
- Automatic gate operation.
- Communication between Arduino and ESP32.
- Web-based parking information management.

---

## 11. Future Scope

- Integration of additional parking slots.
- Improved vehicle identification and access control.
- Enhanced mobile-friendly dashboard.
- Parking analytics and usage reports.
- Notification support for reservation updates.

---

## 12. Project Status

**Smart Car Parking System – Completed**

An integrated hardware and IoT-based parking management project combining RFID identification, sensor-based detection, automated gate control and web-based monitoring.

---

*Smart Parking. Smarter Management.*
