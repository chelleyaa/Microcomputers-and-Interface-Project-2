# Microcomputers-and-Interface-Project-2
A project to develop a simple and effective reverse parking alarm for vehicles using an Arduino, an ultrasonic sensor, and a buzzer. This system is designed to alert drivers of nearby obstacles when parking in reverse.

# About Project
This project provides a straightforward solution for a vehicle reverse parking alarm system. The core of the system is an ultrasonic sensor that measures the distance to objects behind the vehicle. The distance reading is displayed on an LCD I2C screen , and a buzzer provides an audible alert when the vehicle gets too close to an object. An Arduino board controls all the components, processing the sensor data and triggering the appropriate outputs. The system is designed to be a practical safety feature, helping drivers avoid collisions while reversing.

# Key Features
1. Distance Measurement: Utilizes an ultrasonic sensor to measure the distance to obstacles.
2. Visual Feedback: An LCD I2C screen displays the current distance measurement to the driver.
3. Audible Alerts: A buzzer sounds an alarm when the measured distance falls below a certain threshold.
4. Arduino Control: The entire system is managed by an Arduino board, making it easy to assemble and program.

# Hardware Components
The following components are required for this project:
1. Arduino
2. Ultrasonic Sensor
3. Buzzer
4. LCD I2C Display
5. Breadboard
6. Jumper Wires

# Methodology & Workflow
1. Initialization: The Arduino board and all connected components are powered on, and the necessary pins are initialized.
2. Distance Reading: The ultrasonic sensor continuously measures the distance to the nearest object and sends this data to the Arduino.
3. Conditional Check: The Arduino checks if the measured distance is less than or equal to a preset threshold (e.g., 15 cm).
4. Output Trigger:
   a. If the distance is within the threshold, the Arduino activates the buzzer and displays the distance on the LCD screen.
   b. If the distance is greater than the threshold, the system remains idle and continues to monitor the distance.

# Tinkercad
<img width="532" height="315" alt="image" src="https://github.com/user-attachments/assets/29add169-617a-4c8c-b8ba-19a080642088" />
