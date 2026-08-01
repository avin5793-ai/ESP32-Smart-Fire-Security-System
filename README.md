# ESP32 Smart Fire Security System

## Overview
This project is a smart fire and security monitoring system built using an ESP32 microcontroller and simulated in Wokwi.

## Features
- 🌡️ Monitors temperature using DHT22
- 💧 Displays humidity
- 🚨 Turns ON LED and buzzer when temperature exceeds 30°C
- 🚶 Detects motion using a PIR sensor
- 📟 Prints live sensor data to the Serial Monitor

## Components Used
- ESP32
- DHT22 Temperature & Humidity Sensor
- PIR Motion Sensor
- LED
- Buzzer

## Pin Connections

| Component | ESP32 Pin |
|-----------|-----------|
| DHT22 Data | GPIO 15 |
| LED | GPIO 2 |
| Buzzer | GPIO 4 |
| PIR Sensor | GPIO 5 |

## Working
- Reads temperature and humidity every 2 seconds.
- If temperature > 30°C:
  - LED turns ON
  - Buzzer turns ON
- Detects motion using the PIR sensor and displays the status on the Serial Monitor.

## Simulation
Developed using Wokwi Simulator.

## Author
**Avinash**
