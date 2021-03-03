# VSM WATCH FIRMWARE OVERVIEW  
    
***  

## Table of Contents

1. [Introduction](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-Firmware-Overview#1-introduction)   
    - Purpose  
    - Scope  
    - References  
    - Acronyms  
2. [Overview of VSM Watch](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-Firmware-Overview#2-overview-of-vsm-watch)   
    - Functional Roles of Watch  
    - Firmware Architecture  
        1. Firmware Development  
        2. Memory Layout  
        3. Bootloader	  
        4. Watch Application	  
        5. M2M2 Protocol in VSM Watch	  
            - M2M2 Message Passing – Header Structure	  
            - M2M2 Message Passing Implementation	  
        6. BLE Protocol in VSM Watch	  
        7. Timestamps	  
        8. Watch UX	  
        9. Lightweight File System (LFS)	      
3. [Configurations and Settings](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-Firmware-Overview#3-configuration-and-settings)    
    - Device Configuration Block (DCB)  
4. [Firmware Applications and Packet format](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-Firmware-Overview#4-firmware-applications-and-packet-format)    
    - Applications  
        1. ADPD
            - AUTOMATIC GAIN CONTROL (AGC)  
        2. ADXL  
        3. Electrocardiogram (ECG)	
        4. Electro Dermal Activity (EDA)  
        5. Bio Impedance Activity (BIA)	
        6. Low Touch (LT) Application	
        7. System application	
    - Packet format  
5. [Embedded Algorithms on Watch](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-Firmware-Overview#5-embedded-algorithms-on-watch)    
    - Heart Rate Monitoring (HRM) algorithm  
    - Pedometer algorithm  
6. [FAQs](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-Firmware-Overview#6-faqs)    
    - Watch Usage	  
    - Battery	  
    - NAND Flash	  
    - Sensor/Bio-Medical Applications	  
        - Accelerometer (ADXL)  
        - Photo Plethysmography (PPG)  
  
***

## 1. INTRODUCTION  
ADI VSM watch is a product designed to showcase the capabilities of the sensors for measuring the vital signs monitoring.  

- **Purpose**  
    This is a live document is to give an insight into the firmware configurations and settings of the ADI Watch.  

- **Scope**  
    The different sections covered in this document are:  
    - Overview of VSM watch  
    - Configurations and Settings  
    - Wavetool Usage  
    - FAQs  

- **References**  

| **Section** | **Document Name** |
| :--- | :--- |
| BLE NUS | NordicNUS |

- **Acronyms**   

| **Short Name** | **Abbreviations** |
| :--- | :--- |
| ADI	| Analog Devices Inc |  
| API	| Application Processing Interface |  
| BLE	| Blue Tooth Low Energy |  
| BSP 	| Board Support Package |  
| DFU	| Device Firmware Upgrade |  
| DCB	| Device Configuration Block |  
| DCFG	| Device Configuration |  
| ECG	| ElectroCardioGram |  
| EDA	| Electro Dermal Activity |  
| FW	| Firmware |  
| LCD	| Liquid Crystal Display |  
| LCFG	| Library Configuration |  
| M2M2	| Machine to Machine Version2 |  
| NUS	| Nordic UART Service |  
| OTA	| Over The Air |  
| PPG	| Photo Plethysmography |  
| USB	| Universal Synchronous Bus |  
| UX	| User Experience |  
| WT	| Wavetool |  


***

## 2. OVERVIEW OF VSM WATCH  

- **Functional Roles of Watch**  
- **Firmware Architecture**  
    1. Firmware Development  
    2. Memory Layout  
    3. Bootloader	  
    4. Watch Application	  
    5. M2M2 Protocol in VSM Watch	  
        - M2M2 Message Passing – Header Structure	  
        - M2M2 Message Passing Implementation	  
    6. BLE Protocol in VSM Watch	  
    7. Timestamps	  
    8. Watch UX	  
    9. Lightweight File System (LFS)	      

***

## 3. CONFIGURATION AND SETTINGS  
- **Device Configuration Block (DCB)**    

***

## 4. FIRMWARE APPLICATIONS AND PACKET FORMAT  
- **Applications**   
    1. ADPD
        - AUTOMATIC GAIN CONTROL (AGC)  
    2. ADXL  
    3. Electrocardiogram (ECG)	
    4. Electro Dermal Activity (EDA)  
    5. Bio Impedance Activity (BIA)	
    6. Low Touch (LT) Application	
    7. System application	
- **Packet format**    

***

## 5. EMBEDDED ALGORITHMS ON WATCH  
- **Heart Rate Monitoring (HRM) algorithm**  
- **Pedometer algorithm**  

***

## 6. FAQs    
- **Watch Usage**	  
- **Battery**	  
- **NAND Flash**	  
- **Sensor/Bio-Medical Applications**	  
    - Accelerometer (ADXL)  
    - Photo Plethysmography (PPG)  

***  

[Return - Table of Contents](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-Firmware-Overview#table-of-contents)  
[Return - Top of the Page](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-Firmware-Overview)    
