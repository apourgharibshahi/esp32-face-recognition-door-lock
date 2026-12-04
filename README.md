# esp32-face-recognition-door-lock
# Face Recognition Smart Door Lock (ESP32-CAM)

An embedded door lock that opens only when an authorized face is
recognized. Built with an ESP32-CAM and programmed in C++ (Arduino).

## Results
- Recognition accuracy: 90%
- Response time: about 4 seconds

## How it works
1. The ESP32-CAM captures an image of the person at the door.
2. Face recognition runs using ESP-WHO library .
3. If the face matches, a relay activates the 12V solenoid lock.
4. A green LED and buzzer signal success; a red LED is also on the board.

## Hardware
- ESP32-CAM
- Power supply-12V adapter + LM7805 regulator (5V for the microcontroller)
- Relay module
- 12V solenoid lock
- Red and green LEDs
- a buzzer

## Software
- Arduino IDE
- C++




## Setup
1. Install Arduino IDE and the ESP32 board package.
2. Install ESP-WHO library.
3. Open `[main file name].ino`, set your Wi-Fi and settings , upload.

