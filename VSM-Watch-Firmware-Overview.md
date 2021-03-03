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

The study watch comes embedded with couple of algorithms, which process the raw data obtained from sensor applications to output certain vital sign parameter(s).  

- **Heart Rate Monitoring (HRM) algorithm**  
This algorithm measures heart rate using PPG/ADPD signal while removing the motion-based interference. It operates on a single channel PPG/ADPD signal, together with 3-axis accelerometer data to produce the heart rate. The algorithm is provided as a pre-built Cortex-M4 library along with header file. It is designed to work with PPG and accelerometer data at 50Hz.    

- **Pedometer algorithm**  
The pedometer algorithm processes the data from the accelerometer and determines the step count. Since the algorithm requires data at 25Hz, the incoming accelerometer data is decimated to get this rate.
  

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
