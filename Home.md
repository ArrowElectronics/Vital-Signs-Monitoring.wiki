
***
# Vital Signs Monitoring (VSM) Watch
***

**FEATURES**
* Vital signs monitoring platform
* Wearable battery powered platform
* Real-time live data view
* Data storage to flash memory for offline analyses
* Easy configuration

**DEVICES HOSTED IN THE VSM WATCH**
* nRF52840
* ADP5360
* ADXL362
* ADPD4100
* AD8233
* AD5940
* AD7156

**EVALUATION KIT CONTENTS**
* The VSM Watch
* A Charging Cradle
* A USB Type A to micro-USB cable
* Firmware Debug Board

**SOFTWARE NEEDED**
* VSM Wavetool


**GENERAL DESCRIPTION**  

The vital signs monitoring (VSM) watch, EVAL-HCRWATCH4Z, is a modular development, demonstration, and data collection platform for high performance vital signs monitoring applications based on Analog Devices, Inc. analog front ends and sensors.
It is a wearable, battery-powered device which enables the continuous monitoring and on-demand spot check measurement of photople¬thysmography (PPG), electrodermal activity (EDA, bioimpedance-based), skin temperature, electrocardiography (ECG, biopotential based), and motion/activity (based on a 3 axis accelerometer).
It allows for synchronized, multiparameter data storage on internal memory for later data retrieval and offline analysis and/or live monitoring on a PC (Windows® OS) or Android or iOS-based device.  

**PREPARING THE VSM WATCH**  

Before using the VSM Watch, proper preparations must be made. Ensure the battery of the watch is charged and the WaveTool program for PC is successfully installed. See the Powering Up the System for the First Time sections for installation instructions. The watch firmware must be upgraded using the VSM WaveTool.  

**CONDITIONS REGARDING THE USE OF THIS PRODUCT IN HEALTHCARE APPLICATIONS**  

This device design is being provided as-is without any express or implied representations or warranties of any kind and the use of this device shall impose no legal obligation on Analog Devices, Inc., and its subsidiaries, employees, directors, officers, servants, and agents. In addition, it is understood and agreed to that the device is not authorized for use in safety critical healthcare applications (such as life support) in which malfunction or failure of a product can be expected to result in personal injury or death. This device must not be used for diagnostic purposes. It must not be used with a defibrillator or other equipment that produces high voltages more than the supply rails on the evaluation board.  
This device is provided for evaluation and development purposes only. It is not intended for use as, or as part of, a product. Any use of the device in such applications is at your own risk and you shall fully indemnify Analog Devices, its subsidiaries, employees, directors, officers, servants and agents for all liability and expenses arising from such unauthorized usage. You are solely responsible for compliance with all legal and regulatory requirements connected to such use.  

***

## EVALUATION PLATFORM OVERVIEW

_Figure 1. Overview of ADI VSM Watch Platform_

_Figure 2. VSM Watch Expanded View_

_Figure 3. Connections and Buttons – Top of Watch_

_Figure 4. Connections and Buttons – Bottom of Watch_

_Figure 5. Connections and Buttons - Sides_

_Figure 6. Charging Cradle_

_Figure 7: Firmware Debug Board_

_Figure 8. Simplified Electrical Block Diagram_ 

***

## EVALUATION PLATFORM  

**OVERVIEW**  

The VSM Watch is a modular development, demonstration, and data collection platform for high performance vital signs monitoring applications based on Analog Devices analog front ends and sensors.  
The platform optimized electrical and mechanical design hosts all the required circuits to sense, condition, digitize, process, store, and wirelessly transmit real-time, vital sign related data. This platform does the following:  
* Minimizes the risks associated with a new electronic design  
* Minimizes the time to market for a new final product  
* Facilitates the evaluation of a wide range of Analog Devices solutions in a single battery-powered wearable ecosystem  
* Highlights and addresses the challenges associated with a wearable device  
* Allows the developer to focus on other added value tasks such as algorithm development and the overall firmware for engineering and scientific research and validation

This platform is NOT intended to do the following:  
* Act as the final product for a specific application  
* Demonstrate an application specific optimized design. Trade-offs have been made to allow platform flexibility

The evaluation platform kit contains the following items:  
* The VSM platform (the watch)  
* Charging Cradle  
* A USB Type A to micro-USB cable  
* Firmware Debug Board

_Figure 9. Box Contents_

The USB cable is used for the following purposes:  
1. Recharge the battery via the charging cradle (connecting the watch to a PC or wall adaptor)  
2. Upgrade the platform firmware (using the software tools provided and as explained in the Firmware Upgrade section)  
3. Download data stored in the internal flash memory for offline data analyses or other purposes
Only use the watch with the USB cable provided.  

**POWERING UP THE SYSTEM FOR THE FIRST TIME**  

The VSM Watch is shipped from the factory in an ultra-low-power shipment mode. To exit this power mode, place the watch into the cradle with connected USB cable providing power.  
Before using the watch for the first time, fully charge the battery by connecting the VSM Watch to a PC or wall adaptor using the USB cable provided. A firmware upgrade may be required. Details can be found in the Firmware Upgrade section.  

**WATER RESISTANCE**  

The watch is IP68 rated. Despite this rating, please exercise caution if showering, swimming, or doing any other activity with the VSM Watch that exposes it directly to moisture.  

**BLUETOOTH USB PC DONGLE (NRF52840)**  

The VSM Watch platform leverages an off-the-shelf Nordic BLE dongle for communicating wirelessly with a PC. The nRF52840 is available for purchase separately through multiple online vendors. Custom FW for this dongle can be found at https://www.nordicsemi.com/Software-and-tools/Development-Kits/nRF52840-Dongle  

_Figure 10. BLE USB PC Dongle (nRF52840)_  

**BUTTONS**  

Two buttons are found on the side of the watch. An explanation of their uses is found in the tables below.  

_Table 1. Button Descriptions_  

_Table 2. Button Usage in Watch App_  

_Table 3. Button Usage in Bootloader_  

**DISPLAY INDICATORS**  

_Starting Up_  


_Restart from any Page_  


_Main Page Interface_  

_Heart Rate Page_  

_Waveform Page_  

_Low Touch Page_  

_Setting Page_  

**SOFTWARE TOOLS**  

For information on the VSM Watch Software, please refer to the VSM Watch Software User Guide.














