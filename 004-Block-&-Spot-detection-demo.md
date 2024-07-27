## Introduction

The Arduino block / Spot detection demo plank.

This demo plank has 5 different sensor types, and is used to demonstrate block detection and spot detection on a model railway. Coding is the work of Steve Lomax and can be found in the Block Detection folder of this repository.

![IMG_20240623_115122829](https://github.com/johnmholmes/MerseysideAG_Arduino/assets/60571002/46f5b011-43bd-44eb-8f4c-775fb3df8ece)

The plank uses an Arduino Mega and Geek Robot motor shield running DCC-EX for a command station. We also have an Arduino Nano which is running Steve's sketch.

Steve currently has two versions of code which is explained in two YouTube videos which can be found via these links :-

To be added after 26th June 2024.

### DCC-EX Install EEPROM Update

To be able to add the sensors using JMRI I need to enable the EEPROM during the DCC-EX software install. I also wanted to add a few extra features to assist us moving forward. This short 2 minute video shows the steps required when using the automatic installer.

https://youtu.be/N-erNIl9ydo


## Block Sensors Types.

1. A MERG (model electronic railway group) pocket money kit 7.
2. A drop diode detector circuit created by Steve.
3. A Current detector module.
4. A infrared detector.
5. A reed switch.

### PMK7 Kit.

Details of this kit can be found in this short presentation video which was shown at the 26th June 2024 zoom meeting. https://youtu.be/dyPc-JG-Rmg 

1. This is only available as a paid up member of MERG.
2. It takes it's power from the track and offers two forms of indicating triggering.

Pros & Cons

![pmk7 pros   cons](https://github.com/johnmholmes/Mersag/assets/60571002/3b87afdf-5306-4a98-88be-d7bdca6f236f)

![Screenshot 2024-07-27 131555](https://github.com/user-attachments/assets/ebbbb38d-8a8c-4d3e-a1ce-3d8894139583)


### Diode Drop

This is a Vero board device Steve has made from a number of components

Pros & Cons

![diode drop](https://github.com/johnmholmes/Mersag/assets/60571002/bcbeff67-3377-4373-ad69-e88753543d37)

![dd 2](https://github.com/johnmholmes/Mersag/assets/60571002/f4516488-4efe-4989-9b82-1b455d6d304d)

### Current Transformer Module

This is a commercial available unit which is designed for higher amperages than used on model railway layouts.

Pros & Cons

![CT Module](https://github.com/user-attachments/assets/1c0ef66e-84d0-4992-95b9-de8834895f87)

![CT 2](https://github.com/user-attachments/assets/4998e1c7-f3c9-4cec-bbbe-4e7a6c160354)

![ct3](https://github.com/user-attachments/assets/3f2ea4b3-0984-4d46-9256-7454f0a66671)

## Spot Detection Sensor Types

We are using two types of sensors for the demonstration plank.

![spot 1](https://github.com/user-attachments/assets/b750567a-870b-40c2-9b17-51f92cec313c)

![spot 2](https://github.com/user-attachments/assets/1244149d-b617-4a16-8fa9-16d3842a6c47)

### Reflective Infrared 

![ir 1](https://github.com/user-attachments/assets/559642f5-41bd-4648-8bab-eb129f2b5153)

### Magnetic Reed Switch

![magnet reed](https://github.com/user-attachments/assets/98cf9957-02a3-411d-a3ff-469aa7a9ea36)

## Why Use Arduino

![why arduino](https://github.com/user-attachments/assets/377279df-0bf8-4e26-94d6-8b5e9a1bc188)

## Arduino Sketches

There are two version for this demo, Steve has created two videos that go into the details behind them.

### Easier to understand.

https://youtu.be/3_JpFIeWxik

### Better approach

https://youtu.be/rIj8A1HA_ug

## JMRI Control

We used JMRI to add the sensor logic Arduino Nano to the DCC-EX command station. This can be seen in the following short video.

https://youtu.be/wjMLjxub-TQ
