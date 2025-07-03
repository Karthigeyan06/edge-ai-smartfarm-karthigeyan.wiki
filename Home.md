# Project Overview

## Project Title
Smart Farming IoT System

## Team Member
- Karthigeyan06

## Objective
To monitor soil moisture and temperature using sensors, send data to a Node-RED dashboard using MQTT, and trigger a water pump when needed.

## Tools
- STM32 Microcontroller
- ESP32 WiFi Module
- DHT11 Sensor, Soil Moisture Sensor
- Node-RED, MQTT, Python

## Architecture
Sensor → STM32 → ESP32 (UART) → MQTT → Node-RED UI

## Changes Since Proposal
- DHT11 replaced with BMP180
- UART communication tested between STM32 and ESP32
- MQTT successfully sending data to dashboard
