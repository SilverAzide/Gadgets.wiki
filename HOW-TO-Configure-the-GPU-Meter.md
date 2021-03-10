## HOW TO: Configure the GPU Meter
The GPU Meter gadget requires using the HWiNFO monitoring application. HWiNFO **must** be running in the background with the Sensors panel active. The HWiNFO plugin requires an extensive amount of configuration to successfully work with Rainmeter.

### To configure HWiNFO and the GPU Meter, do the following:
1. Start HWiNFO and, if the Welcome screen appears, run the program.
2. Right-click the HWiNFO tray icon and select the **Settings** option.
3. On the Settings dialog, check the **Shared Memory Support** option. If your system has multiple GPUs, you can check the **Wake disabled GPUs** and **Poll sleeping GPUs** options if needed. Click **OK** to save your changes.
   + **IMPORTANT**: If you are using HWiNFO v7.0 or later, note that the "Shared Memory Support" option will automatically disable itself after _12 hours_ of use.  If you want this setting to be permanently enabled, you must purchase the HWiNFO Pro edition.  The GPU Meter is the only Gadget that requires HWiNFO.  If you are only using the All CPU Meter, SpeedFan is an alternative that fully supports all Gadget features.  CoreTemp can also be used but does not report fan speeds.
   + If you are using the free non-Pro version of HWiNFO and your Gadgets suddenly stop displaying temperature/fan/GPU data, you will need to re-enable the "Shared Memory Support" option.
   + Unless you need the latest features of HWiNFO, it is recommended you do not upgrade to v7.x or later (if possible). Be aware that at some point older versions will stop recognizing the latest motherboards, CPUs, GPUs, etc., and will become obsolete.
4. Right-click the HWiNFO tray icon and select the **Sensors** option.
5. At the bottom of the Sensors screen, click the **Configure Sensors** button.
6. Change the **Scan Interval** to `1000` milliseconds and click the **Set** button.
7. If you want temperatures in Fahrenheit, change the **Temperature Units** setting to **Fahrenheit**.
8. Click **OK** to save your changes and then minimize the window.
9. From the GPU Meter, click the wrench in the upper right corner to open the GPU Meter Settings.
10. Click the **Notepad** icon to display the HWiNFO configuration file, and carefully follow the instructions in the file to record the values for your various devices. You will need to open the **Shared Memory Viewer** by clicking the Viewer icon, and then use the application to determine the sensor and interface IDs for your system. Further instructions can be found in the configuration file, on the Rainmeter forums, and on the HWiNFO website.
11. Save the HWiNFO configuration file and click the blue **Refresh** icon to refresh Rainmeter.
12. Check the **Show Temperatures in °F** if needed to match your HWiNFO configuration.
13. If known, enter the maximum GPU fan speed in the **Max GPU Fan RPM** textbox; if unknown, enter a low number (e.g., `100`) and the GPU Meter will learn the maximum value over time.

---
Tips on using HWiNFO with Rainmeter can be found [here](https://forum.rainmeter.net/viewtopic.php?f=118&t=21939).<br>
For more information on HWiNFO, see the [HWiNFO](http://www.hwinfo.com/) website. The HWiNFO application can be downloaded [here](http://www.hwinfo.com/download.php). The Rainmeter plugin can be downloaded [here](http://www.hwinfo.com/addons.php) and documentation can be found [here](http://www.hwinfo.com/forum/Thread-Rainmeter-plug-in-for-HWiNFO-3-2).
