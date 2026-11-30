# S10 Max Smartwatch Companion App

A custom Android companion application built using an **AI-assisted development workflow (Claude Code)** and **Android Studio** to replace limited stock smartwatch software with custom reverse-engineered features.

## Key Features
- **Reverse-Engineered BLE GATT Communication:** Captured and decoded Bluetooth HCI snoop logs to implement custom GATT write/notify commands.
- **Native Live Clock Dial Uploader:** Exports and installs custom watch faces without freezing native watch clock hands.
- **DIY Watch Face Studio:** Built-in 240×296 image cropper, 14+ presets, custom bezel styles, and digit color customization.
- **Automated Weather & Time Sync:** Integrated Open-Meteo API for hourly weather packet sync and configurable 12h/24h time synchronization.

## Tech Stack
- **Platform:** Android (Java/Kotlin, Android Studio)
- **Protocols:** Bluetooth Low Energy (BLE), GATT, HCI Packet Analysis
- **AI Workflow:** Built and debugged iteratively using Claude Code
