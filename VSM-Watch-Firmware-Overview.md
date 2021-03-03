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

After a reset, the VSM Watch comes up with default configurations for all the sensors. There are default dcfg files (with Register settings) which are loaded on to the sensors when an application is started. This may be changed from Wavetool.  
&nbsp;  
When a DCB is present for an application, it will take precedence over the default firmware configuration. DCBs for each application can be manipulated using Wavetool. 

&nbsp;  
**Device Configuration Block (DCB)**    

Each deployment will likely require a unique configuration that is selected by the researchers such that the end users will receive the watches ready-to-go when turned on.  
&nbsp;  
For example, a deployment may require PPG and EDA only, while another deployment may require PPG, while a third may require PPG, ECG and Pedometer. In addition, the sensors may be tuned for each specific use case. It is important that for a specific deployment, the researchers be able to customize a group of watches. The watch has been designed to have a customizable start-up configuration.  
&nbsp;  
The watch APIs are defined by M2M2 commands. Hence, the configuration is defined by a series of M2M2 commands that will place the device into a desired state.
The term device configuration block (DCB) is used to refer to the device configuration of sensors as well as application configuration of bio-medical applications.
The general configuration block contains a series of M2M2 commands – this is used by the LT application.  
&nbsp;  
Other DCB blocks contain  
- the register address-value pairs   
    - ADI_DCB_ADPD4x00_BLOCK_IDX  
    - ADI_DCB_ADXL362_BLOCK_IDX  
    - ADI_DCB_AD7156_BLOCK_IDX   
- library configurations   
	- ADI_DCB_PPG_BLOCK_IDX  
	- ADI_DCB_EDA_BLOCK_IDX  
	- ADI_DCB_EDA_BLOCK_IDX  

The various DCB available in the firmware are:  

| DCB blocks used now |	DCB blocks that will be used in future |  
|:---|:---|  
| ADI_DCB_ADPD4x00_BLOCK_IDX | ADI_DCB_AD5940_BLOCK_IDX |  
| ADI_DCB_ADXL362_BLOCK_IDX | ADI_DCB_PEDOMETER_BLOCK_IDX |  
| ADI_DCB_PPG_BLOCK_IDX | ADI_DCB_TEMPERATURE_BLOCK_IDX |  
| ADI_DCB_ECG_BLOCK_IDX | ADI_DCB_WRIST_DETECT_BLOCK_IDX |  
| ADI_DCB_EDA_BLOCK_IDX | ADI_DCB_UI_CONFIG_BLOCK_IDX |  
| ADI_DCB_AD7156_BLOCK_IDX | ADI_DCB_USER0_BLOCK_IDX |  
| ADI_DCB_GENERAL_BLOCK_IDX | ADI_DCB_USER1_BLOCK_IDX |  
| |	ADI_DCB_USER2_BLOCK_IDX |  
| |	ADI_DCB_USER3_BLOCK_IDX |  

The DCB is based on the FDS library provided by the nRF5 SDK. 
For more information, refer:[Nordic Infocenter](https://infocenter.nordicsemi.com/index.jsp?topic=%2Fcom.nordic.infocenter.sdk5.v15.2.0%2Flib_fds.html&cp=7_5_2_3_55)    
&nbsp;  
The data content in each of the DCB blocks is different and dependent on the DCB block index. Each DCB block, has a DCB entry with WORD size of 4 bytes in size. Allowable maximum number of words in each DCB block is also different between the DCB block indices. DCB read, write, delete access is given to the user through WT. The template files for the DCB blocks maybe located in WT installation directory, “cfg/DCB_Config” path.

DCB block information is captured in the table below:  

| DCB blocks used now |	Data content | Maximum entries | Template DCB file name |  
|:---|:---|:---|:---|  
| ADI_DCB_ADPD4x00_BLOCK_IDX | register address-value pair | 58 | 	adpd4000_dcb.dcfg |  
| ADI_DCB_ADXL362_BLOCK_IDX | register address-value pair | 25 | 	adxl_dcb.dcfg |  
| ADI_DCB_PPG_BLOCK_IDX | PPG lcfg | 53 | ppg_dcb.lcfg |  
| ADI_DCB_ECG_BLOCK_IDX | ECG lcfg | 2 | ecg_dcb.lcfg |  
| ADI_DCB_EDA_BLOCK_IDX | EDA lcfg | 2 | eda_dcb.lcfg |  
| ADI_DCB_AD7156_BLOCK_IDX | register address-value pair | 20 | Not Available yet |     

&nbsp;  
_Table 2: DCB block information_  
Once a DCB block is written, it will be persistent between watch resets, until it is explicitly deleted. The application would work with DCB configuration, if available (default firmware configuration is overridden)   

DCB Settings option in WT provides the facility to Write/Read/Erase of DCB blocks.  
- Write DCB option lets to choose the DCB file to be written to the DCB block  
- Read DCB option reads the DCB block and saves it as a file  
- Erase option clears the DCB block, such that firmware default dcfg could be used thereafter.  

The DCB option from the Multiview of WT does the Write/Read/Erase of multiple blocks. Alert messages for DCB block present are provided by the WT for each of the applications.  

&nbsp;  

***

## 4. FIRMWARE APPLICATIONS AND PACKET FORMAT  


## **Applications**   

The study watch comes with several applications integrated. These can be sensor applications which produce raw sensor data, bio-medical applications which processes the raw sensor data and generate vital signs/activity parameters such as heart rate, step count, low-touch application or system control applications.   

### **1. ADPD**  

This is the optical sensor application using ADI’s ADPD4000/ADPD4100 sensor. It is configured to run in external sampling mode. Hence, based on the output data rate (ODR) set, it will be externally triggered by the MCU.  

1. Output Data Rate (ODR): Default - 50 Hz
     ODR tested – 12.5Hz, 25 Hz, 50 Hz, 100 Hz, 250 Hz, 300Hz, 400 Hz, 500Hz  
2. Slots: Out of 12 slots, first 6 slots (A to F) are enabled by default.  
Slot - D & Slot - E is configured to be used for temperature application and only channel-1 is enabled for it.  
Slot - F is configured to be used for PPG application with both channel-1 and channel-2 enabled.  
3. Following slots are used for each LED -  
    Slot – F: Green LED  
    Slot – G: Red LED  
    Slot – H: IR LED  
    Slot – I: Blue LED  
    For each of these slots, both the channels are enabled.  
4. LED Pulse Count: Default – 64 pulses set for each of the four LEDs.  

&nbsp;  
**AUTOMATIC GAIN CONTROL (AGC)**   

ADPD application includes the feature of automatic gain control (AGC) which helps in optimizing the ADPD signal. This feature is available for all the four LEDs - green, red, IR and blue. It involves collecting first 10 samples from both channel-1 and channel-2 of the configured slot(s) and optimizing the channel TIA gain and LED current for the slot(s). There is also an option for AGC recalibration, whenever user requires, which will recalculate and adjust the TIA gain and LED current of the LED slot(s), using a new set of 10 samples.  

### **2. ADXL**  

This is the motion detection application using ADI’s accelerometer ADXL362. It is configured to run in external sampling mode. Hence, based on the output data rate (ODR) set, it will be externally triggered by the MCU.   
1. Measurement Range – Default: +/-8g  
Other supported range: +/-2g, +/-4g
2. Output Data Rate (ODR) – Default: 50 Hz  
ODR tested – 12.5Hz, 25Hz, 50Hz, 100Hz, 200Hz, 400Hz

### **3. Electrocardiogram (ECG)**	

This is the ECG sensor application and it is responsible for configuring the AD5940 + AD8233 with certain configuration options.  
1.	SAMPLING FREQUENCY - This is specific to AD5940 application.
 Sampling frequencies tested - 100Hz, 200Hz, 300Hz, 400Hz, 500Hz, 1000Hz.  
2.	PGA Gain – This is specific to the AD5940 configuration
 PGA gain tested - 1, 1.5, 2  
3.	AFE Power Modes - Power Modes for AD5940 + AD8233 is tested - Low power mode.  

### **4. Electro Dermal Activity (EDA)**  

This is EDA skin impedance measurement application and it is responsible for configuring the AD5940 with certain configurable options. The default excitation frequency used is 100Hz while the sampling frequency is 400Hz.  
1.	Output Data Rate (ODR) - ODR of EDA to be set.
ODR tested – 4Hz,8Hz,16Hz,25Hz,30Hz  
2.	DFT Number - Number of frequency points/resolution of measurement.  
DFT points tested - 8,16,32  
If EDA Sampling frequency is set > 16, default DFT Number is 8.  
3.	Decimation Factor - Number of packets to be sent or effective sample rate of packets.  
 Decimation factors tested - Decimation factor of 1/2.  
4.	Dynamic Scaling - Auto scale Enable -> RTIA Auto Calibration Enable / Disable  
If RTIA Auto scale Enable  
    - Min scale -> Minimum scale of resistance to be calibrated.  
    - Max scale -> Maximum scale of resistance to be calibrated.    
    - Lprtiasel -> Resistance mid vale between Min and Max scales. Measurements are normally calibrated from Lprtiasel to max scale  

### **5. Bio Impedance Activity (BIA)**	

This is BIA body impedance measurement application and it is responsible for configuring the AD5940 with certain configurable options  
1.	Output Data Rate (ODR) - ODR of BIA to be set.
 ODR tested – 4Hz,8Hz,16Hz,20Hz,25Hz  
2.	PGA Gain - This is specific to the AD5940 configuration.
 PGA gain tested - 1, 1.5, 2   
3.	AFE Power Modes - Power Modes for AD5940 is tested -	Low power mode and High-power mode.   
4.	DFT Number - Number of frequency points/resolution of measurement.   
 Frequency tested points - 8192, 16384   
5.	Sine Frequency setting - Frequency Tested – 50KHz   

### **6. Low Touch (LT) Application**	

Low touch (LT) allows for a few unique features when using the watch. It essentially allows the watch to be preconfigured to automatically log specific data streams if the watch is on the user’s wrist – when it is off the wrist, the device will stop logging and then go to a lower power state.  
The LT application uses the cap sensor AD7156 for person/touch detection. The configuration of the AD7156 will be available either through a default configuration or a customer configuration – such that the device can be tuned to specific customer requirements.  
The LT application makes use of either the DCB block, ADI_DCB_GENERAL_BLOCK_IDX in the NOR flash or the USER_CONFIG.LOG present in the NAND Flash to run the preconfigured M2M2 commands upon person’s wrist detect ON and OFF. When both the DCB config as well as USER_CONFIG are present, the former config takes precedence.  
WT is to be used to write the LT configuration file – either the DCB file or the NAND config file onto the Watch. Deletion of the config file is also done with the tool. When Watch is turned ON, the Low Touch application also gets launched, if the config files are present. This means that with Wrist ON or Wrist OFF detected, LT logging also happens for the combination as put in the config files. LT application could be enabled or disabled from the LT application page on the Watch display.     
Currently the config files supported from the WT for LT application is for the various use-cases UC1,2,3,4,5 supported from the MultiView.   

### **7. System application**	

System application is a house keeping application in the Watch firmware. It sends out periodic battery information streams, has the system information along with BLE MAC address, is a place holder for low touch application – wherein it gets current status of all other sensor application and initiates the start or stop command sequence of Low Touch application. It also includes handling the control commands for setting power state of the watch, resetting the flash, resetting the watch, getting chip ID of various chips in the watch, entering bootloader mode, etc.  

## **Packet format**    

Each application/stream in the study watch has a different packet structure and it depends on the kind of data that is to be send out. The details of the packet structure are available in the interface files for each application/stream. The table below details the packet size of each application/stream.  

| Application | M2M2 Packet Size(bytes) | Sample Rate(Hz) | Samples/Packet | Bytes/second |  
|:---|:---|:---|:---|:---|   
| ADPD4K | 44 | 50 | 2 | 1100* |   
| ADPD4K | 44 | Above 50 | 6 | 733**  |   
| ADXL | 55 | 50 | 5 | 550 |   
| Syncppg | 72 | 50 | 4 | 900 |   
| PPG | 46 | 1 | 1 | 46 |   
| Temperature | 20 | 1 | 1 | 20 |   
| Pedometer | 23 | 1 | 1 | 23 |   
| ECG | 61 | 100 | 11 | 555 |   
| EDA | 61 | 4 | 6 | 41 |   
| BCM | 65 | 1 | 1 | 65 |   

_Table 3: Packet Format_

\* -> The rate given for ADPD4K is for one channel of one slot. The rate will increase linearly with increase in slots and channels.  
Eg: At 50Hz, for 2 channels of one slot, the rate will be 2200bytes/sec, while for two slots with both channels, it will be 4400bytes/sec.  
\** -> calculated for 100Hz  


| ADPD | ADXL | Syncppg | PPG | Temperature | Pedometer | ECG | EDA | BCM |   
|:---|:---|:---|:---|:---|:---|:---|:---|:---|   
| 50 | 50 | 50 | 50 | 1 | 25 | 100 | 4 | 20 |   
| 100 | 100 |  |  |  |  | 200 | 8 |  | 	
| 200 | 200 |  |  |  |  | 250 | 16 |  | 
| 250 | 400 |  |  |  |  | 300 | 25 |  | 
| 300 |  |  |  |  |  | 400 | 30	| 
| 400 |  |  |  |  |  | 500 |  | 
| 500 |  |  |  |  |  | 1000 |  |  
| 1000 |  |  |  |  |  |  |  |  | 						


_Table 4: Supported Sampling Rates (Hz)_


***

## 5. EMBEDDED ALGORITHMS ON WATCH  

The study watch comes embedded with couple of algorithms, which process the raw data obtained from sensor applications to output certain vital sign parameter(s).  

- **Heart Rate Monitoring (HRM) algorithm**  
This algorithm measures heart rate using PPG/ADPD signal while removing the motion-based interference. It operates on a single channel PPG/ADPD signal, together with 3-axis accelerometer data to produce the heart rate. The algorithm is provided as a pre-built Cortex-M4 library along with header file. It is designed to work with PPG and accelerometer data at 50Hz.    

- **Pedometer algorithm**  
The pedometer algorithm processes the data from the accelerometer and determines the step count. Since the algorithm requires data at 25Hz, the incoming accelerometer data is decimated to get this rate.
  

***

## 6. FAQs    


### **Watch Usage**	  

_**What are the steps to be followed when a connection failure to the watch is observed?**_   

The watch can be connected to a tool using either BLE or USB cable connection.   

**BLE connection:**   
Once the watch is reset, the tool tries to scan for BLE devices and gives a list of the MAC ID of various watches in the vicinity. The user must select the right MAC ID of their watch to complete the connection. If the user is not sure of the MAC ID, then the watch can be reset when one of the MAC IDs from the list will be removed. Once the watch comes of reset, its MAC ID will be displayed. The user can see the MAC ID of the Watch from LCD Display, by going to **Settings page -> MAC Address** page. The user can then connect to this MAC ID.   

**USB connection:**   
The user must connect the USB micro cable to establish an USB connection to the watch. Check the COM port that is identified with this connection using a HyperTerminal such as Tera Term or by observing the new COM port displayed in **Device Manager -> Ports (COM & LPT)** of the host machine. The user must select this COM port from the list of COM ports displayed by the Application Wavetool.  

_**If the log file is corrupted while streaming, then what should be done?**_

Try to retrieve the file again but ensure that the host machine is not doing any other task during streaming. 

_**How can the watch be shut down using the buttons?**_ 

From LCD Display, navigate to **Settings page -> Power Off** page, press **Select** button and then navigate to **Yes or No** for confirming. Press **Select** button once more.

&nbsp;  

### **Battery**  
	  
_**How long the watch must be charged?**_   
Before using the watch for the first time, it must be charged for approximately 1 hour for the battery to get fully charged.   

&nbsp;  

### **NAND Flash**	  

_**What is the maximum size allowed to store in NAND flash?**_   
The NAND Flash has a storage capacity of 512MB. The maximum effective size for data files storage is 511MB. The initial 1MB is used for storing certain system level parameters and information.  

_**How long can we log the data into flash?**_  
The amount of time that data can be logged to flash depends on the application(s).  
The table below shows the time for few of the applications (assuming the battery is being charged).  

&nbsp;  
| Application(s)/User-Case | Time (hrs) |    
|:---|:---|  
| Use-case1 (ADPD@500Hz, ADXL@50Hz, Temp@1Hz) | 18.83 |   
| Use-case2 (ADPD@100Hz, ADXL@50Hz, EDA@30Hz, Temp@1Hz) | 63.55 |   
| Use-case3 (ADPD@100Hz, ADXL@50Hz, ECG@250Hz, Temp@1Hz) | 43.48 |   
| Use-case4 (PPG@50Hz, ADXL@50Hz, ECG@1000Hz, Temp@1Hz) | 22.86 |   
| Use-case5 (ADPD4k @100Hz from Slot F,G,H,I - 2 Channel Data) | 25.37 |   
| ADPD@50Hz – one slot and single channel | 135.31 |   
| ADPD@100Hz – one slot and single channel | 202.96 |   
| ECG@100Hz | 268.40 |   
| EDA@30Hz | 488 | 
  
&nbsp;  
_Table 5: NAND Flash Usage_
&nbsp;  

_**What is the maximum number of files that can be stored on the NAND Flash?**_   

The maximum number of files that can be stored on the NAND Flash is 63. This is irrespective of the space left on the NAND Flash. In case of Low touch, this limit includes the configuration file also, i.e 62 data files + 1 configuration file.   

_**How are the filenames on the NAND flash created?**_   

The current file system uses 8.3 naming. This limits the length of the possible filename.   
File naming convention for NAND logging is: 31-12-2012 23:59:59 - MMDDTIME <2B2B4B>, we get new file named every 10 seconds. Unit value for seconds was neglected to get unique time values in hex within 4byte.  

_**Can a log file be removed from a list of log files on the NAND Flash?**_   
A single log file on the NAND Flash cannot be removed. Instead the NAND Flash can be formatted to remove all log files on it.  

_**How can the user inject a subject ID in the log?**_   

There is a provision in tools in the logging panel for the user to enter a 16-character subject ID which will be prefixed with a fixed key ID. This can be found at the start of the CSV log. The user can differentiate a log among a set of logs using this unique ID.  

&nbsp;  

### **Sensor/Bio-Medical Applications**	  

####  **Accelerometer (ADXL)**  

_**What is the measurement unit for accelerometer raw data (seen in Tools View) and the converter/multiplier to convert accelerometer raw data into unit m/s2 (9.8g)?**_  

The ADXL 362 gives results directly in ‘g’. It has options to be configured in +/- 2g, +/- 4g or +/- 8g. And with the resolution and the value obtained from acceleration (say A) it can be converted to m/s2 as shown in table below, where value in m/s2 is obtained as (A * Resolution * 9.8)  

| Range | Resolution | Value in m/s2 |   
|:---|:---|:---|
| +/-8g (Default on ADXL View) | 4mg/LSB | 	A * 0.004 *9.8 |   
| +/-4g | 2mg/LSB | A * 0.002 *9.8 |    
| +/-2g | 1mg/LSB | A * 0.001 *9.8 |   

&nbsp;  
_Table 6: Accelerometer ADXL362 range_
&nbsp;  

#### **Photo Plethysmography (PPG)**   

_**How is the PPG and acceleration data synchronized?**_   

The PPG sensor (ADPD) and the acceleration sensor (ADXL) are synchronized by hardware on the PPG application. The PPG algorithm requires the same sampling frequency on both devices to perform properly under motion conditions.   
The ADPD and ADXL devices are configured to run in external sampling mode. The MCU triggers both the devices based on the ODR configured. Since the trigger pulses are generated from a single clock source, both are synchronized. ADPD and ADXL are also tested for synchronization when they are integer multiples of the source clock.  
ADPD has been tested at ODR values of 12.5,25,50,100,250,300,400,500 and 1000Hz.  
ADXL has been tested at ODR values of 12.5,25,50,100,200,400Hz 

***  

[Return - Table of Contents](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-Firmware-Overview#table-of-contents)  
[Return - Top of the Page](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-Firmware-Overview)    
