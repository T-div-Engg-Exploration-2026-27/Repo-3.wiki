## ESTABLISHING FUNCTIONS

|Functions from user perspective | Functions from designer perspective |
|--------------------------------|-------------------------------------|
|Easy to start and stop |	Motor driven mechanism for cutting small grass |
|grass collection       |  Design a two or four wheel driven system for movement|
|obstacle safety|Program microcontroller (ESP32) FOR forward , backward, right , left directions	|
|low maintenance|Lightweight and compact frame so that it will be easy for small lawn area|
|blade safety|Design prototype so that battery , motors, sensors, and blade assembly so it will be easy to removed for maintaince 	|
||Rechargable battery system |
||Use an ultrasonic sensor to detect obstacles|
||Use switch or indicators for user operation|
||Use microcontroller to contol motor speed|
||Shears grass cleanly to a specified, uniform height|
||Enables users to set schedules	|
||Adjust cutting height|
||Define zones and veiw diagnostics|


## FUNCTION TREE

|serial no| sub functions |means 1 |means 2 |means 3 |means 4 |
|---------|--------------|--------|--------|--------|--------|
|1.| Grass cutting | <img width="320" height="316" alt="WhatsApp Image 2026-09-28 at 21 59 17" src="https://github.com/user-attachments/assets/e747c77e-c170-43f5-b54c-d506502f21c6" /> Nylon blade| <img width="320" height="290" alt="WhatsApp Image 2026-09-28 at 22 00 49" src="https://github.com/user-attachments/assets/9cd0d107-15ee-4ee9-85e8-a14776889d6b" /> Circular saw blade | <img width="240" height="320" alt="WhatsApp Image 2026-09-28 at 22 04 25" src="https://github.com/user-attachments/assets/103e8ccb-75af-456d-bac1-b5cc683eb964" /> Disc blade|<img width="320" height="320" alt="WhatsApp Image 2026-10-08 at 20 46 14" src="https://github.com/user-attachments/assets/4009ed67-619b-4af4-8e86-52824af77996" /> rotatory blade | 
|2.| Rotating mechanism | <img width="320" height="320" alt="WhatsApp Image 2026-09-28 at 22 08 03" src="https://github.com/user-attachments/assets/93994c5f-68bd-4ad8-968d-b31db8ce1276" /> DC Motor| <img width="320" height="314" alt="WhatsApp Image 2026-09-28 at 22 11 17" src="https://github.com/user-attachments/assets/014c6735-f93c-4730-8c67-b3ad7bf43fee" /> BLDC Motor | <img width="320" height="240" alt="Servo Motor" src="https://github.com/user-attachments/assets/9a9057f5-dfcc-4108-b37f-6174a2130009" /> servo motor | <img width="314" height="320" alt="images" src="https://github.com/user-attachments/assets/f7bbda56-1d14-44be-8d4d-3e802817976e" /> Stepper motor |
|3.| Obstacle Detection| <img width="320" height="320" alt="WhatsApp Image 2026-09-28 at 22 16 40" src="https://github.com/user-attachments/assets/ab30201b-0e0a-493a-94c7-f2db3863870d" />  ultrasonic sensor | <img width="303" height="320" alt="WhatsApp Image 2026-09-28 at 22 17 21" src="https://github.com/user-attachments/assets/1f367e3c-5611-4fac-88d8-19fceb946f20" /> IR sensor|  <img width="240" height="320" alt="WhatsApp Image 2026-09-28 at 22 18 32" src="https://github.com/user-attachments/assets/36d7ddf5-acd9-483b-b485-d30594fdee8c" /> Bump sensor| <img width="223" height="320" alt="WhatsApp Image 2026-09-28 at 22 20 59" src="https://github.com/user-attachments/assets/fda5eb7c-8cd6-4836-876f-ae1a8738d319" /> LiDAR sensor| 
|4.| Control system| <img width="320" height="236" alt="WhatsApp Image 2026-09-28 at 22 32 21" src="https://github.com/user-attachments/assets/f53570cd-c708-4911-9522-004e606d6e17" /> Arduino  UNO | <img width="320" height="320" alt="WhatsApp Image 2026-09-28 at 22 32 27" src="https://github.com/user-attachments/assets/5ea08e54-f248-414c-973c-dfe1a2f82f4a" />. ESP32|  <img width="320" height="213" alt="WhatsApp Image 2026-09-28 at 22 32 33" src="https://github.com/user-attachments/assets/0197b94d-0ee2-443d-9dd7-86143a7213b1" /> Raspberry pi |  <img width="320" height="142" alt="WhatsApp Image 2026-09-28 at 22 35 37" src="https://github.com/user-attachments/assets/f6fcb011-3d16-4088-8d2d-d69d23e0ef68" /> | 
|5.| Power Supply | <img width="217" height="320" alt="WhatsApp Image 2026-09-28 at 22 36 20" src="https://github.com/user-attachments/assets/7e962076-9d7b-41c7-ab2e-aaa11e1b644e" /> Rechargeable battery |<img width="217" height="320" alt="WhatsApp Image 2026-09-28 at 22 37 18" src="https://github.com/user-attachments/assets/07450993-9e24-4e01-9834-87c0f0b9b9ad" /> li on battery|<img width="320" height="239" alt="WhatsApp Image 2026-09-28 at 22 38 07" src="https://github.com/user-attachments/assets/5b640c06-3563-4d40-b3ec-110591afd953" /> Ni mh battery |<img width="229" height="320" alt="WhatsApp Image 2026-09-28 at 22 39 16" src="https://github.com/user-attachments/assets/19d60358-e6f7-4bfe-a7f2-db752185e80f" /> Lead acid battery | 
|6.| Cutting height adjustment | <img width="214" height="320" alt="WhatsApp Image 2026-09-28 at 22 40 25" src="https://github.com/user-attachments/assets/636c00cb-3c41-47ef-b488-938758ae5da2" /> Manual adjustment | <img width="320" height="182" alt="WhatsApp Image 2026-09-28 at 22 41 39" src="https://github.com/user-attachments/assets/70f330ae-b99f-4889-8ce3-75a390308a3b" /> Sliding mechanism|  <img width="320" height="180" alt="WhatsApp Image 2026-09-28 at 22 44 21" src="https://github.com/user-attachments/assets/22ee574d-0326-4e86-aff2-55b5670f3ecb" /> Screw setting mechanism| 


## MORPHOLOGICAL CHART 

<img width="640" height="332" alt="WhatsApp Image 2026-10-08 at 23 59 50" src="https://github.com/user-attachments/assets/9e726a24-d0ac-4941-b95f-041df92acae0" />


## GENERATED CONCEPTS 

|Sub functions |Concept 1 | Concept 2 | Concept 3| Concept 4| Concept 5|
|--------------|----------|-----------|----------|----------|----------|
|Grass cutter blades|Rotatory blade | Nylon blade | circular saw | Disc blade | s type |
|Rotating mechanism | DC motor| DC motor| stepper | DC motor| DC/ servo|
|Obstacle detection| Ultrasonic sensor| Ultrasonic sensor|Ultrasonic sensor| LIDAR sensor|Ultrasonic sensor|
|Control system| ESP32| ESP32|ESP32| ESP32|ESP32| 
|Battery used| Rechargeable | Rechargeable| Ni mh battery| Rechargeable| Rechargeable|
|Height adjustment of cutter | Manual adjustment | Manual adjustment| Screw setting | Screw setting | Fixed|  
|Grass collection| Hallow semi| optional|optional|-|-|
|Transportation|Wheel |Wheel|Wheel|Wheel |Wheel|


## DESIGN 1:

<img width="800" height="418" alt="WhatsApp Image 2026-10-08 at 23 13 49" src="https://github.com/user-attachments/assets/f4c1adc2-35e0-4208-bfaf-36553a9e8fca" />


## DESIGN 2:

<img width="800" height="555" alt="WhatsApp Image 2026-10-09 at 01 38 23" src="https://github.com/user-attachments/assets/44c274f1-b5ad-4698-a237-353ca01ea320" />


## DESIGN 3 : 

<img width="800" height="513" alt="WhatsApp Image 2026-10-08 at 19 36 31" src="https://github.com/user-attachments/assets/04d8e6d4-0b3c-4630-8bc3-7d710ad1a569" />



## DESIGN 4:

<img width="800" height="513" alt="WhatsApp Image 2026-10-09 at 1 45 42 PM" src="https://github.com/user-attachments/assets/6dfb7d9b-ab09-41c3-9fdb-066430554379" />



