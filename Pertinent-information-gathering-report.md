# AUTOMATIC GRASS CUTTER 

## INTRODUCTION 

An automatic grass cutter is a mechatronic machine  designed to cut grass with minimum human intervention which  can move independently and detect obstacles in its path.

The main purpose of this project is to reduce the manual effort required for grass cutting and to develop a simple, low-cost automatic grass-cutting system.

The system is designed to move across a grassy area while cutting the grass. An obstacle-detection sensor can be used to identify objects in its path. When an obstacle is detected, the controller can stop the machine  and change its direction.

## EXISTING SOLUTIONS 

Different types of grass-cutting systems are available in market for maintaining lawns and grass-covered areas. Traditional grass cutters require a person to operate and guide the machine manually. More advanced systems use automation to reduce human effort.

### Some existing solutions include:

 1. **Manual lawn mower**– A person pushes and guides the mower while the cutting mechanism cuts the grass.

2.  **Motorised grass cutter** – An electric or fuel-powered motor drives the cutting mechanism, reducing the physical effort required for cutting.

3.  **Remote-controlled grass cutter** – The movement of the grass cutter is controlled remotely by an operator.

4.  **Automatic robotic grass cutter** – The machine moves independently and cuts grass with the help of a controller, motors and sensors. Sensors can be used to detect obstacles and change the direction of movement.

5.  **Commercial robotic lawn mower** – These are advanced automatic systems designed to operate with little human intervention. They may use different sensors and navigation methods to determine where the machine should move.

## INFORMATION COLLECTED BY VARIOUS SOURCES 

|Components or parts used |Mechanism/working principle identified| Links|
|-------------------------|--------------------------------------|------|
|Electronics/ Mechanical|. | .|
|Arduino UNO|Acts as the main controller and processes sensor information|
|Ultrasonic Sensor  HC-SR04|Sends ultrasonic waves and uses the returning echo to detect the distance of an obstacle|
|DC  Motor|Converts electrical energy into rotational motion to drive the wheels.|
|Rechargeable Battery|Stores electrical energy and supplies power to the controller and motors.|
|Bluetooth Module HC-05|Provides wireless communication in designs that include manual/remote operation.|
|solar panel|convert sunlight into electrical energy (DC electricity)using the photovoltaic effect|
| obstacle resistor |An automated grass-cutting machine uses resistors in its obstacle detection.|
|microcontroller| acts as the central brain of an automated grass cutting machine, processing data from sensors to control movement, blade operation, and safety features without human help.|
|Wheel |provide mobility, support the chassis, and enable precise navigation across the ground |
|Motor Driver|Allows the Arduino to control the motors and provides the required motor current.|
|Cutting Motor|Rotates the cutting mechanism used for cutting grass.|
|Cutting Blade|Rotates with the cutting motor and cuts the grass as the robot moves.|
|Frame|Provides structural support for the motors, wheels, electronics and cutting mechanism.|
|Servo Motor| Can be used to rotate or position a sensor or mechanism|
|L298N Motor Driver|Controls the direction and speed of DC motors.|
|Charging Circuit|Manages electrical charging of the battery from the power source.|
|Emergency Stop Switch|Allows the electrical system to be stopped quickly when required.|

## Components and Sub-components Required
*  DC Geared Motors
* solar pannels 
* Arduino UNO
* Ultrasonic Sensor  HC-SR04
* wheels
* DC Cutting Motor
* Cutting Blade
* Frame
* Rechargeable Battery
* Power Switch
* Connecting Wires
* Battery Holder / Mount
* L298N Motor Driver

 ## Direct Solutions Available for the Need Statement

**Arduino-Based Automatic Grass Cutter **:An Arduino-based grass cutter can use an ultrasonic sensor to detect obstacles and automatically change its movement. The sensor information is processed by the Arduino controller. **[1]**

**Autonomous Lawn-Mowing Robot** : An autonomous lawn mower can use sensors and a microcontroller to navigate a lawn, avoid obstacles and operate the cutting mechanism with minimum human intervention. **[2]**

**Solar-Powered Automatic Grass Cutter** : A solar-powered design uses a solar panel and rechargeable battery as the power source. An Arduino and ultrasonic sensor can be used for automatic obstacle detection. **[3]**

**Smart Self-Controlled Grass Cutter **: A smart grass cutter can combine an Arduino controller, motor-drive circuit, ultrasonic sensor and rechargeable battery to automatically cut grass and avoid obstacles.** [4]**

**Advanced Robotic Lawn Mower** : More advanced systems use multiple sensors, microcontrollers and navigation systems to determine their position, avoid obstacles and follow planned mowing paths. **[5]**

### References

[1] M. Adjie, A. H. Hendrawan, and B. A. Prakosa, “Rancang Bangun Alat Pemotong Rumput Otomatis Berbasis Arduino dengan Sistem Kendali Ultrasonik dan Bluetooth,” Jurnal Pendidikan dan Teknologi Indonesia, 2025.

[2] “Development and Performance Evaluation of a Robot for Lawn Mowing,” Procedia Manufacturing, vol. 49, pp. 42–48, 2020.

[3]K. Balakrishna and N. Rajesh, “Design of remote monitored solar powered grasscutter robot with obstacle avoidance using IoT,” Global Transitions Proceedings, vol. 3, no. 1, pp. 109–113, 2022.

[4] M. Raza, “Design of smart and self-controlled Solar Grass Cutter with Lawn Coverage,” International Journal of Automation and Smart Technology, vol. 14, no. 1, pp. 55–62, 2024.

[5]“Centimeter-scale lawn mower positioning without GPS RTK,” Arduino Blog, 2022.

[![alt](url)](https://projects.arduinocontent.cc/cover-images/720adcbf-6186-4930-80de-276532595893.blob)
   Fig. 1. Arduino-based autonomous lawn mower. [1]

