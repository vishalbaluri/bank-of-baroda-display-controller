# Bank of Baroda Display Controller

Android application developed in Java for controlling and managing Bank of Baroda display boards through an ESP32-based controller over Wi-Fi.

---

## Overview

Bank of Baroda Display Controller provides an easy-to-use interface for updating display content, monitoring device connectivity, configuring Wi-Fi settings, and communicating with an ESP32 display controller in real time.

The application is designed to simplify the management of display boards used in banking environments.

---

## Features

### Authentication

* Secure login screen
* Authorized access to display controls

### Display Content Management

* Supports up to 17 display text fields
* Real-time display updates
* Clear all display data instantly
* Automatic content saving and restoration

### Device Connectivity Monitoring

* Detects connection status with ESP32 device
* Live network status monitoring
* Quick access to Android Wi-Fi settings

### Wi-Fi Configuration

* Configure ESP32 SSID
* Update ESP32 password
* Send configuration updates directly to the device

### Test Mode

* Built-in test pattern functionality
* Verify display operation before deployment

### Local Data Storage

* Uses SharedPreferences
* Automatically restores previously entered data

### Network Communication

* HTTP communication using OkHttp
* Fast and reliable data transfer between Android device and ESP32

---

## Technology Stack

### Frontend

* Android XML Layouts
* Material Design Components

### Backend Logic

* Java

### Networking

* OkHttp

### Local Storage

* SharedPreferences

### Device Communication

* ESP32 Wi-Fi Controller

---

## Project Structure

```text
app/
├── src/main/java
│   ├── LoginActivity.java
│   └── MainActivity.java
├── src/main/res
│   ├── layout
│   ├── drawable
│   └── values
├── AndroidManifest.xml
└── build.gradle.kts
```

---

## Requirements

* Android Studio
* Android SDK 24+
* Java 8 or higher
* ESP32 Device
* Wi-Fi Connection

---

## Installation

### Clone Repository

```bash
git clone <repository-url>
```

### Open Project

1. Open Android Studio
2. Select **Open Existing Project**
3. Choose the project folder

### Build Project

```bash
./gradlew build
```

### Run Application

1. Connect an Android device or emulator
2. Click **Run** in Android Studio

---

## Usage

### Step 1

Launch the application and log in.

### Step 2

Connect your Android device to the ESP32 Wi-Fi network.

### Step 3

Verify the device connection status on the dashboard.

### Step 4

Enter display content in the available text fields.

### Step 5

Click **Send** to transmit data to the display board.

### Step 6

Use **Test Pattern** to verify display functionality.

### Step 7

Open **Settings** to update ESP32 Wi-Fi credentials if required.

### Step 8

Use **Clear** to remove all entered data.

---

## Permissions Used

* INTERNET
* ACCESS_NETWORK_STATE
* ACCESS_WIFI_STATE

---

## Key Functionalities

* Real-time display content transmission
* ESP32 connectivity monitoring
* Wi-Fi settings management
* Automatic local data persistence
* Test pattern generation
* User authentication

---

## Future Enhancements

* Multiple display board support
* Cloud synchronization
* Remote management dashboard
* Scheduled content updates
* Display templates and presets
* User role management

---

## Author

Developed for Bank of Baroda Display Management System.
