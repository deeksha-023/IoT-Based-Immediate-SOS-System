# IoT-Based-Immediate-SOS-System
IoT-Based Immediate SOS System  An automated accident detection system using ESP32, MPU6050, and GPS. It detects high-impact collisions and instantly sends precise location coordinates via telegram to emergency services. Designed to reduce response times during the "Golden Hour" and save lives through real-time IoT alerts.

IoT-Based Immediate SOS System 
Overview
A smart safety solution designed to automate accident reporting. Using an MPU6050 sensor and GPS, the system detects high-impact collisions and instantly sends the victim's location to emergency contacts via telegram, ensuring medical aid arrives during the critical "Golden Hour."

Key Features
Auto-Detection: Uses accelerometer/gyroscope data to identify crashes.
Real-time Tracking: Fetches precise coordinates via Neo-6M GPS.
Instant Alerts: Sends telegram notifications with a Google Maps link.
Manual Override: Physical SOS button for non-impact emergencies.

Tech Stack
Hardware: ESP32/Arduino, MPU6050, Neo-6M GPS.
Software: Embedded C++, Arduino IDE.
Protocols: AT Commands, Serial Communication.

System Architecture
Sensing: MPU6050 monitors G-force and tilt.
Processing: Microcontroller analyzes if the threshold is exceeded.
Positioning: GPS module retrieves current Latitude/Longitude.
Communication: WiFi module of Esp32 broadcasts the SOS message.

How to Use
Connect the hardware as per the circuit diagram (to be added).
Open SOS_System.ino in Arduino IDE.
Update the emergency mobile number in the code.
Upload to the microcontroller and monitor via Serial Monitor.

Future Scope
Blockchain Integration: To securely log accident data for insurance and legal verification.
Mobile App: A dashboard for real-time tracking of multiple vehicles.
