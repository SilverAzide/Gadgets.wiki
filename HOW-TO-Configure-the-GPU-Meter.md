## HOW TO: Configure the GPU Meter
The GPU Meter gadget requires using the HWiNFO monitoring application. HWiNFO **must** be running in the background with the Sensors panel active. The HWiNFO plugin requires an extensive amount of configuration to successfully work with Rainmeter.

### To configure the GPU Meter, do the following:
1. Start HWiNFO if it is not already running. If you have not yet configured HWiNFO, [follow the instructions here](./HOW-TO-Configure-HWiNFO).
2. From the GPU Meter, click the wrench in the upper right corner to open the GPU Meter Settings.
3. Click the **Notepad** icon to display the HWiNFO configuration file, and carefully follow the instructions in the file to record the values for your various devices. You will need to open the **Shared Memory Viewer** by clicking the Viewer icon, and then use the application to determine the sensor and interface IDs for your system. Further instructions can be found in the configuration file, on the Rainmeter forums, and on the HWiNFO website.
4. Save the HWiNFO configuration file and click the blue **Refresh** icon in the Settingsto refresh Rainmeter.
5. If you configured HWiNFO to report temperatures in Fahrenheit, check the **Show Temperatures in °F** option.
   + If known, enter the maximum GPU fan speed in the **Max GPU Fan RPM** textbox; if unknown, enter a low number (e.g., `100`) and the GPU Meter will learn the maximum value over time.

---
Tips on using HWiNFO with Rainmeter can be found [here](https://forum.rainmeter.net/viewtopic.php?f=118&t=21939).<br>
For more information on HWiNFO, see the [HWiNFO](https://www.hwinfo.com/) website. The HWiNFO application can be downloaded [here](https://www.hwinfo.com/download/).<br>
The Rainmeter plugin can be downloaded [here](https://www.hwinfo.com/add-ons/) and documentation can be found [here](http://www.hwinfo.com/forum/Thread-Rainmeter-plug-in-for-HWiNFO-3-2).
