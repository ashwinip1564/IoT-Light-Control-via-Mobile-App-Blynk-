# IoT Light Control via Mobile App

## Description
This project is an IoT-based light control system that allows users to control a light (LED/bulb) remotely using a mobile application. The system uses an ESP8266 NodeMCU connected to a relay module, which switches the light ON or OFF based on commands received from the mobile app.

The ESP8266 connects to Wi-Fi and communicates with the mobile application through an IoT platform. When the user presses a button in the app, a signal is sent over the internet to the microcontroller, which then controls the relay to turn the light ON or OFF.

This project demonstrates the concept of home automation and remote device control using IoT. It is simple, cost-effective, and can be expanded to control multiple appliances in smart home systems.

## Components Used
- ESP8266 NodeMCU
- Relay Module
- LED + 220ohm resistor
- WiFi Router

## Working
User sends ON/OFF command from Blynk app.
ESP8266 receives signal and controls the relay.

## Output
Light is controlled remotely using mobile app.

## Project Video
[Click here to watch](https://drive.google.com/file/d/1yy9v3trXW8l6vAyKGiXem50qESFviIzC/view?usp=drivesdk)
