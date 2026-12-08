# CareLink – IoT-Based Smart Hospital Ward Monitoring and Control System

## 1. Project Overview

### 1.1 Introduction

CareLink is an IoT-enabled smart hospital ward system designed to help patients request assistance and allow nursing staff to monitor patient calls and control selected ward appliances remotely.

The system uses the LPC2129 ARM7 microcontroller as the main controller to handle local inputs, output devices, and LCD operations. An ESP8266 ESP-01 Wi-Fi module provides wireless connectivity to Arduino IoT Cloud.

The system combines local hardware control with cloud-based monitoring. Patients can press a physical call button to request assistance, while nursing staff can use the cloud dashboard to monitor patient calls and control the bed light, fan, night lamp, and nurse-call output.

### 1.2 Purpose of the Project

The main objectives of CareLink are:

- Provide patients with a simple physical button to request nursing assistance.
- Allow nursing staff to monitor patient-call status through a cloud dashboard.
- Enable remote control of selected ward appliances.
- Display appliance states locally on a 16×2 LCD.
- Integrate embedded hardware control with Wi-Fi connectivity.

## 2. Proposed System

### 2.1 Problem Statement

In a conventional hospital ward, patients may need to call a nurse manually or rely on a basic wired calling arrangement. Nursing staff may also need to visit the patient's bedside to operate appliances such as lights and fans.

These approaches can be inconvenient and may not provide a centralized view of patient-call status and appliance conditions.

CareLink addresses these limitations by providing a bedside call button, local status display, and cloud-connected appliance controls.

### 2.2 Existing System

A conventional hospital ward may use manual switches and basic wired nurse-call facilities.

**Limitations of the Existing System:**

- Patients may have limited ways to request assistance.
- Appliance operation may require manual interaction at the bedside.
- Patient-call indication may not be available on a cloud dashboard.
- Remote monitoring and control may be limited.
- Appliance status may not be displayed in one centralized location.

### 2.3 Proposed Solution

The proposed system uses the LPC2129 microcontroller as the main controller and the ESP8266 ESP-01 module for Wi-Fi communication.

The system operates as follows:

1. The patient presses a push button connected to the LPC2129.
2. The LPC2129 detects the button press and activates the local nurse-call output.
3. The LPC2129 sends the patient-call status to the ESP8266 through UART communication.
4. The ESP8266 updates the `callButtonPressed` variable in Arduino IoT Cloud.
5. Nursing staff monitor the patient-call indication through the cloud dashboard.
6. Dashboard controls send appliance commands from the ESP8266 to the LPC2129 through UART.
7. The LPC2129 controls the corresponding output pins and updates the LCD.

### 2.4 System Architecture

The system is divided into two main sections:

**1. Local Control Section**
- LPC2129 ARM7 microcontroller
- Patient push button
- 16×2 LCD
- Relay module
- Connected appliances

**2. IoT Communication Section**
- ESP8266 ESP-01 Wi-Fi module
- Wi-Fi network
- Arduino IoT Cloud
- Nurse dashboard

The LPC2129 handles real-time local input and output operations, while the ESP8266 acts as a communication bridge between the controller and the cloud.

## 3. Key Features

### 3.1 Main Functionalities

- Patient nurse-call button.
- Local nurse-call output activation.
- Remote bed-light control.
- Remote fan control.
- Remote night-lamp control.
- Nurse-call output control through the dashboard.
- Local appliance-status display on a 16×2 LCD.
- Cloud-based patient-call indication.

### 3.2 Special Features

- Combines local embedded control with IoT connectivity.
- Uses a dedicated microcontroller for ward-device control.
- Provides a physical patient-call button.
- Supports remote appliance operation through a cloud dashboard.
- Uses UART communication between the LPC2129 and ESP8266.

### 3.3 Automation and Monitoring Capabilities

- Detects the patient push-button state.
- Sends patient-call status to Arduino IoT Cloud.
- Allows nursing staff to monitor the call indication through the dashboard.
- Receives dashboard commands for connected appliances.
- Displays appliance states on the local LCD.


## 4. Hardware and Software Requirements

### 4.1 Hardware Requirements

| Component | Purpose |
|---|---|
| LPC2129 ARM7 Development Board | Main controller |
| ESP8266 ESP-01 | Wi-Fi and cloud connectivity |
| 16×2 LCD | Local status display |
| 4-Channel Relay Module | Switching ward appliances |
| Push Button | Patient nurse-call input |
| LEDs (During Testing) | Visual testing of output GPIOs |
| Regulated 3.3 V Supply | ESP-01 power supply |
| Connecting Wires | Hardware interconnections |
| USB-to-UART Converter | Standalone UART-terminal testing from a PC |

### 4.2 Software Requirements

| Software / Platform | Purpose |
|---|---|
| Keil µVision | Writing and compiling LPC2129 Embedded C firmware |
| Flash Magic | Programming the LPC2129 |
| Arduino IDE | Writing and uploading the ESP8266 sketch |
| Arduino IoT Cloud | Cloud variables and dashboard |
| ESP8266 Arduino Core | ESP8266 board support in Arduino IDE |
| UART Terminal Software | Testing serial communication |
| Embedded C | LPC2129 firmware language |
| Arduino C/C++ | ESP8266 firmware language |

## 5. Hardware Configuration and Pin Connections

### 5.1 LPC2129 Pin Configuration

The following table represents the project pin assignments used in the firmware.

| LPC2129 Pin | Connected Component | Function |
|---|---|---|
| P0.0 / TXD0 | ESP8266 RX (GPIO3) | UART data from LPC2129 to ESP8266 |
| P0.1 / RXD0 | ESP8266 TX (GPIO1) | UART data from ESP8266 to LPC2129 |
| P0.8 | Bed-light output | Relay Channel 1 / Test LED |
| P0.9 | Fan output | Relay Channel 2 / Test LED |
| P0.10 | Night-lamp output | Relay Channel 3 / Test LED |
| P0.11 | Nurse-call output | Relay Channel 4 / Test LED |
| P0.12 | LCD RS | LCD Register Select |
| P0.13 | LCD E | LCD Enable |
| P0.14–P0.17 | LCD D4–D7 | LCD 4-bit data lines |
| P0.18 | Patient push button | Patient-call input |

### 5.2 LCD Pin Configuration

The LCD is connected in 4-bit mode.

| LCD Pin | LPC2129 Pin / Connection |
|---|---|
| RS | P0.12 |
| E | P0.13 |
| D4 | P0.14 |
| D5 | P0.15 |
| D6 | P0.16 |
| D7 | P0.17 |
| VSS | GND |
| VDD | Suitable LCD supply |
| VO | Contrast adjustment through potentiometer |

**Additional Connection:**

- Connect the LCD R/W pin to GND if the project uses write-only LCD operation.

### 5.3 UART Pin Configuration

UART communication is used between the LPC2129 and ESP8266 ESP-01.

| Signal | LPC2129 | ESP8266 ESP-01 |
|---|---|---|
| LPC-to-ESP Transmit | P0.0 / TXD0 | GPIO3 / RX |
| ESP-to-LPC Transmit | P0.1 / RXD0 | GPIO1 / TX |
| Ground | GND | GND |

**UART Configuration:**

- Baud Rate: 9600 bps
- Data Bits: 8
- Parity: None
- Stop Bits: 1
- Communication Format: 9600-8-N-1


## 6. Working Principle

### 6.1 System Initialization

When the system is powered ON:

1. The LPC2129 initializes its GPIO pins.
2. UART0 is initialized for serial communication.
3. The LCD is initialized in 4-bit mode.
4. Output pins are configured for the connected relay channels or test LEDs.
5. The patient push-button input is configured.
6. The ESP8266 starts its Wi-Fi connection and connects to Arduino IoT Cloud.

### 6.2 Patient Call Operation

1. The patient presses the physical push button.
2. The LPC2129 detects the button press.
3. The local nurse-call output is activated according to the firmware logic.
4. The LPC2129 sends `C1` followed by a newline character through UART0.
5. The ESP8266 receives the UART message.
6. The ESP8266 updates the cloud variable `callButtonPressed` to ON.
7. Nursing staff can monitor the patient-call indication through the dashboard.

**When the button is released:**

1. The LPC2129 detects the button release.
2. It sends `C0` followed by a newline character.
3. The ESP8266 receives the message.
4. The cloud variable `callButtonPressed` is updated to OFF.

### 6.3 Appliance Control Operation

1. Nursing staff operate an appliance switch on the Arduino IoT Cloud dashboard.
2. The ESP8266 detects the cloud-variable change through its callback.
3. The ESP8266 sends the corresponding command to the LPC2129 through UART.
4. The LPC2129 receives and parses the command.
5. The LPC2129 updates the corresponding GPIO output.
6. The LCD displays the appliance state.

### 6.4 UART Command Format

The LPC2129 firmware uses a device character followed by a state character.

| UART Command | Meaning |
|---|---|
| B1 | Bed light ON |
| B0 | Bed light OFF |
| F1 | Fan ON |
| F0 | Fan OFF |
| N1 | Night lamp ON |
| N0 | Night lamp OFF |
| R1 | Nurse-call output ON |
| R0 | Nurse-call output OFF |
| C1 | Patient button pressed |
| C0 | Patient button released |

**Communication Format:**

Each command is terminated by a newline character (`\n`).

Both the ESP8266 and LPC2129 must use the same UART baud rate and compatible logic levels.

## 7. Communication Protocols

### 7.1 UART (Universal Asynchronous Receiver/Transmitter)

UART is used for serial communication between the LPC2129 and ESP8266.

**Features:**

- Supports asynchronous serial communication.
- Does not require a separate clock line.
- Uses TX and RX signal lines.
- Both devices must use matching baud rates and frame settings.
- This project uses 9600 baud, 8 data bits, no parity, and 1 stop bit.

### 7.2 Wi-Fi Communication

The ESP8266 ESP-01 connects to a 2.4 GHz Wi-Fi network.

Wi-Fi provides the wireless network connection between the embedded hardware and Arduino IoT Cloud.

### 7.3 Arduino IoT Cloud Communication

Arduino IoT Cloud provides the cloud variables and dashboard used for remote monitoring and control.

The ESP8266 connects to the cloud and synchronizes the configured variables.

The application-level cloud communication is managed by the Arduino IoT Cloud library. The LPC2129 itself does not connect directly to Wi-Fi; it communicates with the ESP8266 through UART.

## 8. Applications

CareLink can be used in the following areas:

- Smart hospital wards.
- Patient assistance and nurse-call indication.
- Remote control of selected ward appliances.
- Embedded IoT monitoring demonstrations.
- Educational projects involving ARM7, UART, Wi-Fi, and cloud platforms.

## 9. Future Enhancements

The project can be extended with additional features to improve its functionality.

**Possible Enhancements:**

- Patient identification using RFID or another identification method.
- Multiple patient beds with separate call indications.
- Priority levels for emergency and routine calls.
- Mobile notifications for nursing staff.
- Call acknowledgement and reset from the dashboard.
- Event logging with timestamps.
- Temperature and humidity monitoring.
- Bed-occupancy monitoring.
- Battery backup and power-failure notification.
- Secure user roles for nurses and administrators.

**Note:** These are proposed future improvements and are not assumed to be part of the current implementation.

## 10. Conclusion

CareLink demonstrates an IoT-based smart hospital ward monitoring and control system using the LPC2129 ARM7 microcontroller and ESP8266 ESP-01 Wi-Fi module.

The LPC2129 manages the patient-call button, appliance outputs, and local LCD display, while the ESP8266 provides connectivity to Arduino IoT Cloud.

The project combines local hardware control, UART-based communication, and cloud dashboard monitoring. It provides a foundation that can be expanded with additional patient-monitoring features, notifications, and multi-bed support.

AUTHOR NAME:NARAYANAN E
V25CE9N5
