
<div align="center">

<img src="https://p14-smart-monitor.github.io/icon-512.png" width="150" alt="P14 Logo">

# P14 Smart Air and Noise Monitoring

### Smart Technology for a Sustainable Future

**Istanbul Okan University**

Engineering Design Project | Group 25 | 2026

[![Live Application](https://img.shields.io/badge/Live_Application-Open-0284c7?style=for-the-badge)](https://p14-smart-monitor.github.io/)

![Arduino](https://img.shields.io/badge/Arduino-Uno-00979D?style=flat-square)
![ESP8266](https://img.shields.io/badge/WiFi-ESP8266-blue?style=flat-square)
![Python](https://img.shields.io/badge/Python-3-yellow?style=flat-square)
![ThingSpeak](https://img.shields.io/badge/Cloud-ThingSpeak-red?style=flat-square)
![PWA](https://img.shields.io/badge/Mobile-PWA-purple?style=flat-square)

</div>

---

## About Our Project

P14 Smart Air and Noise Monitoring is a multidisciplinary engineering project developed at Istanbul Okan University.

The project combines embedded systems, environmental sensors, wireless communication, cloud computing and mobile application technologies to provide an accessible environmental monitoring prototype.

## Key Features

- Air sensor monitoring using MQ-135
- Sound event detection using LM393
- Arduino Uno based sensor processing
- OLED display for local monitoring
- Green, yellow and red LED indicators
- Audible air sensor threshold alerts
- ESP8266 wireless communication
- ThingSpeak cloud integration
- Interactive data visualization
- Mobile-friendly Progressive Web Application
- Android and iOS compatibility
- Historical measurement monitoring

## System Architecture

```mermaid
flowchart TD
    A[MQ-135 Air Sensor] --> C[Arduino Uno]
    B[LM393 Sound Sensor] --> C
    C --> D[OLED Display]
    C --> E[LED Indicators]
    C --> F[Buzzer]
    C --> G[Python Serial Bridge]
    G --> H[ESP8266 Wi-Fi Module]
    H --> I[ThingSpeak Cloud]
    I --> J[P14 Web and Mobile Application]
```

## Alert Mechanism

| Level | Status | Indicator |
|---|---|---|
| 0 | Normal | Green LED |
| 1 | Sound Detected | Yellow LED |
| 2 | Air Sensor Alert | Red LED and Buzzer |

## Technologies

| Category | Technology |
|---|---|
| Microcontroller | Arduino Uno |
| Air Sensor | MQ-135 |
| Sound Sensor | LM393 |
| Wireless Communication | ESP8266 |
| Data Processing | C++ and Python |
| Cloud Platform | ThingSpeak |
| Web Development | HTML5, CSS3, JavaScript |
| Mobile Application | Progressive Web App |
| Hosting | GitHub Pages |

## Sustainable Development Goals

The project is aligned with the following United Nations Sustainable Development Goals:

- SDG 3 - Good Health and Well-being
- SDG 11 - Sustainable Cities and Communities
- SDG 13 - Climate Action

## Live Application

Access our mobile-friendly monitoring application:

https://p14-smart-monitor.github.io/

Authorized users can connect to the private ThingSpeak channel using their read credentials.

## Project Repository

[Application Source Code and Documentation](https://github.com/p14-smart-monitor/p14-smart-monitor.github.io)

## Current Implementation and Limitations

The current prototype uses a computer-based Python serial bridge for cloud communication.

MQ-135 measurements are raw ADC values with experimental thresholds, not calibrated pollutant concentrations.

Sound measurements represent detected events rather than calibrated decibel levels.

The prototype is intended for educational and engineering research purposes.

## Our Team

P14 - Group 25

A multidisciplinary engineering team combining knowledge from computer engineering, software engineering, industrial engineering, automotive engineering and mechatronics engineering.

---

<div align="center">

**P14 Smart Air and Noise Monitoring**

Istanbul Okan University - 2026

Engineering for a Smarter and More Sustainable Future

</div>
