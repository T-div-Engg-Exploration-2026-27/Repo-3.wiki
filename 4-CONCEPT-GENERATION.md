## ESTABLISHING FUNCTIONS

list of all identified functions 

|sl.No.| Functions | 
|------|-----------|
|1|Detect grass in the cutting area|
|2|Detect obstacles|
|3|Move the grass cutter|
|4|Cut the grass|
|5|Control motor speed|
|6|Adjust cutting height|
|7|Collect cut grass|
|8|Stop the grass cutter when an obstacle is detected|
|9|Change direction to avoid obstacles|
|10|Start the grass cutter|
|11|Stop the grass cutter|
|12|Supply power to the motors and controller|
|13|Indicate the operating status|
|14|Release collected grass from the container|


## Function tree 


<img width="800" height="533" alt="function tree" src="https://github.com/user-attachments/assets/0f2b9943-8400-4b56-afd2-b97e731e6e3b" />


## Functional clustering

<img width="800" height="533" alt="functional clustering " src="https://github.com/user-attachments/assets/c796b2a3-5203-4b56-ab6d-028232330dd6" />


## Sub systems identified

1. Grass Cutting Unit
2. Movement and Power Unit
3. Control and Indication Unit
4. Protection Unit (Casing)


## ESTABLISHING MEANS - MORPHOLOGICAL CHART 

|serial no| sub functions |means 1 |means 2 |means 3 |means 4 |means 5 |
|---------|---------------|--------|--------|--------|--------|--------|
|1.| Grass cutting | <img width="320" height="316" alt="WhatsApp Image 2026-09-28 at 21 59 17" src="https://github.com/user-attachments/assets/e747c77e-c170-43f5-b54c-d506502f21c6" /> Nylon blade| <img width="320" height="290" alt="WhatsApp Image 2026-09-28 at 22 00 49" src="https://github.com/user-attachments/assets/9cd0d107-15ee-4ee9-85e8-a14776889d6b" /> Circular saw blade | <img width="240" height="320" alt="WhatsApp Image 2026-09-28 at 22 04 25" src="https://github.com/user-attachments/assets/103e8ccb-75af-456d-bac1-b5cc683eb964" /> Disc blade|<img width="320" height="320" alt="WhatsApp Image 2026-10-08 at 20 46 14" src="https://github.com/user-attachments/assets/4009ed67-619b-4af4-8e86-52824af77996" /> rotatory blade | <img width="320" height="320" alt="real" src="https://github.com/user-attachments/assets/32e3eaea-95dd-4be3-b85a-f074f0055bbe" /> Reel blade|
|2.| Rotating mechanism | <img width="320" height="320" alt="WhatsApp Image 2026-09-28 at 22 08 03" src="https://github.com/user-attachments/assets/93994c5f-68bd-4ad8-968d-b31db8ce1276" /> DC Motor| <img width="320" height="314" alt="WhatsApp Image 2026-09-28 at 22 11 17" src="https://github.com/user-attachments/assets/014c6735-f93c-4730-8c67-b3ad7bf43fee" /> BLDC Motor | <img width="320" height="240" alt="Servo Motor" src="https://github.com/user-attachments/assets/9a9057f5-dfcc-4108-b37f-6174a2130009" /> servo motor | <img width="314" height="320" alt="images" src="https://github.com/user-attachments/assets/f7bbda56-1d14-44be-8d4d-3e802817976e" /> Stepper motor |<img width="320" height="320" alt="images" src="https://github.com/user-attachments/assets/d9284025-1216-4655-97e8-fdcb28de267c" /> Geared DC Motor|
|3.| Obstacle Detection| <img width="320" height="320" alt="WhatsApp Image 2026-09-28 at 22 16 40" src="https://github.com/user-attachments/assets/ab30201b-0e0a-493a-94c7-f2db3863870d" />  ultrasonic sensor | <img width="303" height="320" alt="WhatsApp Image 2026-09-28 at 22 17 21" src="https://github.com/user-attachments/assets/1f367e3c-5611-4fac-88d8-19fceb946f20" /> IR sensor|  <img width="240" height="320" alt="WhatsApp Image 2026-09-28 at 22 18 32" src="https://github.com/user-attachments/assets/36d7ddf5-acd9-483b-b485-d30594fdee8c" /> Bump sensor| <img width="223" height="320" alt="WhatsApp Image 2026-09-28 at 22 20 59" src="https://github.com/user-attachments/assets/fda5eb7c-8cd6-4836-876f-ae1a8738d319" /> LiDAR sensor| <img width="320" height="320" alt="images (1)" src="https://github.com/user-attachments/assets/9d8c96c1-c751-433a-b320-f92f4394c15e" /> Capacitive Proximity Sensor|
|4.| Control system| <img width="320" height="236" alt="WhatsApp Image 2026-09-28 at 22 32 21" src="https://github.com/user-attachments/assets/f53570cd-c708-4911-9522-004e606d6e17" /> Arduino  UNO | <img width="320" height="320" alt="WhatsApp Image 2026-09-28 at 22 32 27" src="https://github.com/user-attachments/assets/5ea08e54-f248-414c-973c-dfe1a2f82f4a" />. ESP32|  <img width="320" height="213" alt="WhatsApp Image 2026-09-28 at 22 32 33" src="https://github.com/user-attachments/assets/0197b94d-0ee2-443d-9dd7-86143a7213b1" /> Raspberry pi |  <img width="320" height="142" alt="WhatsApp Image 2026-09-28 at 22 35 37" src="https://github.com/user-attachments/assets/f6fcb011-3d16-4088-8d2d-d69d23e0ef68" /> | <img width="320" height="142" alt="shopping" src="https://github.com/user-attachments/assets/40f51918-a536-4811-a828-4a9a6aa6b78a" />
arduino nano|
|5.| Power Supply | <img width="217" height="320" alt="WhatsApp Image 2026-09-28 at 22 36 20" src="https://github.com/user-attachments/assets/7e962076-9d7b-41c7-ab2e-aaa11e1b644e" /> Rechargeable battery |<img width="217" height="320" alt="WhatsApp Image 2026-09-28 at 22 37 18" src="https://github.com/user-attachments/assets/07450993-9e24-4e01-9834-87c0f0b9b9ad" /> li on battery|<img width="320" height="239" alt="WhatsApp Image 2026-09-28 at 22 38 07" src="https://github.com/user-attachments/assets/5b640c06-3563-4d40-b3ec-110591afd953" /> Ni mh battery |<img width="229" height="320" alt="WhatsApp Image 2026-09-28 at 22 39 16" src="https://github.com/user-attachments/assets/19d60358-e6f7-4bfe-a7f2-db752185e80f" /> Lead acid battery | <img width="296" height="320" alt="images" src="https://github.com/user-attachments/assets/72da5b66-e64e-462b-80eb-b8edf4bc352b" />
Li-Po Battery|
|6.| Cutting height adjustment | <img width="214" height="320" alt="WhatsApp Image 2026-09-28 at 22 40 25" src="https://github.com/user-attachments/assets/636c00cb-3c41-47ef-b488-938758ae5da2" /> Manual adjustment | <img width="320" height="182" alt="WhatsApp Image 2026-09-28 at 22 41 39" src="https://github.com/user-attachments/assets/70f330ae-b99f-4889-8ce3-75a390308a3b" /> Sliding mechanism|  <img width="320" height="180" alt="WhatsApp Image 2026-09-28 at 22 44 21" src="https://github.com/user-attachments/assets/22ee574d-0326-4e86-aff2-55b5670f3ecb" /> Screw setting mechanism| <img width="320" height="213" alt="img 2" src="https://github.com/user-attachments/assets/8a56266f-4869-4956-83bc-f622f7361acc" /> Spacer Adjustment Mechanism|<img width="320" height="213" alt="img 1" src="https://github.com/user-attachments/assets/23aba4cc-02f2-4efc-835f-cc7b4cc48827" />Telescopic Mechanism|



## GENERATED CONCEPTS 

|Sub functions |Concept 1 | Concept 2| Concept 3| Concept 4|Concept 5|
|--------------|----------|----------|----------|----------|---------|
|Grass cutter blades|Rotatory blade | circular saw | Disc blade | s type |Nylon blade|
|Rotating mechanism | DC motor| stepper | DC motor| DC/ servo|geared DC motor|IR sensor|
|Obstacle detection| Ultrasonic sensor|Ultrasonic sensor| LIDAR sensor|Ultrasonic sensor|
|Control system| ESP32| ESP32| ESP32|ESP32| ESP32|
|Battery used| Rechargeable | Ni mh battery| Rechargeable| Rechargeable|Li-ion battery|
|Height adjustment of cutter | Manual adjustment | Screw setting | Screw setting | Fixed|Manual adjustment |
|Grass collection| Hallow semi| -|optional|-|-|-|
|Transportation|Wheel |Wheel|Wheel |Wheel|Wheel|


## DESIGN 1:

<img width="800" height="418" alt="WhatsApp Image 2026-10-08 at 23 13 49" src="https://github.com/user-attachments/assets/f4c1adc2-35e0-4208-bfaf-36553a9e8fca" />


## DESIGN 2:

<img width="800" height="555" alt="WhatsApp Image 2026-10-09 at 01 38 23" src="https://github.com/user-attachments/assets/44c274f1-b5ad-4698-a237-353ca01ea320" />


## DESIGN 3 : 

<img width="800" height="513" alt="WhatsApp Image 2026-10-08 at 19 36 31" src="https://github.com/user-attachments/assets/04d8e6d4-0b3c-4630-8bc3-7d710ad1a569" />



## DESIGN 4:

<img width="800" height="513" alt="WhatsApp Image 2026-10-09 at 1 45 42 PM" src="https://github.com/user-attachments/assets/6dfb7d9b-ab09-41c3-9fdb-066430554379" />


## DESIGN 5:


<img width="800" height="513" alt="WhatsApp Image 2026-10-12 at 21 47 12" src="https://github.com/user-attachments/assets/38c9af56-1fe4-45f5-a6c9-6394e12fe7ab" />


