# VSM WATCH USER GUIDE  
  
  
***  
  

## Table of Contents
1. [Introduction]()	  
    - Purpose	  
    - Scope	  

2. [Hardware]()	  
    - Watch Connections	  
        - Boot mode Buttons	  
    - Nordic BLE Dongle Setup	  

3. [Quick Start Guide]()	  
    1. Updating Firmware	  
    2. Connecting to the Watch	  
        - Connecting using USB (Cradle)	  
        - Connecting using BLE	  
    3. Running the PPG View	  
    4. Multiview Application	  
        - Configuring Use-cases for the Multiview	  
        - Running Use-cases for the Multiview	  
        - Configuring Settings for the Applications  Multiview	  
    5. AWT Extension Modules	  
    6. Logging Data in Local Files	  
    7. NAND Flash Logging	  
        - Logging in NAND Flash	  
        - Retrieving data from NAND Flash	  

4. [FAQs]()	  
    - What happens when a connection fails?	  
    - Can I stream data when NAND flash logging is enabled?
    - How do I change the Filter settings in JSON file?	  

5. [Terminology]()	  

6. [References]()	  
  
  
***
  
  
## 1. INTRODUCTION	  

ADI VSM watch is a product designed to showcase the capabilities of the sensors for measuring the vital signs monitoring.  

_Figure 1: VSM Watch Framework_ (to be added)

**Purpose**  

This purpose of this document is to explain the steps to connect and run the watch to analyze the VSM application data using the Wavetool Software.  

**Scope**  

The different sections covered in this document are:  
- Hardware Connections  
- Quick start guide to run PPG application  
- Quick start guide to run multiple applications  
- FAQs  

.    
***
  

## 2. HARDWARE	  

Please refer to the product datasheet for detailed hardware information. The watch comes with a charging cradle – with micro USB charging capability.

_Figure 2: Watch with charging cradle_ (to be added)


**Watch Connections**  
- **Boot mode Buttons**  
    _Figure 3: Navigate and Action Buttons_ (to be added)

**Nordic BLE Dongle Setup**  

To connect the watch in the Wavetool software using BLE the user needs to program the nRF52840 Dongle. Please follow the steps below to program the BLE dongle to be discovered as a COM port in Wavetool.  

1. Install nRfConnect from the given link - 
https://www.nordicsemi.com/Software-and-tools/Development-Tools/nRF-Connect-for-desktop - Download the latest version for Windows.

2. Install the Programmer and open the Programmer  
_Figure 4: nRF Connect App_

3. Plug in the BLE dongle and put the device in Boot mode by pressing the black button as shown in the figure. A LED will start blinking red.  
_Figure 5: Nordic BLE Dongle_  

4. Select the dongle via the nRF Connect Programmer  
_Figure 6: Connecting the BLE Dongle in Boot mode_  

5. Add HEX file from the path – <WAVETOOL_INSTALL_FOLDER> \etc\BLEDongle\ADIBLEDongle_S140.hex  

6. Write the firmware to the dongle. The messages as shown in the figure below will indicate the completion of the firmware update.  
_Figure 7: Firmware Update Completion_  

7. Unplug and re-plug the dongle.  



.  
  
***
  

## 3. QUICK START GUIDE	  

**1. Updating Firmware**

**2. Connecting to the Watch**

- **Connecting using USB (Cradle)**	  

- **Connecting using BLE**	  

**3. Running the PPG View**  

**4. Multiview Application**  


- **Configuring Use-cases for the Multiview**	  

- **Running Use-cases for the Multiview**	  
 
- **Configuring Settings for the Applications  Multiview**	  

**5. AWT Extension Modules**  

**6. Logging Data in Local Files**  

**7. NAND Flash Logging**  

- **Logging in NAND Flash**	  

- **Retrieving data from NAND Flash**	  


.  
.  
.    

  
***
  

## 4. FAQS  

_Q. What happens when a connection fails?_  
_Q. Can I stream data when NAND flash logging is enabled?_  
_Q. How do I change the Filter settings in JSON file?_  	  

.  

  
***
  

## 5. TERMINOLOGY	  

  
***
  

## 6. REFERENCES	  

  
***

.  

[Return - Table of Contents](https://www.google.com)  
[Return - Top of the Page](https://www.google.com)    
