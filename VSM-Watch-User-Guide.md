# VSM WATCH USER GUIDE  
  
***  

## Table of Contents
1. [Introduction](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-User-Guide#1-introduction)	  
&emsp;1.1 Purpose     

2. [Hardware](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-User-Guide#2-hardware)	  
&emsp;2.1 [Watch Connections](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-User-Guide#21-watch-connections)       
&emsp;&emsp;2.1.1 [Boot mode Buttons](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-User-Guide#-211-boot-mode-buttons)        
&emsp;&emsp;2.1.2 [USB Connections](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-User-Guide#-212-usb-connections)   	  
&emsp;&emsp;2.1.3 [Nordic BLE Dongle Setup](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-User-Guide#-213-nordic-ble-dongle-setup)    	  

3. [Quick Start Guide](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-User-Guide#3-quick-start-guide)	  
&emsp;3.1 [Updating Firmware](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-User-Guide#-31-updating-firmware)    	  
&emsp;3.2 [Connecting to the Watch](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-User-Guide#-32-connecting-to-the-watch)   	  
&emsp;&emsp;3.2.1 [Connecting using USB (Cradle)](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-User-Guide#-321-connecting-using-usb-cradle)    	  
&emsp;&emsp;3.2.2 [Connecting using BLE](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-User-Guide#-322-connecting-using-ble)    	  
&emsp;3.3 [Basic Wavetool View Controls](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-User-Guide#-33-basic-wavetool-view-controls)    	  
&emsp;3.4 [Multiview Application](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-User-Guide#-34-multiview-application)    	  
&emsp;&emsp;3.4.1 [Running Use-cases for the Multiview](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-User-Guide#-341-running-use-cases-for-the-multiview)    	  
&emsp;&emsp;3.4.2 [Multiview Usecases](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-User-Guide#-342-multiview-usecases)          
&emsp;&emsp;&emsp;3.4.2.1 [Usecase1 - ADPD High Performance](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-User-Guide#-3421-usecase1---adpd-high-performance)       
&emsp;&emsp;&emsp;3.4.2.2 [Usecase2 - ADPD + EDA](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-User-Guide#-3422-usecase2---adpd--eda)      
&emsp;&emsp;&emsp;3.4.2.3 [Usecase3 - ADPD + ECG](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-User-Guide#-3423-usecase3---usecase3---adpd--ecg)       
&emsp;&emsp;&emsp;3.4.2.4 [Usecase4 - PPG + ECG (High Performance)](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-User-Guide#-3424-usecase4---ppg--ecg-high-performance)      
&emsp;&emsp;&emsp;3.4.2.5 [Usecase5 - ADPD Multislot](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-User-Guide#-3425-usecase5---adpd-multislot)       
&emsp;&emsp;3.4.3 [Configuring Use-cases for the Multiview](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-User-Guide#-343-configuring-use-cases-for-the-multiview)        
&emsp;&emsp;3.4.4 [Multiview Controls](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-User-Guide#-344-multiview-controls)      
&emsp;&emsp;&emsp;3.4.4.1 [DCB Access](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-User-Guide#-3441-dcb-access)     
&emsp;&emsp;&emsp;3.4.4.2 [Low Touch Configuration](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-User-Guide#-3442-low-touch-configuration)           
&emsp;3.5 [AWT Extension Modules](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-User-Guide#-35-awt-extension-modules)    	  
&emsp;3.6 [Logging Data in Local Files](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-User-Guide#-36-logging-data-in-local-files)       	  
&emsp;3.7 [NAND Flash Logging](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-User-Guide#-37-nand-flash-logging)         
&emsp;&emsp;3.7.1 [Logging in NAND Flash](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-User-Guide#-371-logging-in-nand-flash)      
&emsp;&emsp;3.7.2 [Retrieving data from NAND Flash](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-User-Guide#-372-retrieving-data-from-nand-flash)     	  

4. [FAQs](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-User-Guide#4-faqs)	    
&emsp;4.1 [What happens when a connection fails?](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-User-Guide#-41-what-happens-when-a-connection-fails)     
&emsp;4.2 [Can I stream data when NAND flash logging is enabled?](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-User-Guide#-42-can-i-stream-data-when-nand-flash-logging-is-enabled)     
&emsp;4.3 [What are the restrictions of streaming data using BLE?](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-User-Guide#-43-what-are-the-restrictions-of-streaming-data-using-ble)    
&emsp;4.4 [How do I change the Filter settings in JSON file?](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-User-Guide#-44-how-do-i-change-the-filter-settings-in-json-file)    
&emsp;4.5 [How to flash firmware when firmware update gives the warning “Target not found”?](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-User-Guide#-45-how-to-flash-firmware-when-firmware-update-gives-the-warning-target-not-found)     

5. [Terminology](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-User-Guide#5-terminology)	    
  
***
  
## 1. INTRODUCTION	  

The ADI VSM Study Watch is a product designed to showcase the capabilities of ADI’s sensors for measuring vital signs.  

![Figure 1: VSM Watch Framework](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/blob/main/Wiki/Images/Figure1VSMWatchFramework.png)   
_Figure 1: ADI VSM Watch Framework_   


**Purpose**  

The purpose of this document is to explain the steps on how to connect and run the ADI VSM Study Watch to analyze VSM application data using ADI’s Wavetool Software.  

***

## 2. HARDWARE	  

Please refer to the to the ADI VSM Study Watch datasheet for detailed hardware information.  
The watch comes with a charging cradle – with micro USB charging capability   

![Figure 2: Watch with charging cradle](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/blob/main/Wiki/Images/Figure2Watchwithchargingcradle.png)   
_Figure 2: ADI VSM Study Watch with charging cradle_ 


## 2.1 Watch Connections  
### &emsp; 2.1.1 Boot mode Buttons   

![F3](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/blob/main/Wiki/Images/Figure3NavigateandActionButtons.png)    
_Figure 3: Navigate and Action Buttons_   

### &emsp; 2.1.2 USB Connections       
There are two micro USB ports in the cradle.    
* Data micro USB port for charging and connecting to the Wavetool   
* External electrode micro USB port for connecting to the external electrode   

![F3A](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/blob/main/Wiki/Images/Figure4USBConnection.png)   

_Figure 3A: USB Connection_    

   
### &emsp; 2.1.3 Nordic BLE Dongle Setup     

To connect the watch in the Wavetool software using BLE the user needs to program the [nRF52840 Dongle](https://www.nordicsemi.com/Software-and-tools/Development-Kits/nRF52840-Dongle/Download#infotabs). Please follow the steps below to program the BLE dongle to be discovered as a COM port in Wavetool.  

1. Install nRfConnect from the given link - 
https://www.nordicsemi.com/Software-and-tools/Development-Tools/nRF-Connect-for-desktop - Download the latest version for Windows.

2. Install the Programmer and open the Programmer   

![F4](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/blob/main/Wiki/Images/Figure4nRFConnectApp.jpg)    
_Figure 4: nRF Connect App_      
  
3. Plug in the BLE dongle and put the device in Boot mode by pressing the black button as shown in the figure. A LED will start blinking red.   

![F5](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/blob/main/Wiki/Images/Figure5NordicBLEDongle.jpg)    
_Figure 5: Nordic BLE Dongle_      
   
4. Select the dongle via the nRF Connect Programmer  

![F6](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/blob/main/Wiki/Images/Figure6ConnectingtheBLEDongleinBootmode.jpg)    
_Figure 6: Connecting the BLE Dongle in Boot mode_      
  
5. Add HEX file from the path – <WAVETOOL_INSTALL_FOLDER> \etc\BLEDongle\ADIBLEDongle_S140.hex  

6. Write the firmware to the dongle. The messages as shown in the figure below will indicate the completion of the firmware update.   

![F7](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/blob/main/Wiki/Images/Figure7FirmwareUpdateCompletion.jpg)    
_Figure 7: Firmware Update Completion_      
  
7. Unplug and re-plug the dongle.  
 
***  

## 3. QUICK START GUIDE	  

The below sections will detail the steps involved in connecting the Wavetool to the watch and successfully running the VSM applications.   

![F8](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/blob/main/Wiki/Images/Figure8WavetoolSoftwareMainWindow.png)    
_Figure 8: Wavetool Software Main Window_      
  
### &emsp; 3.1 Updating Firmware  

If this is your first time using the watch, then please update the firmware. Otherwise you can skip this section and proceed to connecting with the Watch.    
### _SOFTWARE LICENSE AGREEMENT:_   
#### BY DOWNLOADING, REPRODUCING, DISTRIBUTING OR OTHERWISE USING THE SOFTWARE, YOU AGREE TO BE BOUND BY THE TERMS AND CONDITIONS SET FORTH IN THE PROVIDED SOURCE CODE SOFTWARE LICENSE AGREEMENT. IF YOU DO NOT AGREE TO ALL OF THE TERMS AND CONDITIONS, YOU MUST NOT DOWNLOAD, INSTALL OR OTHERWISE USE THE SOFTWARE  DOWNLOADING, REPRODUCING, DISTRIBUTING OR OTHERWISE USING THE SOFTWARE CONSTITUTES ACCEPTANCE OF THIS LICENSE. THE SOFTWARE MAY NOT BE USED EXCEPT AS EXPRESSLY AUTHORIZED UNDER THIS LICENSE.     
   
Please follow the steps below to update the firmware for the watch.
- Please remove all the USB Serial Devices and the BLE Dongle since Wavetool automatically selects the first device COM port for updating the firmware   
- Attach the watch to the charging cradle.  
- Connect the watch to the PC through USB.  
- Open Wavetool Software.  
- Click on the FW Update.   
- Select ‘Perseus’.  
- Hold down both the ‘Navigation’ and ‘Action’ buttons for 5 seconds and confirm the bootloader icon in display.  
- Click on ‘Continue’ to finish the Firmware update.  

Note: In case after hitting continue, wavetool selects incorrect com port to upload the firmware, remove the dongle connected to your computer and try again.   

![F9](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/blob/main/Wiki/Images/Figure9FirmwareUpdateWindowinWavetool.png)    
_Figure 9: Firmware Update Window in Wavetool_      
  
### &emsp; 3.2 Connecting to the Watch   

### &emsp; 3.2.1 Connecting using USB (Cradle)	 

- Attach the watch to the charging cradle.   
- Connect the watch to the PC through via USB(Recommended not to use USB hub).
  NOTE: Make sure your watch is not be in bootloader mode before connecting. In Bootloader mode, you will see an UP arrow on watch.
- Open the device manager and check the appropriate COM Port for the connected USB.(ex. It will show NRF Connect USB CDC ACM (COM6)).   
- Open Wavetool Software.  
- Click on Connect, then select Cable option.  
- Select the appropriate COM port of the watch and connect.You can refer the device 
manager to find the watch COM port.   

![F10](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/blob/main/Wiki/Images/Figure10USBCableconnectiontotheWatch.png)    
_Figure 10: USB Cable connection to the Watch_     
  
- On successful connection the following message will be displayed after that WT will display the supported applications.      

![F11](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/blob/main/Wiki/Images/Figure11DeviceConnected.png)    
_Figure 11 : Device Connected_   
   
![F12](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/blob/main/Wiki/Images/Figure13ApplicationSelection.png)    
_Figure 12 : Application Selection_    

### &emsp; 3.2.2 Connecting using BLE  	  

- Connect the BLE dongle to the PC.  
- Update the BLE firmware as explained in Section 2.1.3 (If needed).    
- Open Wavetool Software.  
- Click Connect, then select BLE option.  
- Select the appropriate COM port and click on ‘Scan’.  

![F13](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/blob/main/Wiki/Images/Figure13BLEConnection.png)    
_Figure 13 : BLE Connection_     

- Select the BLE device from the list shown and double click to connect. MAC ID of the watch could be read from Settings- > MAC id sub page. On plugging in dongle to WT & scanning, MAC ID of the watch could be checked against the scan list shown in WT.    
- On successful connection “Watch Found” message will be displayed after that WT displays the supported applications.   

### &emsp; 3.3 Basic Wavetool View Controls    
&emsp;   
Basic View Controls   

![FN13](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/blob/main/Wiki/Images/FigureBasicViewControls.PNG)    

The controls of the view are as explained below:  
1. **Play**: Start streaming data from the sensors  
2. **Stop**: Stop streaming data from the sensors and clear the plots  
3. **Pause**: Pause the streaming and show the current data on the plots  
4. **Settings**: Opens the configuration settings to set the configuration for the use case.  
5. **UDP**: Send the graph data through the UDP  
6. **Nandflash logging**: Logs the selected data streams into the NAND Flash  
7. **Log**: Save the data from the sensors into a JSON and CSV file in local PC  
8. **DCB (Device Configuration Block) Access**: The nRF52840 MCU has a NOR flash which enables user to save and load the config in the local flash. This utility will enable users to write, read, erase the config in the NOR flash  
9. **Low Touch (LT) Logging**: This allows user to configure the LT configuration via nandflash and DCB. LT config and tuning view is explained separately in the upcoming sections  
10. **Filter**: This allows user to set an appropriate filter for the raw PPG data stream.  
&emsp; a. **Type**: The filter type is to choose the type of the filter like BandPass (BP), Moving Average or Low Pass and is limited to a set of filters defined in the ‘<WAVETOOL_INSTALL_FOLDER >\etc\FilterConfig\FilterType.json’ file.    
&emsp; **Tap Count**: The number of taps for the filter type chosen   
11. **AGC (Automatic Gain Control)**: This option is to enable or disable the AGC for the LED which is selected in the slot selection   
12. **SQI (Signal Quality Index)**: The SQI feature is supported for PPG signal frequencies ranging from 25-100Hz. The SQI score is a floating-point value between 0(poor signal quality) and 1(excellent quality).     

### &emsp; 3.4 Multiview Application    

This is the application which will enable users to analyse a combination of VSM applications in a single view    

### &emsp; 3.4.1 Running Use-cases for the Multiview   

- Open Wavetool  
- Update the firmware for the watch (If needed)  
- Connect using BLE or USB  
- Open Multiview under the Applications box.  
- Select the necessary use case to be analysed  
- Configure their settings such as Filter type, Slot selection, AGC Enable, etc.  
- Press ‘Play’ to analyse the data streams   

![FN15](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/blob/main/Wiki/Images/Figure15Multiview.png)   
_Figure 15: Multiview_  

Note: Deselecting the applications from application selection window before starting stream will remove the graph for that sensor and make more room for the sensor of interest  

### &emsp; 3.4.2 Multiview Usecases   

#### &emsp; 3.4.2.1 Usecase1 - ADPD High Performance   

&emsp; Usecase1 used to analyse the ADPD at high data rate. The default settings are ADPD – 500Hz, ADXL – 50Hz and Temperature – 1Hz   

![FN16](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/blob/main/Wiki/Images/Figure16MultiviewADPDADXL.png)   
_Figure 16: Multiview ADPD + ADXL_    

#### &emsp; 3.4.2.2 Usecase2 - ADPD + EDA      

&emsp; Usecase2 used to analyse the EDA along with the ADPD application. The default settings are ADPD – 100Hz, ADXL – 50Hz, EDA – 30HZ ODR, 100Hz Excitation Frequency and Temperature – 1Hz   

![FN17](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/blob/main/Wiki/Images/Figure17MultiviewADPDEDA.png)   
_Figure 17 : Multiview ADPD + EDA_   

#### &emsp; 3.4.2.3 Usecase3 - Usecase3 - ADPD + ECG   

&emsp; Usecase3 used to analyse the ECG along with the ADPD application. The default settings are ADPD – 100Hz, ADXL – 50Hz, ECG – 250HZ and Temperature – 1Hz   

![FN18](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/blob/main/Wiki/Images/Figure18MultiviewADPDECG.png)   
_Figure 18 : Multiview ADPD + ECG_

#### &emsp; 3.4.2.4 Usecase4 - PPG + ECG (High Performance)    

&emsp; Usecase4 used to analyse the PPG and ECG. The default settings are PPG – 50Hz, ECG – 1000HZ and Temperature – 1Hz   

![FN19](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/blob/main/Wiki/Images/Figure19MultiviewPPGECG.png)   
_Figure 19 : Multiview PPG + ECG_

#### &emsp; 3.4.2.5 Usecase5 - ADPD Multislot    

&emsp; Usecase5 used to analyse ADPD with multi slot settings and their AGC. The default settings are ADPD – 100Hz and ADXL – 50Hz   
The slots selection and AGC settings can be changed in the slot selection window

![FN20](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/blob/main/Wiki/Images/Figure20Slotselection.png)   
_Figure 20 : Slot selection_

![FN21](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/blob/main/Wiki/Images/Figure21MultiviewADPDmultislot.png)   
_Figure 21 : Multiview ADPD multislot_

### &emsp; 3.4.3 Configuring Use-cases for the Multiview   

The Multiview will allow users to run a combination of VSM apps as defined in the _"<WAVETOOL_INSTALL_FOLDER >\etc\MultiviewProperty.json"_   

It’s advisable to use the use case with the default views supported and it depends on the applications to be analysed.  

To modify the existing use case    
&emsp; 1. Modify the JSON entry with   
&emsp;&emsp; a. “Freq”: Sampling rate for each of these applications   
These are the use cases supported in the Multiview and its default frequency values. These values will be loaded when we are switching between the use cases.   

![FN22](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/blob/main/Wiki/Images/Figure22MultiviewUsecaseDefinitionFile.png)   
_Figure 22: Multiview Use-case Definition File_

&nbsp;  

### &emsp; 3.4.4 Multiview Controls   

#### &emsp; 3.4.4.1 DCB Access   
This utility will enable users to write, read, erase the config in the NOR flash   

![FN23](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/blob/main/Wiki/Images/Figure23DCBAccess.png)   
_Figure 23 : DCB Access_   

_Read_: Read DCB config from NOR flash   
_Write_: Write DCB to config into NOR flash (existing DCFG)   
_Erase_: Erase DCB contents in the NOR flash   

Once a DCB is written, it will be persistent between watch resets, until it is explicitly deleted. The application would work with DCB configuration, if available (default firmware configuration is overridden).   

If the particular use case DCB is written to the NOR flash, then the application works with the configuration irrespective of the use case. Write the corresponding DCB configuration for the corresponding use case.    

Alert messages for DCB present based on the applications supported by the particular use case are provided as below and it is represented in the application selection also.   

![FN24](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/blob/main/Wiki/Images/Figure24DCBinMultiview.png)   
_Figure 24 : DCB in Multiview_   


#### &emsp; 3.4.4.2 Low Touch Configuration   

Low touch (LT) allows for a few unique features when using the watch. It allows the watch to be preconfigured to automatically log specific data streams if the watch is on the user’s wrist (based on a capacitance measurement) – when it is off the wrist, the device will stop logging and then go to a lower power state. This mode is used to start/stop logging without the use of button/tool   

![FN25](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/blob/main/Wiki/Images/Figure25LowTouchTuningSelection.png)   
_Figure 25 : Low Touch Tuning Selection_   

When the Low Touch Configuration is clicked the above alert message is displayed to enter into the Low Touch Tuning window in order to tune the wrist detect on/off for the low touch application.   

The wrist detection is based on capacitance change that is detected by the touch sensor, at the bottom part of watch. There would a change in capacitance, when watch is placed on wrist from where it was kept initially – another surface like air or a table. This difference in capacitance is not a fixed value and varies between person to person and even from one watch to another. To improve the accuracy for wrist detection and thus to improve the LT application, the latter works with a default firmware lcfg, which is reconfigurable. LowTouch tuning window of WT serves this purpose.   

By clicking “Yes” it will direct to the LowTouch tuning window as below   

![FN26](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/blob/main/Wiki/Images/Figure26LowTouchTuningFWLcfg.png)    
_Figure 26 : Low Touch Tuning FW Lcfg_   

Follow the steps to write the capacitance values to the Default/Modified FW Lcfg.   


![FN27](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/blob/main/Wiki/Images/Figure27LowTouchTuningWristdetectDCB.png)    
_Figure 27 : Low Touch Tuning Wrist detect DCB_   

For wrist detect DCB, we have options to read and delete the wrist detect capacitance values which is already written in the DCB.   

If the wrist detect DCB is already present when the LT view is opened, then the warning will be shown as “WRIST_DETECT_DCB is present”.    

After the tuning is done, LowTouch Config window is displayed as below   

![FN28](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/blob/main/Wiki/Images/Figure28LowTouchConfig.png)    
_Figure 28 : Low Touch Config_  


LowTouch Config window is to be used to write the LT configuration file – either the DCB file or the NAND config file onto the watch by clicking the Enable button. The corresponding message will be displayed as below  


![FN29](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/blob/main/Wiki/Images/Figure%2029LowTouchConfigSuccess.png)    
_Figure 29 : Low Touch Config Success_   

Deletion of the config file is also done using the Disable button, if LT logging is not started.  

After writing the config file to the watch, the LT application gets launched and it starts/stops logging depending on the wrist ON/OFF. The corresponding messages will be displayed in the AWT.   

![FN30](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/blob/main/Wiki/Images/Figure30Lowtouchstarted.png)    
_Figure 30 : Low touch started_   

![FN31](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/blob/main/Wiki/Images/Figure31Lowtouchstopped.png)    
_Figure 31 : Low touch stopped_   

Once LT config file is written into the Watch from LT Logging View of the Multiview, the user can disconnect from the WT, to do further tests. On connecting a Watch to AWT, it detects if LT application is active. User should accept to switch Watch to normal mode to continue using the AWT. The LT config files (both DCB and nandflash) get deleted when the Watch switches to the normal mode.   

![FN32](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/blob/main/Wiki/Images/Figure32Lowtouchmode.png)    
_Figure 32 : Low touch mode_   


Switching to normal mode from LT mode fails, if LT logging is in progress. Watch needs to be taken off the wrist, to stop LT logging. If even after removing the Watch, LT logging continues, (this can happen if LT tuning is not proper), then user can disable LT app from the Watch display. From LOW_TOUCH_LOGGING page in Watch display and within that the LT APP sub-page, press action button to disable the LT Application. After this connect Watch to AWT and accept to switch to Normal mode. If wrist detect DCB is present,then user will be asked whether to delete this DCB or not.    


After switching back to the normal mode, the below message will appear and the connection will be established    

![FN33](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/blob/main/Wiki/Images/Figure33WatchNormalMode.png)    
_Figure 33 : Watch normal mode_    




### &emsp; 3.4.5 Configuring Settings for the Applications in Multiview   

The configuration of settings will be based on the use-case selected. A separate config for ADPD, ADXL, ECG, etc will be provided as shown in the figure below. Users can    
- Load a saved config file   
- Save the current config in a new file    
- Apply the modified config to the system   

![FN34](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/blob/main/Wiki/Images/Figure34MultiViewConfiguration.png)    
_Figure 34: Multi-view Configuration_    

&nbsp;  


### &emsp; 3.5 AWT Extension Modules   

Wavetool allows user to transfer graph data (applications selected in the use case) via UDP to an external application for post processing.   

&nbsp;  

| Graph Data Sources |  |   
| :--- | :--- |  
| ADPD4100 | 0XA1 |    
| ADXL | 0XB0 |    
| PPG | 0XC0 |    
| RESERVED | 0XC1 |    
| ECG | 0XC2 |    
| EDA | 0XC3 |    
| TEMP | 0XC4 |    

&nbsp;  


### **ADPD:**   

&nbsp;  


| 0 | 1-2 |	3-4 | 5-8 |	9-20 | 21 |	22-23 | 24 -… |    |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Source | Length | Seq No | Timestamp | Slot, Info | Int Status Flag | Reserved |	Data (double – 8bytes each) | Interrupt Status |

&nbsp;  


|  |  |
|:---|:---|
| Source | 0xB0 – ADPD4x00 data packets
| Length | Total UDP Packet Length
| Seq No | Sequence number for packet count from 0 to 0xFFFF, rolls over
| Timestamp | Current time in milliseconds
| Slot Info | Slot Info |
| | [0] - D1: 1- enabled, 0 -disabled |
| | [1] - D2: 1- enabled, 0 -disabled |
| | [2] - S1: 1- enabled, 0 -disabled |
| | [3] - S2: 1- enabled, 0 -disabled |
| | [4] - L1: 1- enabled, 0 -disabled |
| | [5] - L2: 1- enabled, 0 -disabled |
| Interrupt Status Flag	| Interrupt Status Flag |
| | [4] |
| | 0 - Interrupt Data Not available |
| | 1 - Interrupt Data Available |
| Data (Timestamp& Data) | All data is in 8-byte doubles format. Dependent on Slot Info. The double type complies with the IEC 60559:1989 (IEEE 754) standard for binary floating-point arithmetic. See: [DoubleDataFormat](https://docs.microsoft.com/en-us/dotnet/api/system.bitconverter.getbytes?view=netframework-4.7.2%23System_BitConverter_GetBytes_System_Double_) |
| Interrupt Status data | All Interrupt data is in 8-byte doubles format. Where the double type complies with the IEC 60559:1989 (IEEE 754) standard for binary floating-point arithmetic. |
   
&nbsp;  
   
### **ADXL:**   

&nbsp;  


| 0 | 1-2 |	3-4 | 5 | 6-8 | 9-10 | 11 -... |    
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |    
| Source | Length | Seq No | No of Sample | Reserved (Header Info) | Reserved (Info) | Data (double – 8bytes each) | 

&nbsp;  



|  |  |   
|:---|:---|   
| Source | 0xB0 – ADXL data packets |       
| Length | Total UDP Packet Length |    
| Seq No | Sequence number for packet count from 0 to 0xFFFF, rolls over |      
| No of Sample | Number of samples in the packet |   
| Data (Timestamp& Data) | All data is in 8-byte doubles format. Dependent on Slot Info. The double type complies with the IEC 60559:1989 (IEEE 754) standard for binary floating-point arithmetic. See: [DoubleDataFormat](https://docs.microsoft.com/en-us/dotnet/api/system.bitconverter.getbytes?view=netframework-4.7.2%23System_BitConverter_GetBytes_System_Double_). &emsp; Data format : [TS, X, Y, Z]  |   


&nbsp;  
  
   
### **PPG:**   

| 0 | 1-2 |	3-4 | 5 | 6-8 | 9-10 | 11 -... |    
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |    
| Source | Length | Seq No | No of Sample | Reserved (Header Info) | Reserved (Info) | Data (double – 8bytes each) |   

&nbsp;  



|  |  |   
|:---|:---|   
| Source | 0xC0 – PPG data packets |       
| Length | Total UDP Packet Length |    
| Seq No | Sequence number for packet count from 0 to 0xFFFF, rolls over |      
| No of Sample | Number of samples in the packet |   
| Data (Timestamp& Data) | All data is in 8-byte doubles format. Dependent on Slot Info. The double type complies with the IEC 60559:1989 (IEEE 754) standard for binary floating-point arithmetic. See: [DoubleDataFormat](https://docs.microsoft.com/en-us/dotnet/api/system.bitconverter.getbytes?view=netframework-4.7.2%23System_BitConverter_GetBytes_System_Double_). &emsp; Data format : [TS, ADPD, X, Y, Z, HR] |   


&nbsp;  


   
### **ECG:**   

| 0 | 1-2 |	3-4 | 5 | 6-8 | 9 | 10 | 11 | 12-13 | 14 -... |    
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |    
| Source | Length | Seq No | No of Sample | Reserved (Header Info) | Sensor Type | Algo/Electrode Type | Lead Status | Reserved | Data (double – 8bytes each) |   


&nbsp;  


|  |  |   
|:---|:---|   
| Source | 0xC2 – ECG data packets |       
| Length | Total UDP Packet Length |    
| Seq No | Sequence number for packet count from 0 to 0xFFFF, rolls over |      
| No of Sample | Number of samples in the packet |   
| Sensor Type | Sensor Info [3:0] <br /> 0 - AD7689 <br /> 1 - AD5940 <br /> 2 - AD4000 <br /> 3 - None <br /> Reserved [7:4] |   
| Algo/Electrode Type | Algo Info [3:0] <br /> 0 - None <br /> 1 - Sport <br /> 2 - Monitor <br /> Electrode Info [7:4] <br /> 0 - None <br /> 1 - Case/Watch <br /> 2 - Lateral/External |   
| Lead Status | Lead Info [1:0] <br /> 0 - OFF  <br /> 1 - ON  | 
| Data (Timestamp& Data) | All data is in 8-byte doubles format. Dependent on Slot Info. The double type complies with the IEC 60559:1989 (IEEE 754) standard for binary floating-point arithmetic. See: [DoubleDataFormat](https://docs.microsoft.com/en-us/dotnet/api/system.bitconverter.getbytes?view=netframework-4.7.2%23System_BitConverter_GetBytes_System_Double_). &emsp; Data format : [TS, ECG, HR] |   


&nbsp;  


   
### **TEMPERATURE:**   

| 0 | 1-2 |	3-4 | 5 | 6-8 | 9 - 10 | 11 -... |    
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |   
| Source | Length | Seq No | No of Sample | Reserved (Header Info) | Reserved (Info) | Data (double – 8bytes each) |    


&nbsp;  


|  |  |   
|:---|:---|   
| Source | 0xC4 – Temperature data packets |       
| Length | Total UDP Packet Length |    
| Seq No | Sequence number for packet count from 0 to 0xFFFF, rolls over |      
| No of Sample | Number of samples in the packet |   
| Data (Timestamp& Data) | All data is in 8-byte doubles format. Dependent on Slot Info. The double type complies with the IEC 60559:1989 (IEEE 754) standard for binary floating-point arithmetic. See: [DoubleDataFormat](https://docs.microsoft.com/en-us/dotnet/api/system.bitconverter.getbytes?view=netframework-4.7.2%23System_BitConverter_GetBytes_System_Double_). &emsp; Data format : [TS, Temp1, Temp2] |   


&nbsp;  


   
### **EDA:**   

| 0 | 1-2 |	3-4 | 5 | 6-8 | 9 - 10 | 11 -... |    
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |   
| Source | Length | Seq No | No of Sample | Reserved (Header Info) | Reserved (Info) | Data (double – 8bytes each) |    


&nbsp;  


|  |  |   
|:---|:---|   
| Source | 0xC3 – EDA data packets |       
| Length | Total UDP Packet Length |    
| Seq No | Sequence number for packet count from 0 to 0xFFFF, rolls over |      
| No of Sample | Number of samples in the packet |   
| Impedance /Admittance | Sensor Info [3:0] <br /> 0 - Impedance <br /> 1 - Admittance |  
| Data (Timestamp& Data) | All data is in 8-byte doubles format. Dependent on Slot Info. The double type complies with the IEC 60559:1989 (IEEE 754) standard for binary floating-point arithmetic. See: [DoubleDataFormat](https://docs.microsoft.com/en-us/dotnet/api/system.bitconverter.getbytes?view=netframework-4.7.2%23System_BitConverter_GetBytes_System_Double_). &emsp; Data format : [TS, Module, Phase] |   


&nbsp;  

The Graph data is packetized and sent via the port settings as specified in the Settings window.  

&nbsp;  

![FN35](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/blob/main/Wiki/Images/Figure20UDPSettingsforDataTransfer.png)    
_Figure 35: UDP Settings for Data Transfer_   

&nbsp;  
In the Multiview the UDP transfer is enabled as shown in figure below.

&nbsp;  

![FN36](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/blob/main/Wiki/Images/Figure36MultiviewUDPenable.png)    
_Figure 36: Multiview UDP enable_   
  
&nbsp;  

The AWT External Modules which contains the parser to extract the data from the Wavetool to different applications such as:
- Python  
- LabView  
- Matlab  

These parser modules and examples to get the data out from Wavetool can be found in 
[https://github.com/analogdevicesinc/ApplicationsWaveTool](https://github.com/analogdevicesinc/ApplicationsWaveTool).

&nbsp;  

### &emsp; 3.6 Logging Data in Local Files    

Raw data can be logged in local files which are stored in JSON or CSV file format.  

&nbsp;  

![FN37](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/blob/main/Wiki/Images/Figure22OpenLog.png)    
_Figure 37 : Open Log_   

&nbsp;  

After the log stops the click to open log hyperlink showed in the bottom of the view. By clicking the hyperlink opens the location where the log stored.  
The log folder can be opened from the open logs folder in settings window logging tab.  

&nbsp;  

![FN38](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/blob/main/Wiki/Images/figure_38_logging_settings.png)    
_Figure 38: Logging Settings_    
  
&nbsp;  
  
The log folder contains the m2m2, JSON and CSV files  

&nbsp;  

![FN39](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/blob/main/Wiki/Images/Figure24LogFolder.png)    
_Figure 39: Log Folder_   
  
&nbsp;  

![FN40](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/blob/main/Wiki/Images/Figure25LogFiles.png)    
_Figure 40: Log Files_   
  
&nbsp;  

The m2m2 file is the log file that was retrieved from the device   
The CSV and JSON folders contain equivalent files generated from the m2m2 file  

The CSV folder contains the logging data and summary  
  
&nbsp;  

![FN41](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/blob/main/Wiki/Images/Figure26CSVFolder.png)    
_Figure 41: CSV Folder_    
  
&nbsp;  

ADPDAppStream_Combined_CSV log file is shown below  
&nbsp;  
![FN42](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/blob/main/Wiki/Images/Figure27CSVData.png)    
_Figure 42: CSV Data_      
  
&nbsp;  

JSON folder contains the JSON file which is converted from the m2m2 file  

&nbsp;  

![FN43](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/blob/main/Wiki/Images/Figure28JSONFolder.png)    
_Figure 43 : JSON Folder_      

&nbsp;  

![FN44](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/blob/main/Wiki/Images/Figure29JSONData.png)    
_Figure 44: JSON Data_      
  
&nbsp;  

### &emsp; 3.7 NAND Flash Logging   

When a user wants to log data the watch they can enable the NAND flash logging.  
While the NAND flash logging, the user can go to any other application and stream and stop the data, that doesn’t affect the NAND flash logging. NAND flash logging stops when the user disables the logging.  

&nbsp;   

#### &emsp; 3.7.1 Logging in NAND Flash   	  
Logging of data into the Nand flash can be enabled by modifying the settings in Wavetool.  
- Connect to the watch using BLE  
- Open Wavetool Main window  
- Open Settings -> Log -> Logging  
&nbsp;  

![FN45](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/blob/main/Wiki/Images/Figure_45_Logging_Settings_in_Main_window.png)    
_Figure 45: Logging Settings in Main window_     
  
&nbsp;  
- Select what will be logged and enter a use ID which will be stored in summary file for reference  
- Turn logging on in the respective view.

&nbsp;  

![FN46](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/blob/main/Wiki/Images/Figure31NANDFlashLoggingSettings.png)    
_Figure 46: NAND Flash Logging Settings_     
  
&nbsp;   

#### &emsp; 3.7.2 Retrieving data from NAND Flash	  

&emsp; Assuming data is logged into the NAND flash in the watch, follow the below steps to retrieve the data from the NAND flash  
- Connect the Perseus watch to the Wavetool via USB  
- Open Wavetool Software Main window  
- Go to Settings -> Log -> Download Logs  
- Select the relevant Log file to download  
- Click on ‘Get Log’ to save the log to the PC  
- Click on ‘Open Logs’ to open the folder where the logs are stored on the PC.  
- The m2m2 file is the log file that was retrieved from the firmware.  
- The CSV and JSON files folders contain equivalent files generated from the M2M2 file in the Wavetool.  
- Click on ‘FS Clear’ to clear the logs on the NAND Flash   
- Click on ‘FS Reset’’ to reset filesystem. Note that this will clear all logs on the NAND Flash   

&nbsp;   

![FN47](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/blob/main/Wiki/Images/Figure32DownloadLogfromNANDFlash.png)    
_Figure 47: Download Log from NAND Flash_     
  
&nbsp;   
&nbsp;   

***

## 4. FAQs


### &emsp; 4.1 What happens when a connection fails?   

&emsp; If the connection fails, the following alert will be displayed.   

![F33](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/blob/main/Wiki/Images/Figure33ConnectionFailed.png)    
_Figure 33 : Connection Failed_     
  
&emsp; If BLE doesn’t respond the following alert will be displayed.  

![F34](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/blob/main/Wiki/Images/Figure34BLEConnectionFailure.png)    
_Figure 34 : BLE Connection Failure_     
   
### &emsp; 4.2 Can I stream data when NAND flash logging is enabled?     
&emsp; Yes. We can stream the data when NAND flash logging is enabled.   

### &emsp; 4.3 What are the restrictions of streaming data using BLE?     
&emsp; The maximum rate that can be streamed over BLE is 6.5KB/sec. Any configuration to run more that that rate will result in noisy signal and packet loss.    

### &emsp; 4.4 How do I change the Filter settings in JSON file?     
&emsp; To change an existing filter property, edit the **‘<WAVETOOL_INSTALL_FOLDER >\etc\FilterConfig\FilterType.json’** file.   
&emsp; **‘FilterName’**: Some specific name for the filter to be listed in the dropdown of the Wavetool FilterType options    
&emsp; **‘PassType’**: Type of filter such as MOVING_AVG, DELAY, BPF, LPF, BIQUAD. Currently these are the only filter types supported in the Wavetool.    
&emsp; **‘LowFrequency_3db’**: This is the Low frequency cut off of the LPF and BPF filters   
&emsp; **‘HighFrequency_3db’**: This is the High frequency cut off of the BPF filter   

### &emsp; 4.5 How to flash firmware when firmware update gives the warning “Target not found”?   

&emsp;&emsp; 1. Select the watch COM port. Right click and select properties as like in the below image    

![FN50](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/blob/main/Wiki/Images/Figure50WatchCOMportproperties.png)    
_Figure 50 : Watch COM port properties_     

&emsp;&emsp; 2. Select Driver and click Update Driver      

![FN51](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/blob/main/Wiki/Images/Figure51Updatedriver.png)    
_Figure 51 : Update driver_   

&emsp;&emsp; 3. Select Browse my computer for driver software      

![FN52](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/blob/main/Wiki/Images/Figure52Browsedriversoftware.png)    
_Figure 52 : Browse driver software_     

&emsp;&emsp; 4. Select let me pick from a list of available drivers on my computer   

![FN53](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/blob/main/Wiki/Images/Figure53Picktheavailabledriveroncomputer.png)    
_Figure 53 : Pick the available driver on computer_    

&emsp;&emsp; 5. Deselect Show compatible hardware and select Nordic Semiconductor ASA, then from the Model select nRF Connect USB CDC ACM and click Next to update the driver    

![FN54](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/blob/main/Wiki/Images/Figure54Installthedriver.png)    
_Figure 54 : Install the driver_   

&emsp;&emsp; 6. Do the firmware update again    

&nbsp;  

***

## 5. TERMINOLOGY	  


| **Term** | **Description** |
| :--- | :--- |
| FW	| Firmware |   
| BLE	| Bluetooth Low Energy |   
| PPG	| Photoplethysmography |   
| ECG	| Electrocardiography |   
| SPO2	| Saturated Peripheral Oxygen |   
| ODR	| Output Data Rate |   
| MCU	| Micro Controller Unit |   
| AGC	| Automatic Gain Control |   
| HRM	| Heart Rate Measurement |   
| MIPS	| Million Instructions Per Second |   
| LT    | Low Touch Application |    

*** 

[Return - Table of Contents](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-User-Guide#table-of-contents)  
[Return - Top of the Page](https://github.com/ArrowElectronics/Vital-Signs-Monitoring/wiki/VSM-Watch-User-Guide)    
