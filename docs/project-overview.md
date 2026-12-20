# Project Overview

## Project Name
Smart Car Parking System

## Introduction
The Smart Car Parking System is an IoT-based project designed to simplify vehicle parking through RFID-based identification, sensor-based vehicle detection, automated gate control and a web-connected interface.

The system combines Arduino and ESP32 to connect the hardware components with the web application.

## Objectives
- Reduce manual effort in parking management.
- Identify vehicles using RFID technology.
- Monitor parking conditions using sensors.
- Automate parking gate operation.
- Provide parking-related information through a web interface.

## System Architecture

The system consists of three major sections:

1. **Hardware Control:** Arduino handles the connected sensors, RFID reader, LCD and servo motor.
2. **IoT Communication:** ESP32 provides communication between the hardware and the web interface.
3. **Web Interface:** Firebase is used for backend connectivity and sharing parking-related information.

## Working Principle

1. The RFID reader detects the presented RFID card.
2. The Arduino processes the RFID input.
3. The reservation information is communicated through the serial connection.
4. Ultrasonic and IR sensors help monitor vehicle and parking-slot conditions.
5. The servo motor controls the parking gate.
6. The LCD displays relevant system information.
7. The ESP32 communicates with the web interface through Firebase.

## Project Status

Completed.
