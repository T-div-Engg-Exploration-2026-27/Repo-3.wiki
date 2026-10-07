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

|Components or parts used |Mechanism/working principle identified|
|-------------------------|--------------------------------------|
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




<img width="320" height="240" alt="page4_image1" src="https://github.com/user-attachments/assets/cbe57211-aa0d-4e5e-b743-a38872b35020" />

Fig. 1. Arduino-based autonomous lawn mower. [1]



<img width="320" height="241" alt="page4_image2" src="https://github.com/user-attachments/assets/83da8555-4d2e-4f24-b510-7410ce59c515" />

Fig. 2. Solar-powered grass cutter robot with obstacle avoidance. [3]




<img width="320" height="304" alt="page5_image1" src="https://github.com/user-attachments/assets/f7333494-7647-4501-b5bb-197f7437b59e" />

Fig. 3. Smart and self-controlled solar grass cutter. [4]




<img width="320" height="157" alt="page5_image2" src="https://github.com/user-attachments/assets/9ce2aad1-5d8a-47c5-8329-58cadf54f32c" />

Fig. 4. Advanced autonomous robotic lawn mower. [5]




## Observations from Market, Online Sources and Labs

 **1 – Arduino UNO Controller :**
 Arduino UNO is commonly used as the main controller in small robotics and automation projects. It can receive information from sensors and control other components such as motor drivers. Existing obstacle-avoiding robot projects demonstrate the use of Arduino UNO as the controller. [1]


<img width="320" height="240" alt="page6_image1" src="https://github.com/user-attachments/assets/01173355-6536-493f-81bf-81891a073859" />

Fig. 5. Arduino UNO used as the controller in an autonomous robot. [1]


**2 – HC-SR04 Ultrasonic Sensor :**
 The HC-SR04 ultrasonic sensor is commonly used for obstacle detection in autonomous robots. It measures the distance between the robot and an obstacle, allowing the controller to decide whether the robot should continue moving or change direction. [2]


<img width="320" height="295" alt="page6_image2" src="https://github.com/user-attachments/assets/ac29da84-136e-4753-9294-91fd0afdbb8c" />

Fig. 6. HC-SR04 ultrasonic sensor used for obstacle detection. [2]


**3 – L298N Motor Driver and DC Geared Motors :**
The L298N motor driver is used between the Arduino and DC motors to control the movement of a robot. Existing projects commonly combine an L298N driver with geared DC motors and an Arduino UNO. [2]


<img width="255" height="320" alt="page7_image1" src="https://github.com/user-attachments/assets/f58c27c4-1752-4a12-b964-ac2a03abd9ab" />

Fig. 7. L298N motor driver and DC motors used in a robotic system. [3]


**4 – Autonomous Robotic Mower :**
 Existing autonomous mower projects use sensors to detect obstacles and automatically control the movement of the mower. An Arduino-based automower project uses ultrasonic sensors, an L298N motor driver and DC motors as part of its system. [1]


<img width="320" height="240" alt="page7_image2" src="https://github.com/user-attachments/assets/4ee3d872-3308-4c1c-9f39-522d4ad7cc3e" />

Fig. 8. Autonomous robotic mower using sensors and automatic movement. [1]


**5 – Prototype of an Automated Lawn Mower : **
A recent automated lawn-mower project shows the practical arrangement of ultrasonic sensors, an Arduino UNO, motor driver and a wheeled chassis. This gives a useful idea about the physical arrangement of components for the proposed project. [3]


<img width="320" height="115" alt="page8_image1" src="https://github.com/user-attachments/assets/9969cb31-bf53-4a50-bbfc-e278d0cd580e" />

Fig. 9. Prototype of an automated lawn mower with ultrasonic sensors. [3]


### References

[1] M. Marcel, “Automower v1,” Arduino Project Hub, Aug. 26, 2022.

[2] S. Harsha Mallavarapu, “Obstacle Avoiding Robot,” Arduino Project Hub, Mar. 21, 2020.

[3]“Design and Fabrication of an Automated Lawn Mower,” University of Benin Repository, 2025.



## Cost Estimation 

|Component| Quantity |Approx. Total (₹)|
|---------|----------|-----------------|
|Arduino UNO R3|1|500|
|HC-SR04 Ultrasonic Sensor | 1 | 100|
|DC Geared Motors|2|300|
|L298N Motor Driver| 1 | 200|
|Wheels| 2 |140|
|Cutting Blade|1 |150 |
|Frame|1|400|
|Rechargeable Battery|1|750|
|Power Switch|1|50|
|Connecting wires|1 set | 100|
|Battery holder | 1 |50|