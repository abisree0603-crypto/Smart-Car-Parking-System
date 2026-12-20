# Hardware Components

The following hardware components are used in the Smart Car Parking System.

| S.No. | Component | Purpose |
|---|---|---|
| 1 | Arduino Board | Main controller for hardware operations |
| 2 | ESP32 | Wi-Fi communication and web connectivity |
| 3 | MFRC522 RFID Reader | Reads RFID cards for vehicle identification |
| 4 | RFID Card | Used for identification and reservation |
| 5 | Ultrasonic Sensor | Detects vehicle presence using distance measurement |
| 6 | IR Sensor | Detects parking-slot conditions |
| 7 | Servo Motor | Controls the parking entrance gate |
| 8 | LCD Display | Displays system information |
| 9 | LEDs | Provides visual status indication |
| 10 | A2/A1 Converter | Supports serial communication between Arduino and ESP32 |

## Component Roles

### Arduino
Acts as the primary hardware controller and processes inputs from the RFID reader and sensors.

### ESP32
Handles communication between the hardware system and the web interface.

### MFRC522 RFID Reader
Reads RFID card information for vehicle identification and reservation handling.

### Ultrasonic Sensor
Measures distance to help detect the presence of a vehicle.

### IR Sensor
Helps detect the parking-slot condition.

### Servo Motor
Operates the parking gate based on the system's control logic.

### LCD Display
Displays relevant parking and system information.
