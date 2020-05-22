## HOW TO: Configure the All CPU Meter to show fan usage
The All CPU Meter gadget can be configured to display fan usage when used in conjunction with either the SpeedFan or HWiNFO monitoring applications. The application **must** be running in the background. The All CPU Meter and GPU Meter gadgets share fan settings, so both gadgets will need to be configured (HWiNFO-specific settings can be ignored if using SpeedFan).

### Using SpeedFan
SpeedFan's indexes to the fan values are dependent on your system configuration. As a result, SpeedFan must be configured so that All CPU Meter will monitor the proper fan. To configure SpeedFan, do the following:
1. Open SpeedFan and click the **Configure** button.
2. If you have not already configured the temperatures, follow the SpeedFan instructions [here](./HOW-TO-Configure-the-All-CPU-Meter-to-show-core-temperatures#using-speedfan).
3. In the SpeedFan Configuration window, select the **Fans** tab.
4. Reorder the Fan entries by dragging the items up or down in the list, so that your CPU fan is the first item in the list (it may be difficult to tell which fan is the CPU fan; you will need to determine this yourself).
5. Click **OK** and minimize the SpeedFan app.
6. From the **_GPU Meter_**, click the wrench icon in the upper right corner to open the GPU Meter Settings to access fan configuration options.
7. Check the **Calculate % Fan Usage** option (required since SpeedFan does not report fan usage as a percentage).
8. If known, enter the maximum CPU fan speed in the **Max CPU Fan RPM** textbox; if unknown, enter a low number (e.g., `500`) and All CPU Meter will learn the maximum value over time.
9. From the All CPU Meter, click the wrench icon in the upper right corner to open the All CPU Meter Settings skin.
10. Check the **Show Core Temperatures** and **Show Fan Usage** options (both options must be checked).

### Using HWiNFO
The HWiNFO plugin requires an extensive amount of configuration to successfully work with Rainmeter. To display CPU fan usage in the All CPU Meter gadget, do the following:
1. Open HWiNFO and on the main screen click the Sensors button on the toolbar. Alternatively, you can right-click the HWiNFO tray icon and select the Sensors option.
2. At the bottom of the Sensors screen, click the **Configure Sensors** button.
3. Change the **Scan Interval** to `1000` milliseconds and click the **Set** button.
4. If you want temperatures in Fahrenheit, change the **Temperature Units** setting to **Fahrenheit**.
5. Click **OK** to save your changes and then minimize the window.
6. From the All CPU Meter, click the wrench icon in the upper right corner to open the All CPU Meter Settings.
7. Click the **Notepad** icon to display the HWiNFO configuration file, and carefully follow the instructions in the file to record the values for your various devices. You will need to open the **Shared Memory Viewer** by clicking the Viewer icon, and then use the application to determine the sensor and interface IDs for your system. Further instructions can be found in the configuration file, on the Rainmeter forums, and on the HWiNFO website.
8. Check the **Show Core Temperatures** and **Show Fan Usage** options (both options must be checked).

---
For more information on the Rainmeter plugins, see the [SpeedFan](https://docs.rainmeter.net/manual/plugins/speedfan) documentation.<br>Tips on using HWiNFO with Rainmeter can be found [here](https://forum.rainmeter.net/viewtopic.php?f=118&t=21939).<br>
For more information on HWiNFO, see the [HWiNFO](http://www.hwinfo.com/) website. The HWiNFO application can be downloaded [here](http://www.hwinfo.com/download.php). The Rainmeter plugin can be downloaded [here](http://www.hwinfo.com/addons.php) and documentation can be found [here](http://www.hwinfo.com/forum/Thread-Rainmeter-plug-in-for-HWiNFO-3-2).
