# Multi-Sensor Detection System with MQ-5 Gas Sensor

## Overview

The **Multi-Sensor Detection System** is a smart safety unit designed for factory and industrial environments. It uses a combination of sensors to detect fire, gas leaks (specifically using the MQ-5 sensor), and smoke. Upon detection of any hazard, the system triggers safety alarms to warn personnel and help prevent accidents.

This system features real-time monitoring and can be extended to automatically trigger other responses, such as shutting down machinery or activating ventilation.

## Features

* **Fire Detection**: Basic fire detection using a thermal sensor or flame detector (can be added separately).
* **Gas Leak Detection**: Utilizes the **MQ-5 Gas Sensor** to detect methane, LPG, and CO.
* **Smoke Detection**: Smoke detection can be done using a separate smoke sensor (e.g., MQ-2 or similar).
* **Alarm Triggering**: When a hazard is detected, the system activates alarms such as a buzzer or siren.
* **Real-time Monitoring**: Continuous sensor monitoring with real-time status updates on an LCD or OLED screen.

## Components

* **MQ-5 Gas Sensor** (for detecting methane, LPG, CO)
* **Flame Sensor** (for fire detection, optional)
* **Smoke Sensor** (e.g., MQ-2, optional)
* **Buzzer/Siren** (for alarm)
* **Microcontroller** (e.g., Arduino, ESP32, Raspberry Pi)
* **LCD/OLED Display** (optional, for monitoring sensor status)
* **Relay Module** (optional, for controlling external systems)

## Installation

### Prerequisites

* Microcontroller (e.g., Arduino, ESP32, or Raspberry Pi)
* **MQ-5 Gas Sensor** (for detecting gases)
* **Smoke Sensor** (e.g., MQ-2 or others)
* **Flame Sensor** (optional, for fire detection)
* **Buzzer/Siren** (to alert users)
* **Relay** (optional, for external actions)
* **LCD/OLED Display** (for monitoring)

### Wiring and Assembly

1. **MQ-5 Gas Sensor**:

   * Connect the **VCC** pin to the **5V** pin of your microcontroller.
   * Connect the **GND** pin to **GND**.
   * Connect the **A0** pin (analog output) to an analog input pin on your microcontroller (e.g., **A0** on Arduino).

2. **Flame Sensor** (Optional):

   * Connect the **VCC** to **5V** and **GND** to **GND**.
   * Connect the **D0** (digital output) pin to a digital input pin on the microcontroller (e.g., **D2** on Arduino).

3. **Smoke Sensor** (Optional):

   * Connect **VCC** to **5V** and **GND** to **GND**.
   * Connect the **DO** (digital output) or **AO** (analog output) pin to the appropriate input pin on the microcontroller.

4. **Buzzer/Siren**:

   * Connect the **positive** terminal of the buzzer to a digital pin on your microcontroller (e.g., **D8** on Arduino).
   * Connect the **negative** terminal to **GND**.

5. **LCD/OLED Display** (Optional):

   * Connect the display to your microcontroller as per the display's wiring instructions (I2C or SPI).

### Power Supply

Ensure the system is powered using a suitable voltage for your microcontroller and sensors. For Arduino, this would typically be **5V**.

## Code Overview

Here’s a basic code example using the **MQ-5** gas sensor for detecting gas leaks, along with fire and smoke sensors (optional). The code triggers an alarm when any of the sensors detect hazardous levels.

### Sample Code for Arduino

```cpp
#include <MQ5.h>  // Include the MQ5 sensor library (if available)
#include <LiquidCrystal_I2C.h>

#define GAS_SENSOR_PIN A0  // MQ-5 Gas Sensor connected to analog pin A0
#define SMOKE_SENSOR_PIN A1  // Smoke Sensor (if used)
#define FLAME_SENSOR_PIN 2  // Flame Sensor connected to digital pin 2
#define BUZZER_PIN 8  // Buzzer connected to pin 8

LiquidCrystal_I2C lcd(0x27, 16, 2);  // Initialize the LCD

// Setup
void setup() {
    pinMode(BUZZER_PIN, OUTPUT);  // Set the buzzer pin as output
    pinMode(FLAME_SENSOR_PIN, INPUT);  // Set flame sensor pin as input
    pinMode(SMOKE_SENSOR_PIN, INPUT);  // Set smoke sensor pin as input

    lcd.begin(16, 2);  // Initialize LCD
    lcd.print("System Ready");
    delay(2000);  // Display "System Ready" for 2 seconds
}

void loop() {
    int gasLevel = analogRead(GAS_SENSOR_PIN);  // Read gas sensor value
    int flameDetected = digitalRead(FLAME_SENSOR_PIN);  // Read flame sensor value
    int smokeDetected = analogRead(SMOKE_SENSOR_PIN);  // Read smoke sensor value

    // Check if gas level exceeds threshold (for example, > 300)
    if (gasLevel > 300) {
        triggerAlarm("Gas Leak Detected!");
    }

    // Check if flame is detected
    if (flameDetected == HIGH) {
        triggerAlarm("Fire Detected!");
    }

    // Check if smoke level exceeds threshold (for example, > 600)
    if (smokeDetected > 600) {
        triggerAlarm("Smoke Detected!");
    }

    delay(500);  // Wait for half a second before checking again
}

// Trigger the alarm and display the alert message
void triggerAlarm(String message) {
    digitalWrite(BUZZER_PIN, HIGH);  // Turn on the buzzer
    lcd.clear();
    lcd.print(message);  // Display alert on the LCD
    delay(5000);  // Wait for 5 seconds
    digitalWrite(BUZZER_PIN, LOW);  // Turn off the buzzer
}
```

### How It Works:

1. **Gas Detection**: The MQ-5 sensor is used to detect gases like methane, LPG, and carbon monoxide (CO). It sends an analog signal to the microcontroller, and if the reading exceeds a predefined threshold, the alarm is triggered.

2. **Fire Detection**: The flame sensor detects the presence of flames and triggers the alarm when fire is detected.

3. **Smoke Detection**: An optional smoke sensor (e.g., MQ-2) can be used to detect smoke. When smoke levels exceed the threshold, the alarm is triggered.

4. **Alarm**: If any sensor detects a dangerous condition, the buzzer is activated, and a warning message is shown on the LCD display.

## Setup Instructions

1. Clone the repository to your local machine:

   ```bash
   git clone https://github.com/yourusername/multi-sensor-safety-system.git
   ```

2. Install the necessary libraries:

   * `MQ5` for the gas sensor (you might need to install an MQ sensor library or use custom calibration).
   * `LiquidCrystal_I2C` for the display.

3. Upload the code to your microcontroller.

4. Connect the sensors and alarms as per the wiring instructions above.

## Usage

* **Monitoring**: Keep the system running in your factory or industrial area to monitor for fire, gas, and smoke hazards.
* **Testing**: Simulate gas leaks, fire, and smoke to ensure the system triggers the alarm properly.
* **Maintenance**: Check sensor calibration regularly and replace sensors as needed.

## Contributing

Feel free to fork the repository and contribute to this project. For bug reports or feature requests, open an issue on GitHub.

---

This updated version uses only the **MQ-5 Gas Sensor** while maintaining the overall fire and smoke detection capabilities. The example code and setup instructions should help you build the system with the available components.
