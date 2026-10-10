# NEED STATEMENT 

There is a need for an affordable and easy-to-operate automatic grass cutter that reduces manual effort, cuts grass automatically, moves on its own, and detects obstacles for safer operation.

## QUESTION AND ANSWER


|**Questions**|**Answers**|**Objective**|**Function**|**Constraint**|
|-------------|-----------|-------------|------------|--------------|
|Will it start automatically?|It will be semi-automatic|yes|-|-|
|What is the estimated budget?|Affordable, within ₹5,000.|-|yes|-|
|How will it cut the grass?|Using a suitable cutting mechanism.|yes|-|-|
|Will it be safe to operate?|The cutting mechanism will have suitable safety protection.|yes|-|-|
|will the operation be made easy?|The machine will be easy to operate.|yes|-|-|
|How will it start and stop?|Using a manual ON/OFF switch|
|Will it be portable?|It will be designed for easy transportation.|
|what will be the weight of the machine?|It should not exceed 3 kg.|
|How will it be made durable?|By using suitable shock-resistant mounting or materials.|
|How will the components be protected from shocks?|By using suitable shock-resistant mounting or materials.|
|What is the expected warranty period? ?|it would be around 2-3 years|
|how will obstacles be detected?|Using sensors.|
|What is the obstacle detection range?|Approximately 20–25 cm.|
|what is the function of the microcontroller?|To process inputs and control the motors.|
|what will be the power supply ?|A 12 V, 7 Ah rechargeable battery.|
|How will the machine move?|Battery-powered motors will drive the wheels.|
|What determines the speed?|Motor characteristics, controller settings, gearing and power supply.|
|Will it be economically feasible?|Yes, the design will aim to remain within the budget.|
|How will it be economically feasible?|By using low-cost components and reducing maintenance requirements.|
||What is the grass-cutting width per pass?|
|How long should it operate on a full charge?|more than 1 hour
|How long should it take to recharge?|no more than 2 hours|
|What should be the maximum dimensions?|it will be around 1.5 cubic feet|
|Where will the cut grass be collected?|In a removable container, if included in the final design.|






## BASIC SURVEY AND REQUIREMENTS

Basic Survey:
A basic survey was conducted to understand the requirements of users for grass-cutting equipment and to study existing grass-cutting solutions. The main requirements identified were:

Requirement:
the proposed automatic grass cutter should provide automatic grass cutting, easy movement, obstacle detection, simple operation, rechargeable power, adjustable cutting height, portability, affordability and safe operation.


## IDENTIFYING CLIENTS OBJECTIVES

1.  Reduce the manual effort required for grass cutting.
2. Automatically cut grass with minimum human 
3. intervention.
4. Move the grass cutter automatically over the lawn.
5. Detect obstacles and avoid collisions.
6. Make the grass cutter easy to operate using a simple ON/OFF switch.
7. Provide a rechargeable power source for the system.
8. Make the grass cutter lightweight and portable.
9. Provide adjustable cutting height according to the grass condition.
10. Make the grass cutter affordable and easy to maintain.
11. Provide a safe and durable cutting system
12. The system should use low-cost and easily available components
13. The cutting mechanism must be securely mounted and protected for safe operation.
14. The frame should be strong enough to support the motors, battery and cutting mechanism.


## PROBLEM DEFINITION VERSION 1.1
To design and develop an automatic grass-cutting machine that reduces human interaction,  easy to operate and economically feasiable , enables automatic movement, avoids obstacles, is portable and durable, and allows adjustment according to the required grass length. 

       
## IDENTIFY CONSTRAINTS
1. Arduino UNO is limited to 14 digital I/O pins and 6 analog input pins.
2. The HC-SR04 has a limited obstacle-detection range.
3. The system uses a 12 V, 7 Ah rechargeable battery.
4. The cutting height is limited to approximately 20-25 feet 
5. The grass cutter should remain lightweight, approximately 2–3 kg.
6. Motor speed depends on the available battery power.
7. The system should operate for approximately 2–3 years with proper use and maintenance.


## PROBLEM DEFINITION VERSION 1.2
To design and develop an automatic grass-cutting machine that reduces human interaction, enables automatic movement, provides simple and easy operation, ensures portability and durability, avoids obstacles, provides adequate power, remains economical, and allows adjustment according to grass length.

The design should use affordable components, have the cutting mechanism safely mounted, allow manual start/stop, use a manual switch, maintain a weight of approximately 2–3 kg, have an expected service life of about 2–3 years, work within the limited range of the HC-SR04 ultrasonic sensor, operate within the Arduino UNO limit of 14 digital I/O pins and 6 analog input pins, use a 12 V, 7 Ah battery, have motor speed dependent on battery power, use low-cost components, and provide an adjustable cutting-height range of approximately 20-25 feet. 

## ESTABLISH FUNCTIONS 
1. Start and stop the grass cutter.
2. Detect obstacles in the path
3. Process sensor information using Arduino UNO.
4. Control motor operation using the motor driver.
5. Move the grass cutter using geared DC motors and wheels.
6. Change direction when an obstacle is detected.
7. Rotate the cutting mechanism to cut grass.
8. Adjust the cutting height according to requirement.
9. Support and protect the components using the chassis/frame.
10. Supply power to the complete system.


## PROBLEM DEFINITION VERSION 1.3
To design and develop an automatic grass-cutting machine that reduces human interaction, enables automatic movement, provides simple and easy operation, ensures portability and durability, avoids obstacles, provides adequate power, remains economical, and allows adjustment according to grass length.

The machine should automatically operate the cutting mechanism, start and stop as required, support its components, detect obstacles, process sensor inputs and control the motors, supply electrical power to the components, drive the wheels forward and change direction, and adjust the cutting height.   

The design should use affordable components, have the cutting mechanism safely mounted, allow manual start/stop, use a manual switch, maintain a weight of approximately 2–3 kg, have an expected service life of about 2–3 years, work within the limited range of the HC-SR04 ultrasonic sensor, operate within the Arduino UNO limit of 14 digital I/O pins and 6 analog input pins, use a 12 V, 7 Ah battery, have motor speed dependent on battery power, use low-cost components, and provide an adjustable cutting-height range of approximately 20-25 cm .