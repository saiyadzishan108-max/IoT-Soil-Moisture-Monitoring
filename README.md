IoT-Based Soil Moisture Monitoring System

Project Overview

The IoT-Based Soil Moisture Monitoring System is an ESP32-based project designed to monitor soil moisture levels and display the results on a Node-RED dashboard.

The system helps identify whether the soil needs watering by checking the moisture level and displaying the status.

Project Objectives

- To monitor soil moisture levels.
- To display moisture readings on a dashboard.
- To identify when watering is required.
- To understand IoT communication using ESP32 and Node-RED.

Components Used

1. ESP32
2. Soil Moisture Sensor
3. Wokwi Simulator
4. Node-RED Dashboard

Working Principle

The soil moisture sensor provides readings to the ESP32. The ESP32 processes the readings and sends the data to the Node-RED dashboard.

The dashboard displays the moisture percentage and soil condition.

The threshold is set at 30%.

- Below 30%: Water Needed.
- 30% or above: Soil Moist.

Software Used

- Wokwi
- Arduino IDE
- Node-RED
- GitHub

Simulation

The project was designed and tested using the Wokwi simulator.

Wokwi Project Link:
https://wokwi.com/projects/484488815356430337

Results

The simulation demonstrates soil moisture monitoring and displays the soil condition on the Node-RED dashboard for different moisture values.

Test values:

- 25% – Water Needed
- 45% – Soil Moist
- 75% – Soil Moist

Author

Saiyad Zishan Tahirali

Project Type

IoT-Based Monitoring System
