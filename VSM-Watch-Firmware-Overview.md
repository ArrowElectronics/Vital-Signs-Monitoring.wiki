# VSM WATCH FIRMWARE OVERVIEW  
    
***  

### Table of Contents

1. [Introduction](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-Firmware-Overview#1-introduction)   
&emsp;1.1 [Purpose](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-Firmware-Overview#-11-purpose)    
&emsp;1.2 [Scope](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-Firmware-Overview#-12-scope)    
&emsp;1.3 [References](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-Firmware-Overview#-13-references)    
&emsp;1.4 [Acronyms](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-Firmware-Overview#-14-acronyms)   
&emsp;1.5 [SLA Terms and Conditions](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-Firmware-Overview#-15-sla-terms-and-conditions)     
   
2. [Overview of VSM Watch](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-Firmware-Overview#2-overview-of-vsm-watch)   
&emsp;2.1 [Functional Roles of Watch](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-Firmware-Overview#21-functional-roles-of-watch)  
&emsp;2.2 [Firmware Architecture](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-Firmware-Overview#22-firmware-architecture)   
&emsp;&emsp;2.2.1 [Firmware Development](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-Firmware-Overview#221-firmware-development)  
&emsp;&emsp;2.2.2 [Memory Layout](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-Firmware-Overview#222-memory-layout)   
&emsp;&emsp;2.2.3 [Bootloader](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-Firmware-Overview#223-bootloader)	  
&emsp;&emsp;2.2.4 [Watch Application](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-Firmware-Overview#224-watch-application)	  
&emsp;&emsp;2.2.5 [M2M2 Protocol in VSM Watch](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-Firmware-Overview#225-m2m2-protocol-in-vsm-watch)	  
&emsp;&emsp;&emsp;2.2.5.1 [M2M2 Message Passing – Header Structure](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-Firmware-Overview#2251-m2m2-message-passing--header-structure)    	  
&emsp;&emsp;&emsp;2.2.5.2 [M2M2 Message Passing Implementation](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-Firmware-Overview#2252-m2m2-message-passing-implementation)	  
&emsp;&emsp;2.2.6 [BLE Protocol in VSM Watch](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-Firmware-Overview#226-ble-protocol-in-vsm-watch)  	  
&emsp;&emsp;2.2.7 [Timestamps](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-Firmware-Overview#227-timestamps)  	  
&emsp;&emsp;2.2.8 [Watch UX](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-Firmware-Overview#228-watch-ux)  	  
&emsp;&emsp;2.2.9 [Lightweight File System (LFS)](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-Firmware-Overview#229-lightweight-file-system-lfs)   	      
  
3. [Configurations and Settings](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-Firmware-Overview#3-configuration-and-settings)    
&emsp;&emsp;3.1.1 [Device Configuration Block (DCB)](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-Firmware-Overview#311-device-configuration-block-dcb)   
  
4. [Firmware Applications and Packet format](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-Firmware-Overview#4-firmware-applications-and-packet-format)    
&emsp;4.1 [Applications](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-Firmware-Overview#41-applications)  
&emsp;&emsp;4.1.1 [ADPD](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-Firmware-Overview#411-adpd)   
&emsp;&emsp;&emsp;4.1.1.1 [AUTOMATIC GAIN CONTROL (AGC)](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-Firmware-Overview#4111-automatic-gain-control-agc)       
&emsp;&emsp;4.1.2 [ADXL](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-Firmware-Overview#412-adxl)     
&emsp;&emsp;4.1.3 [Electrocardiogram (ECG)](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-Firmware-Overview#413-electrocardiogram-ecg)	  
&emsp;&emsp;4.1.4 [Electro Dermal Activity (EDA)](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-Firmware-Overview#414-electro-dermal-activity-eda)     
&emsp;&emsp;4.1.5 [Bio Impedance Activity (BIA)](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-Firmware-Overview#415-bio-impedance-activity-bia)	  
&emsp;&emsp;4.1.6 [Low Touch (LT) Application](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-Firmware-Overview#416-low-touch-lt-application)  
&emsp;&emsp;&emsp;4.1.6.1 [LT Application Trigger Method](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-Firmware-Overview#4161-lt-application-trigger-method)  
&emsp;&emsp;&emsp;4.1.6.2 [LT Config file creation](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-Firmware-Overview#4161-lt-config-file-creation)        
&emsp;&emsp;&emsp;4.1.6.3 [Wrist on/off detection in Mode 0](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-Firmware-Overview#4162-wrist-onoff-detection-in-mode-0)   
&emsp;&emsp;&emsp;4.1.6.4 [LT app in bootup sequence](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-Firmware-Overview#4163-lt-app-in-bootup-sequence)    
&emsp;&emsp;&emsp;4.1.6.5 [LT Application Tuning for Mode 0](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-Firmware-Overview#4164-lt-application-tuning-for-mode-0)      
&emsp;&emsp;4.1.7 [System application](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-Firmware-Overview#417-system-application)   	   
&emsp;4.2 [Packet format](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-Firmware-Overview#42-packet-format)      
   
5. [Embedded Algorithms on Watch](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-Firmware-Overview#5-embedded-algorithms-on-watch)    
&emsp;5.1 [Heart Rate Monitoring (HRM) algorithm](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-Firmware-Overview#51-heart-rate-monitoring-hrm-algorithm)    
&emsp;5.2 [Pedometer algorithm](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-Firmware-Overview#52-pedometer-algorithm)    
&emsp;5.3 [Signal Quality Index (SQI) algorithm](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-Firmware-Overview#53-signal-quality-index-sqi-algorithm)  
&emsp;5.4 [AGC](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-Firmware-Overview#53-AGC)  
&emsp;&emsp;5.4.1 [Static AGC](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-Firmware-Overview#53-static-AGC)  
&emsp;&emsp;5.4.2 [Dynamic AGC](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-Firmware-Overview#53-dynamic-AGC)       
&emsp;5.5 [ECG Heart Rate algorithm](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-Firmware-Overview#54-ecg-heart-rate-algorithm)      
      
6. [FAQs](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-Firmware-Overview#6-faqs)    
&emsp;6.1 [Watch Usage](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-Firmware-Overview#61-watch-usage)	  
&emsp;6.2 [Battery](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-Firmware-Overview#62-battery)  	  
&emsp;6.3 [NAND Flash](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-Firmware-Overview#63-nand-flash)  	  
&emsp;6.4 [Sensor/Bio-Medical Applications](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-Firmware-Overview#64-sensorbio-medical-applications)  	    
&emsp;&emsp;6.4.1 [Accelerometer (ADXL)](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-Firmware-Overview#641-accelerometer-adxl)     
&emsp;&emsp;6.4.2 [Photo Plethysmography (PPG)](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-Firmware-Overview#642-photo-plethysmography-ppg)    
  
***

## 1. INTRODUCTION  
ADI VSM watch is a product designed to showcase the capabilities of the sensors for measuring the vital signs monitoring.  

### &emsp; 1.1 Purpose    
&emsp; This is a live document is to give an insight into the firmware configurations and settings of the ADI Watch.  

### &emsp; 1.2 Scope     
&emsp; The different sections covered in this document are:   
&emsp; - [Overview of VSM watch]()     
&emsp; - [Configurations and Settings]()     
&emsp; - [Firmware Applications and Packet Format]()     
&emsp; - [FAQs]()   

### &emsp; 1.3 References    

| **Section** | **Document Name** |
| :--- | :--- |
| BLE NUS | [NordicNUS](https://infocenter.nordicsemi.com/topic/com.nordic.infocenter.sdk5.v15.2.0/index.html) |

### &emsp; 1.4 Acronyms     

| **Short Name** | **Abbreviations** |
| :--- | :--- |
| ADI	| Analog Devices Inc |  
| API	| Application Processing Interface |  
| BLE	| Blue Tooth Low Energy |  
| BSP 	| Board Support Package |  
| DFU	| Device Firmware Upgrade |  
| DCB	| Device Configuration Block |  
| DCFG	| Device Configuration |  
| ECG	| Electrocardiogram |  
| EDA	| Electro Dermal Activity |  
| FW	| Firmware |  
| LCD	| Liquid Crystal Display |  
| LCFG	| Library Configuration |  
| LT	| Low Touch |  
| M2M2	| Machine to Machine Version2 |  
| NUS	| Nordic UART Service |  
| OTA	| Over The Air |  
| PPG	| Photo Plethysmography |  
| USB	| Universal Synchronous Bus |  
| UX	| User Experience |  
| AWT	| Applications Wavetool |  


### &emsp; 1.5 SLA Terms and Conditions         

#### _SOFTWARE LICENSE AGREEMENT:_
#### BY DOWNLOADING, REPRODUCING, DISTRIBUTING OR OTHERWISE USING THE SOFTWARE, YOU AGREE TO BE BOUND BY THE TERMS AND CONDITIONS SET FORTH IN THE PROVIDED SOURCE CODE SOFTWARE LICENSE AGREEMENT. IF YOU DO NOT AGREE TO ALL OF THE TERMS AND CONDITIONS, YOU MUST NOT DOWNLOAD, INSTALL OR OTHERWISE USE THE SOFTWARE  DOWNLOADING, REPRODUCING, DISTRIBUTING OR OTHERWISE USING THE SOFTWARE CONSTITUTES ACCEPTANCE OF THIS LICENSE. THE SOFTWARE MAY NOT BE USED EXCEPT AS EXPRESSLY AUTHORIZED UNDER THIS LICENSE.

&ensp;
&ensp;

***

## 2. OVERVIEW OF VSM WATCH  


### &emsp;2.1 Functional Roles of Watch    

Figure 1 illustrates the main functional roles of the watch.   
![Figure 1: Functional roles of the watch](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/blob/main/Wiki/Images/Figure1Functionalrolesofthewatch.png)   
_Figure 1: Functional roles of the watch_    

### &emsp;2.2 Firmware Architecture    

#### &emsp;2.2.1 Firmware Development     
_**nRF5_SDK_15.2.0**_ and _**FreeRTOS V10.0.0**_ source code is being used for the firmware development.  
**_"[SEGGER Embedded Studio for ARM Release 4.12 Build 2018112601.37855 Windows x64](https://www.segger.com/downloads/embedded-studio/Setup_EmbeddedStudio_ARM_v412_win_x64.exe)"_** is used for developing the Watch application binary.  

For developer testing of the commands provided to the tools from the Watch, a command line interface using **_Python 2.7_** version is used. (the 32-bit is tested, 64-bit version might have some dependency problems so it is highly recommended to use 32-bit version)   
The Watch Firmware is comprised of the bootloader, watch application and BLE Softdevice.   

#### &emsp;2.2.2 Memory Layout    

![Figure 2: NOR Flash Memory Layout](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/blob/main/Wiki/Images/Figure2NORFlashMemoryLayout.png)    
_Figure 2: NOR Flash Memory Layout_   

 
The internal NOR Flash of the nRF52840 is divided as shown in Figure 2 to host the Bootloader, Watch application and the SoftDevice for BLE protocol stack.  

#### &emsp;2.2.3 Bootloader  	  

The bootloader starts the Watch application that is located at a specific place in memory and initializes the device before the application is started. The most important feature provided by the bootloader module is the Device Firmware Update (DFU) functionality. Major features of DFU are:  
- Updating the application, SoftDevice and bootloader  
- Updates from authenticated source (signed updates)  
- Various transports: (BLE, USBD)  


#### &emsp;2.2.4 Watch Application  	  

The Watch application is developed using the nRF52 SDK framework, having FreeRTOS and using the Softdevice BLE stack. The watch firmware architecture is shown in Figure 3.   

![Figure 3: Firmware architecture](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/blob/main/Wiki/Images/Figure3Firmwarearchitecture.png)   
_Figure 3: Firmware architecture_     

The watch application is based on FreeRTOS operating system with BSP and libraries provided by nRF SDK 15.2.0 version. The nRF52840 ARM Cortex M4 core interacts with the sensors, external NAND Flash and has BLE & USB interfaces for data communication with the PC and mobile applications. The watch application comprises of system, biomedical and raw sensor applications. It has a lightweight filesystem (LFS) to manage the log file collection to the NAND Flash. The watch has the option to store application specific Device Configuration Block (DCB) within internal NOR Flash of nRF52840.   

The interaction of the Watch application internals with the external Tools is as shown in Figure 4.   

The Watch interacts with ADI’s evaluation tool “Application Wave Tool” which supports connecting the Watch to the tool either via USB or BLE. The Watch can also be evaluated using iOS application provided by ADI. The CLI utility is used by the developers for developer level testing of the Watch. Using the external tools, the supported applications may be started to view the graphs or log collection maybe started/stopped/retrieved.    

![Figure 4: Tools and SW Interaction](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/blob/main/Wiki/Images/Figure4ToolsandSWInteraction.png)    
_Figure 4: Tools and SW Interaction_   

Watch application firmware uses FreeRTOS Framework with ADXL, ADPD4x00, PPG, ECG, EDA, BCM, USBD CDC ACM, BLE and Post Office as FreeRTOS tasks. Post Office task is a routing task, which routes the M2M2 packets coming from external tools correctly to the intended internal task. The external M2M2 packets are handled by the USB or BLE Tasks according to the medium used for communication.  


#### &emsp;2.2.5 M2M2 Protocol in VSM Watch  	  

M2M2 stands for Machine to Machine Messaging Version2. This is a protocol from ADI designed to enable embedded systems to use the “micro-kernel” and “micro-services” system design architectures with minimal overhead and footprint. With this the system is broken up into well-defined applications, which are designed and implemented to be completely independent of each other.   

Applications interact by passing messages:      
&emsp;1. Point-to-point messages   
&emsp;2. Publish-subscribe messages     


#### &emsp;&emsp;2.2.5.1 M2M2 Message Passing – Header Structure	  

M2M2 protocol uses an 8-byte UDP-style header (does NOT use a UDP stack). This has a variable length data field and the applications define their own payloads.  

![Figure 5: M2M2 header structure](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/blob/main/Wiki/Images/Figure5M2M2headerstructure.PNG)
_Figure 5: M2M2 header structure_   


All applications have an M2M2 address and packets are dynamically routed between applications - and across machines - based on addresses. Each application stream also has an address.  

#### &emsp;&emsp;2.2.5.2 M2M2 Message Passing Implementation   	

M2M2 provides two entities used to perform message passing.    
&emsp;1. Post Office - Provides message routing within a processor
&emsp;&emsp;a. Messages are routed directly from one application to another   
&emsp;&emsp;b. The message itself is not copied, a pointer is passed instead  

![Figure 6: Point to point M2M2 Messaging using Post Office](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/blob/main/Wiki/Images/Figure6PointtopointM2M2MessagingusingPostOffice.png)    
_Figure 6: Point to point M2M2 Messaging using Post Office_     


&emsp;2. Mailbox - Provides many-to-many publish-subscribe messaging  
&emsp;&emsp;a. Messages are sent by one or more “producer” applications to one or more “consumer” application  
&emsp;&emsp;b. Message flow is one-way   
&emsp;&emsp;c. “Producer” applications send messages to a mailbox   
&emsp;&emsp;d. Consumer applications send a message to the Post Office requesting that they be subscribed to a mailbox   
&emsp;&emsp;e. “Consumer” applications receive asynchronous messages from the mailbox   

![Figure 7: Publish-Subscribe M2M2 Messaging using Mailbox](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/blob/main/Wiki/Images/Figure7Publish-SubscribeM2M2MessagingusingMailbox.png)    
_Figure 7: Publish-Subscribe M2M2 Messaging using Mailbox_    

Figure 8 illustrates how Watch application interacts with WT or a customer application developed using the Watch SDK and M2M2 messaging protocol.   

![Figure 8: Interaction of Watch applications with WT/SDK using M2M2 messaging](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/blob/main/Wiki/Images/Figure8InteractionofWatchapplicationswithWTorSDKusingM2M2messaging.png)    
_Figure 8: Interaction of Watch applications with WT/SDK using M2M2 messaging_    
    

#### &emsp;2.2.6 BLE Protocol in VSM Watch  	  

The study watch uses the SoftDevice – s140 from Nordic SDK, which is a precompiled and linked binary image implementing Bluetooth 5 Low Energy protocol stack for nRF52 series of SoCs. The Watch application uses the serial port emulation over BLE and includes the Nordic UART Service (NUS).   
The Maximum BLE data throughput achieved from the Watch is 12 KB/sec at 10 meters.    

To improve the performance throughput of the BLE connection and characterize the stable data rate, following parameters were changed in Study Watch firmware:    
- BLE GAP data length: 251 (earlier it was 27) The SoftDevice handler will configure the stack with these parameters   
- BLE Tx and Rx PHY: BLE_GAP_PHY_2MBPS (earlier it was BLE_GAP_PHY_AUTO)   
- BLE Connection Interval: 7.5ms (earlier min and max connection interval was 10 and 40 ms). Now both min and max are set to 7.5ms and 35 respectively.   
- BLE_COMMON_OPT_CONN_EVT_EXT option set to one, which is the parameter for enabling extended connection events   

Following changes were made to the **BLE Dongle**:   
- BLE scan max connection interval: 7.5ms   
- BLE scan min connection interval: 7.5ms   
- BLE GAP data length: 251 (earlier it was 27) The SoftDevice handler will configure the stack with these parameters   
- BLE_COMMON_OPT_CONN_EVT_EXT option set to one, which is the parameter for enabling extended connection events   

In BLE Tx path in firmware, packet combining is enabled upon entering the high data rate mode. High data rate mode is decided when the first STREAM_SUBSCRIBE response is detected within packet to be sent out. High data rate mode exit happens when last STREAM_UNSUBSCRIBE response from packet to be sent out is received. As of now, MAX_TX_PKT_COMB_CNT is 4 in high data rate mode and MIN_TX_PKT_COMB_CNT is 1 otherwise. The idea of packet combining is to make sure that the buffer submitted to ble_nus_data_send() api is used maximally, otherwise NRF_ERROR_RESOURCES was seen.  

#### &emsp;2.2.7 Timestamps  	  

Timestamps used in firmware serve the following purposes:   
- Synchronization of data from multiple streams   
- Synchronization of data with external sources   
- Extraction of wall clock and calendar for samples   
- Comparing the HR and other parameters with the reference devices   

The resolution of timestamp is 0.03125ms but this value is divided by 32 to view it in 1ms resolution. This doesn’t lose the precision as the timestamp is in double precision value.   
The timestamp tick starts from 1st January 2000. All the reference devices’ ticks also correspond to this date or can be made to correspond to this date as it is standard practice.  

**Note:** The tool has been modified in such a way that the timestamp information is in UTC time zone irrespective of whether the date and time is in UTC or local time zone. The UTC offset is used for this purpose.  


#### &emsp;2.2.8 Watch UX  	  

The Watch UX can be used to view current status of the system such as battery status, NAND Flash used space, logging status and view waveforms.   
Customization of existing pages maybe done from the Watch application’s source code structure, which is organized as shown below:   

![Figure 9: Watch UX Source code directory structure](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/blob/main/Wiki/Images/Figure9WatchUXSourcecodedirectorystructure.png)     
_Figure 9: Watch UX Source code directory structure_    

Latest Watch UX design document would be captured as ADI_UX_xxxxxx_xx.x.pdf document available in the above directory path. To customize any page in Watch Display, one can go to the page/ folder and edit the page_xxx.c file.  

#### &emsp;2.2.9 Lightweight File System (LFS)   

Light weight file system (LFS) is implemented for logging purposes, maintain records of files created in Table of Contents (TOC) block, and it also enables the download of logs. LFS uses 1MB of flash to store file version, footprint, configuration files for low touch and stored file information. The blocks on the NAND flash is organized as   

| Block0 | Block1 | Block2 | Block3 | Block4 | Block5 | ----- | ------- | Block2047 |    
|:---|:---|:---|:---|:---|:---|:---|:---|:---|   
| RESERVED BLOCK | TOC BLOCK | CFG BLOCK | TMP BLOCK | DATA BLOCK | DATA BLOCK | DATA BLOCK | DATA BLOCK | DATA BLOCK |       
| Stores the LFS version and revision | Stores information on data files and bad blocks | Configuration Files | Used as temporary block during block erasure and update | Log data | Log data | Log data | Log data | Log data |   


Current version of LFS implements   
- Circular buffer to write/erase data.   
    - This helps to evenly spread writing/erasing throughout flash, thus minimizing write/erase cycles for area of flash.  
    - Circular buffer pointers hold previous written page/erased block information which helps in minimizing traversal times in finding good area to write resulting in improved writing efficiency.  
- Bad block management   
    - Holds list of bad blocks   
    - Used to skip writing/erasing area whenever bad block is found from list.    
    - List is dynamically updated when write/erase to area fails.   
    - This implementation avoids accessing of drivers for each area before writing to check bad block, thus minimizing read time, and improving writing/erasing efficiency.  

**Note:** If the contents in TOC block gets corrupted (which is a remote chance), then users can request for a watch recovery firmware from ADI through [healthcare-support@analog.com](mailto:healthcare-support@analog.com). The contents of the NAND flash will be erased by this recovery firmware and a new block will be assigned as TOC block.   



***

## 3. CONFIGURATION AND SETTINGS  

After a reset, the VSM Watch comes up with default configurations for all the sensors. There are default dcfg files (with Register settings) which are loaded on to the sensors when an application is started. This may be changed from Wavetool.  
&nbsp;  
When a DCB is present for an application, it will take precedence over the default firmware configuration. DCBs for each application can be manipulated using Wavetool. 

&nbsp;  

#### &emsp;3.1.1 Device Configuration Block (DCB)      

Each deployment will likely require a unique configuration that is selected by the researchers such that the end users will receive the watches ready-to-go when turned on.  
&nbsp;  
For example, a deployment may require PPG and EDA only, while another deployment may require PPG, while a third may require PPG, ECG and Pedometer. In addition, the sensors may be tuned for each specific use case. It is important that for a specific deployment, the researchers be able to customize a group of watches. The watch has been designed to have a customizable start-up configuration.  
&nbsp;  
The watch APIs are defined by M2M2 commands. Hence, the configuration is defined by a series of M2M2 commands that will place the device into a desired state.
The term device configuration block (DCB) is used to refer to the device configuration of sensors as well as application configuration of bio-medical applications.
The general configuration block contains a series of M2M2 commands – this is used by the LT application.  
&nbsp;  
Other DCB blocks contain  
a. the register address-value pairs   
    - ADI_DCB_ADPD4x00_BLOCK_IDX  
    - ADI_DCB_ADXL362_BLOCK_IDX  
    - ADI_DCB_AD7156_BLOCK_IDX   
b. library configurations   
	- ADI_DCB_PPG_BLOCK_IDX  
 	- ADI_DCB_EDA_BLOCK_IDX
   	- ADI_DCB_EDA_BLOCK_IDX
	- ADI_DCB_LT_APP_LCFG_BLOCK_IDX  

The various DCB available in the firmware are:  

| DCB blocks used now |	DCB blocks that will be used in future |  
|:---|:---|  
| ADI_DCB_ADPD4x00_BLOCK_IDX | ADI_DCB_AD5940_BLOCK_IDX |  
| ADI_DCB_ADXL362_BLOCK_IDX | ADI_DCB_PEDOMETER_BLOCK_IDX |  
| ADI_DCB_PPG_BLOCK_IDX | ADI_DCB_TEMPERATURE_BLOCK_IDX |  
| ADI_DCB_ECG_BLOCK_IDX | ADI_DCB_UI_CONFIG_BLOCK_IDX |  
| ADI_DCB_EDA_BLOCK_IDX | ADI_DCB_USER0_BLOCK_IDX |  
| ADI_DCB_AD7156_BLOCK_IDX | ADI_DCB_USER1_BLOCK_IDX |  
| ADI_DCB_GENERAL_BLOCK_IDX | ADI_DCB_USER2_BLOCK_IDX |  
| ADI_DCB_LT_APP_LCFG_BLOCK_IDX | ADI_DCB_USER3_BLOCK_IDX |    

The DCB is based on the FDS library provided by the nRF5 SDK. 
For more information, refer:[Nordic Infocenter](https://infocenter.nordicsemi.com/topic/com.nordic.infocenter.sdk5.v15.2.0/index.html)    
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
| ADI_DCB_LT_APP_LCFG_BLOCK_IDX | LT App lcfg | 5 | lt_app_lcfg_dcb.lcfg |    

&nbsp;  
_Table 2: DCB block information_  
Once a DCB block is written, it will be persistent between watch resets, until it is explicitly deleted. The application would work with DCB configuration, if available (default firmware configuration is overridden)   

DCB Settings option in WT provides the facility to Write/Read/Erase of DCB blocks.  
- Write DCB option lets to choose the DCB file to be written to the DCB block  
- Read DCB option reads the DCB block and saves it as a file  
- Erase option clears the DCB block, such that firmware default dcfg could be used thereafter.  

The DCB option from the Multiview of WT does the Write/Read/Erase of multiple blocks. Alert messages for DCB block present are provided by the WT for each of the applications.  


***

## 4. FIRMWARE APPLICATIONS AND PACKET FORMAT  


### &emsp;4.1 Applications     

The study watch comes with several applications integrated. These can be sensor applications which produce raw sensor data, bio-medical applications which processes the raw sensor data and generate vital signs/activity parameters such as heart rate, step count, low-touch application or system control applications.   

#### &emsp;4.1.1 ADPD    

This is the optical sensor application using ADI’s ADPD4000/ADPD4100 sensor. It is configured to run in external sampling mode. Hence, based on the output data rate (ODR) set, it will be externally triggered by the MCU.  

&emsp; 1. Output Data Rate (ODR): Default - 50 Hz
&emsp;&emsp; ODR tested – 12.5Hz, 25 Hz, 50 Hz, 100 Hz, 250 Hz, 300Hz, 400 Hz, 500Hz  
&emsp; 2. Slots: Out of 12 slots, first 6 slots (A to F) are enabled by default.  
&emsp;&emsp; Slot - D & Slot - E is configured to be used for temperature application and only channel-1 is enabled for it.  
&emsp;&emsp; Slot - F is configured to be used for PPG application with both channel-1 and channel-2 enabled.  
&emsp; 3. Following slots are used for each LED -  
&emsp;&emsp; Slot – F: Green LED  
&emsp;&emsp; Slot – G: Red LED  
&emsp;&emsp; Slot – H: IR LED  
&emsp;&emsp; Slot – I: Blue LED  
&emsp; For each of these slots, both the channels are enabled.  
&emsp; 4. LED Pulse Count: Default – 64 pulses set for each of the four LEDs.  

&nbsp;  
#### &emsp;4.1.1.1 AUTOMATIC GAIN CONTROL (AGC)   

ADPD application includes the feature of automatic gain control (AGC) which helps in optimizing the ADPD signal. This feature is available for all the four LEDs - green, red, IR and blue. It involves collecting first 10 samples from both channel-1 and channel-2 of the configured slot(s) and optimizing the channel TIA gain and LED current for the slot(s). There is also an option for AGC recalibration, whenever user requires, which will recalculate and adjust the TIA gain and LED current of the LED slot(s), using a new set of 10 samples.  

#### &emsp;4.1.2 ADXL    

This is the motion detection application using ADI’s accelerometer ADXL362. It is configured to run in external sampling mode. Hence, based on the output data rate (ODR) set, it will be externally triggered by the MCU.   
&emsp;1. Measurement Range – Default: +/-8g  
&emsp;&emsp;Other supported range: +/-2g, +/-4g
&emsp;2. Output Data Rate (ODR) – Default: 50 Hz  
&emsp;&emsp;ODR tested – 12.5Hz, 25Hz, 50Hz, 100Hz, 200Hz, 400Hz

#### &emsp;4.1.3 Electrocardiogram (ECG)  	

This is the ECG sensor application and it is responsible for configuring the AD5940 + AD8233 with certain configuration options.  
&emsp;1. SAMPLING FREQUENCY - This is specific to AD5940 application.   
&emsp;&emsp;Sampling frequencies tested - 100Hz, 200Hz, 300Hz, 400Hz, 500Hz, 1000Hz.   
&emsp;2. PGA Gain – This is specific to the AD5940 configuration   
&emsp;&emsp;PGA gain tested - 1, 1.5, 2    
&emsp;3. AFE Power Modes - Power Modes for AD5940 + AD8233 is tested - Low power mode.    
&emsp;4. ECG Packetization Enable – This flag is used to enable/disable packetization of ecg samples. By default, it is 1 and, in this case, the packetization of ECG will be based on whether the user touches the top leads. If leads-on is detected, then packetization is done, else not. When this flag is set to 0, packetization is done irrespective of leads touch.

#### &emsp;4.1.4 Electro Dermal Activity (EDA)    

This is EDA skin impedance measurement application and it is responsible for configuring the AD5940 with certain configurable options. The default excitation frequency used is 100Hz while the sampling frequency is 400Hz.  
&emsp;1. Output Data Rate (ODR) - ODR of EDA to be set.   
&emsp;&emsp;ODR tested – 4Hz,8Hz,16Hz,25Hz,30Hz    
&emsp;2. DFT Number - Number of frequency points/resolution of measurement.    
&emsp;&emsp;DFT points tested - 8,16,32    
&emsp;&emsp;If EDA Sampling frequency is set > 16, default DFT Number is 8.    
&emsp;3. Decimation Factor - Number of packets to be sent or effective sample rate of packets.    
&emsp;&emsp;Decimation factors tested - Decimation factor of 1/2.    
&emsp;4. Dynamic Scaling - Auto scale Enable -> RTIA Auto Calibration Enable / Disable    
&emsp;&emsp;If RTIA Auto scale Enable    
- Min scale -> Minimum scale of resistance to be calibrated.    
- Max scale -> Maximum scale of resistance to be calibrated.      
- Lprtiasel -> Resistance mid vale between Min and Max scales.   
&emsp;&emsp;Measurements are normally calibrated from Lprtiasel to max scale    

#### &emsp;4.1.5 Bio Impedance Activity (BIA)  	

&emsp;This is BIA body impedance measurement application and it is responsible for configuring the AD5940 with certain configurable options   
&emsp;1. Output Data Rate (ODR) - ODR of BIA to be set.   
&emsp;&emsp;ODR tested – 4Hz,8Hz,16Hz,20Hz,25Hz    
&emsp;2. PGA Gain - This is specific to the AD5940 configuration.   
&emsp;&emsp;PGA gain tested - 1, 1.5, 2    
&emsp;3. AFE Power Modes - Power Modes for AD5940 is tested -	Low power mode and High-power mode.     
&emsp;4. DFT Number - Number of frequency points/resolution of measurement.    
&emsp;&emsp;Frequency tested points - 8192, 16384     
&emsp;5.Sine Frequency setting - Frequency Tested – 50KHz     

#### &emsp;4.1.6 Low Touch (LT) Application	

Low touch (LT) allows for a few unique features when using the watch. It essentially allows the watch to be preconfigured to automatically log specific data streams based on the LT application trigger mode. This mode is used to start/stop logging without the use of tool, once the logging sequence is decided.

#### &emsp;4.1.6.1 LT Application Trigger Method

There are three modes which defines the LT application trigger method:

Mode 0: Tuning is required to be done by the user, capacitance sensing will trigger LT app. If the watch is on the user’s wrist, then logging starts – when it is off the wrist, the device will stop logging and then go to a lower power state. In this mode, the user needs to use the AWT/tool to set the lt_app_lcfg, to configure the tuning parameters, explained in LT Application Tuning for Mode 0 section.

Mode 1: Tuning is not required, LT app is triggered from Watch display/m2m2 command, LT App is still based on capacitance sensing. In this mode, logging starts, once user enables LT app by pressing the SEL button, from LT app sub-page of the LOW_TOUCH_LOGGING page of the Watch display. Logging stops when the Watch is removed from the wrist. Once logging is done, the user can disable LT app by pressing the SEL button, from LT app sub-page of the LOW_TOUCH_LOGGING page of the Watch display.

Mode 2: LT app is triggered from button press, not based on capacitance sensing. In this mode, logging starts, when the user enters to the LOG_EN sub-page, by pressing SEL button for 5 seconds from the Main page of the Watch display. And then enabled the logging, by pressing SEL button again. Once logging starts, it goes to the Main page of the Watch display, logging in progress NAND icon can be seen here and all buttons are disabled further. To stop logging, Watch needs to be connected to the PC, with the USB cable.

#### &emsp;4.1.6.2 LT Config file creation  
  
In Mode 0 and Mode 1, the LT application uses the capacitive sensor AD7156 for wrist detection. The configuration of the AD7156 will be available either through a default configuration within the firmware or a customer configuration to be put within ADI_DCB_AD7156_BLOCK_IDX – such that the device can be tuned to specific customer requirements.    

The LT application makes use of either the DCB block, ADI_DCB_GENERAL_BLOCK_IDX in the NOR flash or the USER_CONFIG.LOG present in the NAND Flash to run the preconfigured M2M2 commands upon wrist detect ON and OFF. When both the DCB config as well as USER_CONFIG are present, the former config takes precedence.    

AWT is to be used to write the LT configuration file – either the DCB file or the NAND config file onto the Watch. Deletion of the config file is also done with the AWT. When Watch is turned ON and if the config files are present, then the Low Touch application can be launched by enabling the LT app. This is by pressing the SEL button, from LT app sub-page of the LOW_TOUCH_LOGGING page in the Watch display. By default, Mode 2 gets selected if there is no lt_app_lcfg DCB. Current trigger mode can be viewed from LOW_TOUCH_LOGGING page and LT MODE sub-page. 

In Mode 0 and Mode 1, this means that with Wrist ON or Wrist OFF detected, LT logging also happens for the combination as put in the config files. LT application can be configured from the LT application page on the AWT.

In Mode 2, log start would happen once user presses SEL button for 5 seconds from Main page, presses SEL button from the LOG EN sub-page.

Currently the config files supported from the AWT for LT application is for the various use-cases UC1,2,3,4,5 supported from the MultiView. AWT allows the user to select any of the five multi view use-cases with different sensor streams and their configuration settings such as mode of operation, sampling frequency etc. AWT converts the user selected options into corresponding m2m2 commands and loads into the NAND flash/DCB of the watch.    

Once LT config file is written into the Watch from LT Logging View of the MultiView, the user can disconnect from the WT, to do further logging tests. On connecting a Watch to AWT, it detects if LT application is active. User should accept to switch Watch to normal mode to continue using the AWT. The LT config files (both ADI_DCB_GENERAL_BLOCK_IDX and USER_CONFIG.LOG) get deleted when the Watch switches to the normal mode. Switching to normal mode, from LT mode fails, if LT logging is in progress. Watch needs to be taken off the wrist, to stop LT logging. If even after removing the Watch, LT logging continues, this can happen if LT tuning is not proper(mode 0/1) – user can disable LT app from the Watch display. From LOW_TOUCH_LOGGING page in Display and within that the LT APP sub-page, press select button to disable the LT Application. After this connect Watch to AWT and accept to switch to Normal mode. If there is ADI_DCB_LT_APP_LCFG_BLOCK_IDX present, user is prompted whether to delete this DCB or not. More details on ADI_DCB_LT_APP_LCFG_BLOCK_IDX is given in section 4.1.6.5.    

#### &emsp;4.1.6.3 Wrist on/off detection in Mode 0 

The on or off wrist event detection on watch works on the principle of capacitive sensing. When the watch is placed on the skin, the capacitance value goes low, and goes high when it is taken off from the skin. For objects like table, books, mouse pad, metal, wood (except for objects like static shield bags/covers) etc., there will be slight incremental change in the capacitance value, but it is considerably less compared to that of change coming from human skin. Based on this change, firmware will detect whether the watch is on wrist or not. To avoid interpreting the spurious capacitive signals during the watch on/off wrist event, time limits have been put to filter out such signals. The watch must be placed on wrist for at least 5 seconds to consider it as valid watch-on-wrist event. Similarly watch must be placed off the wrist for at least 3 seconds to consider it as valid watch-off-wrist event.   

Once the valid watch-on-wrist event is detected, firmware will send the command to start the low touch logging. Config file from the DCB/NAND flash is read and then it checks if the memory is full or maximum file count is reached (Logging will not start if memory is full or the maximum data file count of 62 is reached). If all prerequisites are met, then it starts sending and handling the m2m2 commands from the config file read.   

Once the valid watch-off-wrist event is detected, firmware will send the commands already read from the config file, to stop the low touch logging.   

Error conditions during the start or stop of the low touch logging will be indicated on the Watch display. The error response will be sent to the tool if it is connected.   

#### &emsp;4.1.6.4 LT app in bootup sequence   

While booting up, even if the LT config file is stored on the DCB/NAND flash,, it continues with normal mode, until low touch mode is enabled. 
When Watch is turned ON and if the config files are present, then the Low Touch application can be launched by enabling the LT app. This is by pressing the SEL button, from LT app sub-page of the LOW_TOUCH_LOGGING page in the Watch display. By default, Mode 2 gets selected if there is no lt_app_lcfg DCB. Current trigger mode can be viewed from LOW_TOUCH_LOGGING page and LT MODE sub-page. Before the LT app is enabled, the LT mode shown would be “INVALID”. On enabling LT app, the LT mode would become either Mode 2(default) or if there is lt_app_lcfg DCB, based on the Mode set in that.

Once watch configures in low touch mode, the firmware will start logging the sensor streams mentioned in the config file once the watch-on-wrist event is detected.  

#### &emsp;4.1.6.5 LT Application Tuning for Mode 0

The wrist detection is based on capacitance change that is detected by the touch sensor, at watch bottom and connected to AD7156. There would a change in capacitance, when watch is placed on wrist from where it was kept initially – another surface like air or a table. This difference in capacitance is not a fixed value and varies between person to person and even from one watch to another. To improve the accuracy for wrist detection and thus to improve the LT application, the latter works with a default firmware lcfg, which is reconfigurable.   

Current lcfg parameters for LT Application is captured in table below:   

| Index | Field | Default value in firmware | Remark |  
|:---|:---|:---|:---|
| 0 | LT_APP_LCFG_ONWR_TIME | 5 sec | Time for the watch to be kept On Wrist to start the LT logging |       
| 1 | LT_APP_LCFG_OFFWR_TIME | 3 sec | Time for the watch to be taken Off Wrist to stop the LT logging |   
| 2 | LT_APP_LCFG_AIR_CAP_VAL | 1380 uF | Capacitance value sensed by bottom touch sensor when watch is placed on Air |     
| 3 | LT_APP_LCFG_SKIN_CAP_VAL | 1340 uF | Capacitance value sensed by bottom touch sensor when watch is placed on Skin |  
| 4 | LT_APP_LCFG_TRIGGER_METHOD | 2 | Trigger mode selection either of Mode0/1/2  0000-> LT_APP_CAPSENSE_TUNED_TRIGGER 0001->LT_APP_CAPSENSE_DISPLAY_TRIGGER 0002 -> LT_APP_BUTTON_TRIGGER 0003-> LT_APP_TRIGGER_INVALID |    


Firmware provides support to change the default firmware lcfg or write this to DCB as ADI_DCB_LT_APP_LCFG_BLOCK_IDX. Following the instructions from AWT, LT Application can be tuned to make it work consistently and accurately for that person from that Watch. If tuning has been done to modify the default lcfg, it would be lost after a Watch reset. Adding the LT application lcfg into the DCB, would retain it even after a Watch reset. Having a DCB configuration would override the default firmware lcfg.   

To use the LT Tuning View from the AWT, the user needs to know what is the air capacitance and skin capacitance which needs to be configured. For this, the user needs to connect Watch with AWT via BLE, go to MultiView, select the Low touch logging icon, enter the Tuning View and follow the instructions there. From Tuning view, when Read button against the Current capacitance box is pressed, it reads the LT capacitance. Note down the air capacitance by placing the Watch face in air, without touching bottom touch sensors and then press the read button next to Current Capacitance box, to get the reading for the air capacitance. And similarly, skin capacitance by placing the Watch bottom touch sensor on the wrist with straps tightened. It is suggested to enter the minimum value seen, of some 10 trials for the air capacitance and maximum value seen, of 10 trials for the skin capacitance. These values can be entered from the LT Tuning view of AWT, to fine tune the LT application to make on wrist and off wrist reliable.   
   

#### &emsp;4.1.7 System application	

System application is a house keeping application in the Watch firmware. It sends out periodic battery information streams, has the system information along with BLE MAC address, is a place holder for low touch application – wherein it gets current status of all other sensor application and initiates the start or stop command sequence of Low Touch application. It also includes handling the control commands for setting power state of the watch, resetting the flash, resetting the watch, getting chip ID of various chips in the watch, entering bootloader mode, etc.  


### &emsp;4.2 Packet format      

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

### 5.1 Heart Rate Monitoring (HRM) algorithm     
This algorithm measures heart rate using PPG/ADPD signal while removing the motion-based interference. It operates on a single channel PPG/ADPD signal, together with 3-axis accelerometer data to produce the heart rate. The algorithm is provided as a pre-built Cortex-M4 library along with header file. It is designed to work with PPG and accelerometer data at 50Hz.    

### 5.2 Pedometer algorithm     
The pedometer algorithm processes the data from the accelerometer and determines the step count. Since the algorithm requires data at 25Hz, the incoming accelerometer data is decimated to get this rate.   

### 5.3 Signal Quality Index (SQI) algorithm      
PPG signals collected via wearable devices are prone to noise sources and other artefacts that negatively impact the measurement accuracy of the sensor. The Signal Quality Index (SQI) algorithm gives a score (index) for each time window/segment of PPG data in order to determine if it is of a sufficiently high quality to be useful for other vital sign extraction or clinical diagnostic algorithms estimate of the heart rate. The SQI feature is supported for PPG signal frequencies ranging from 25-100Hz. The SQI score is a floating-point value between 0(poor signal quality) and 1(excellent quality). The WT has option to display the SQI in all use-case views. The SQI can be calculated on any of the Green, Red, IR or Blue LEDs present on watch.   

### 5.4 AGC

#### &emsp;5.4.1 Static AGC
Static AGC decides the initial power settings of ADPD (Loop1 settings). ADPD samples are collected and processed to set the initial current and TIA gain based on 70% FSR at a fixed pulse count. Static AGC calibration can be enabled for any of the Green, Red, IR or Blue LEDs present on watch. Re-calibration can also be enabled at run time. 

![Figure 10: Static AGC Flow Chart](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/blob/main/Wiki/Images/Figure10.StaticAGCFlowchart.png)     
_Figure 10: Static AGC Flow Chart_    

In Logging, AGC App stream is available to capture the static AGC settings.  
![Figure 11: AGC Settings](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/blob/main/Wiki/Images/Figure11.AGCSettings.png)     
_Figure 11: AGC Settings_ 

#### &emsp;5.4.2 Dynamic AGC
After Loop1/Static AGC, dynamic AGC is used to monitor the ADPD signal quality and accelerometer activity at run time to optimize the ADPD power settings (Loop2 settings). During dynamic AGC, current, pulse, and sample rate are adjusted based on the signal quality. Dynamic AGC can be enabled only for green LED for HRM application. In logging, AGC App stream is available to capture the dynamic AGC settings.

![Figure 12: Dynamic AGC Flow Chart](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/blob/main/Wiki/Images/Figure12.DynamicAGCFlowchart.png)     
_Figure 12: Dynamic AGC Flow Chart_

AGC App stream Logging format for Static/Dynamic AGC
The AGC Stream with the following contents for debugging purpose.

| Field | Description |  
|:---|:---|
| TS | Time stamp during the AGC power changes|
| Mts0 | SQI signal quality value. Divide by 1024 to get actual value. Higher the value, better the signal quality. Default initial value is 0xFFFF |
| Mts1 | Reserved |
| Mts2 | Reserved |
| Mts3 | Reserved |
| Mts4 | Reserved |
| Mts5 | Reserved |
| Setting0 | AGC state indication: AGCLOG_START = 1 AGCLOG_STOP_NORMAL = 2 AGCLOG_STOP_MOTION = 3 AGCLOG_ADC_SATURATION = 4 AGCLOG_AFE_SATURATION = 5 AGCLOG_LOOP1 = 6 AGCLOG_STATIC_AGC_FIRST_CAL = 7 AGCLOG_STATIC_AGC_RECAL = 8 |
| Setting1 | LED Current register value for LED_POW12 LED.  (Register 0x0105 + slot) |
| Setting2 | LED Current register value for LED_POW34 LED.  (Register 0x0106 + slot) |
| Setting3 | LED pulse setting Register value (Register 0x0107 + slot) |
| Setting4 | AFE gain setting register value (Register 0x0104 + slot) |
| Setting5 | Sampling rate (In Hz) |
| Setting6 | ADPD slot number (e.g., slotA-0, slotB-1, slotC-2 , slotD-3 ..) |
| Setting7 | Number of discarded samples during power changed |
| Setting8 | Reserved |
| Setting9 | To indicate power change in dynamic AGC, 0 - power not changed 0xEEEE- power changed |  


### 5.5 ECG Heart Rate algorithm     
This algorithm measures heart rate from the ECG signal by detecting the QRS peak of the ECG signal. The algorithm is provided as a pre-built Cortex-M4 library along with header file. It is designed to work with ECG signal with ODR up to 200Hz.
  

***

## 6. FAQs    

### &emsp;6.1 Watch Usage	  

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


### &emsp;6.2 Battery    
	  
_**How long the watch must be charged?**_   
Before using the watch for the first time, it must be charged for approximately 1 hour for the battery to get fully charged.   

&nbsp;  


### &emsp;6.3 NAND Flash  	  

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


### &emsp;6.4 Sensor/Bio-Medical Applications  	  

#### &emsp;6.4.1 Accelerometer (ADXL)   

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

#### &emsp;6.4.2 Photo Plethysmography (PPG)     

_**How is the PPG and acceleration data synchronized?**_   

The PPG sensor (ADPD) and the acceleration sensor (ADXL) are synchronized by hardware on the PPG application. The PPG algorithm requires the same sampling frequency on both devices to perform properly under motion conditions.   
The ADPD and ADXL devices are configured to run in external sampling mode. The MCU triggers both the devices based on the ODR configured. Since the trigger pulses are generated from a single clock source, both are synchronized. ADPD and ADXL are also tested for synchronization when they are integer multiples of the source clock.  
ADPD has been tested at ODR values of 12.5, 25, 50, 100, 250, 300, 400, 500 and 1000Hz.  
ADXL has been tested at ODR values of 12.5, 25, 50, 100, 200, 400Hz. 

***  

[Return - Table of Contents](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-Firmware-Overview#table-of-contents)  
[Return - Top of the Page](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-Firmware-Overview)    
