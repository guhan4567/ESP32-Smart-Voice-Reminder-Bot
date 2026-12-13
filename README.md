# ESP32-Smart-Voice-Reminder-Bot
ESP32-based Smart Voice Reminder Bot with RTC, OLED display, microphone monitoring, I2S audio playback and a Wi-Fi-based web dashboard.
# 🤖 ESP32 Smart Voice Reminder Bot

 Project Overview

The Smart Voice Reminder Bot is an IoT-based reminder system developed using the ESP32 microcontroller. It allows users to schedule reminders through a web-based dashboard and receive audio notifications at the scheduled time.

The system integrates an RTC module, OLED display, microphone, and I2S audio output to provide an interactive reminder experience.

 Features

- Wi-Fi-based web dashboard hosted by ESP32.
- Add, edit and delete reminders.
- Real-time date and time using DS3231 RTC.
- OLED display with animated robot eyes and digital clock.
- I2S-based WAV audio playback.
- Microphone sound-level monitoring.
- Persistent reminder storage using ESP32 Preferences.
- Wireless access point connectivity.

 Hardware Components

| Component | Purpose |
|---|---|
| ESP32 DevKit | Main controller |
| DS3231 RTC | Date and time tracking |
| OLED Display | Clock and robot eyes |
| INMP441 / microphone module | Sound monitoring |
| I2S-compatible amplifier | Audio output |
| Speaker | Voice reminder playback |

## Software Requirements

- Arduino IDE
- ESP32 Board Package
- Adafruit GFX Library
- Adafruit SSD1306 Library
- RTClib
- ESP32 I2S Driver
- SPIFFS
- WiFi and WebServer libraries

## Working Principle

1. ESP32 creates a Wi-Fi access point.
2. Users connect to the ESP32 network.
3. The web dashboard allows users to schedule reminders.
4. Reminder information is stored in ESP32 Preferences.
5. DS3231 RTC continuously tracks the current date and time.
6. When a scheduled reminder matches, the ESP32 plays the WAV audio through I2S.
7. OLED displays animated eyes and the current time.
8. Microphone readings are displayed on the web dashboard.

## Project Structure

```text
ESP32-Smart-Voice-Reminder-Bot/
│
├── src/
│   └── SmartReminderBot.ino
│
├── data/
│   └── reminder.wav
│
├── docs/
│   ├── circuit-diagram.png
│   └── project-working.jpg
│
├── README.md
├── LICENSE
└── .gitignore
```

## Setup Instructions

1. Install Arduino IDE.
2. Install the required ESP32 board package and libraries.
3. Connect the hardware according to the circuit diagram.
4. Configure the Wi-Fi access point credentials.
5. Upload the WAV audio file to SPIFFS.
6. Upload the ESP32 program.
7. Connect your phone or computer to the ESP32 Wi-Fi network.
8. Open the ESP32 IP address in a browser.

## Future Improvements

- Multiple voice reminder options.
- Voice command recognition.
- Mobile-friendly dashboard enhancements.
- Online time synchronization.
- Improved audio notification system.

## Developer

Developed as an Embedded Systems and IoT project.

**Technologies:** ESP32 | Embedded C++ | Arduino IDE | IoT | RTC | I2S | HTML | CSS | JavaScript

---

⭐ If you find this project useful, consider starring the repository!
