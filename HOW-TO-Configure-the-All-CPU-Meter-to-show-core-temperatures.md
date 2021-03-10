## HOW TO: Configure the All CPU Meter to show core temperatures
The All CPU Meter gadget can be configured to display core temperatures when used in conjunction with the CoreTemp, SpeedFan, or HWiNFO monitoring applications. The application **must** be running in the background.

### Using CoreTemp
CoreTemp does not require any special configuration to succesfully work with the All CPU Meter gadget. However, the Rainmeter CoreTemp plugin does not handle temperature unit conversion; the plugin relies on the CoreTemp application to do the conversion. By default, CoreTemp reports temperatures in Celsius. To configure CoreTemp, do the following:
1. If you want temperatures to be shown in Fahrenheit, open CoreTemp and select **Options** > **Settings** > **Display** tab. Check the **Display temperatures in Fahrenheit** option and click **Apply**.
2. From the All CPU Meter, click the wrench icon in the upper right corner to open the All CPU Meter Settings skin.
3. Check the **Show Core Temperatures** option.
4. If you want temperatures to be shown in Fahrenheit, check the **Show Temperatures In °F** option.
5. Users with AMD CPUs should uncheck the **Show Temperatures Per-Core** option and check the **Override TjMax** option. AMD CPUs do not report temperatures on a per-core basis, nor do they report the TjMax value.

### Using SpeedFan
SpeedFan does not report temperatures in a consistent manner; the indexes to the temperature values are dependent on your system configuration. As a result, SpeedFan must be configured so that the All CPU Meter will report the proper temperatures. To configure SpeedFan, do the following:
1. Open SpeedFan and click the **Configure** button. Select the **Temperatures** tab.
2. Drag each of the items labeled "Core" to the top of the list, so that all your CPU cores are ordered sequentially as the first set of temperature values. If you have an AMD CPU and individual core temperatures are not available, select the overall CPU temperature and drag this item to the top of the list.
3. Click the **Options** tab and ensure the **Celsius** option is selected (this is a requirement of the Rainmeter plugin). Click **OK**.
4. From the All CPU Meter, click the wrench icon in the upper right corner to open the All CPU Meter Settings skin.
5. Check the **Show Core Temperatures** option.
6. If you want temperatures to be shown in Fahrenheit, check the **Show Temperatures In °F** option.
7. Users with AMD CPUs should uncheck the **Show Temperatures Per-Core** option, because AMD CPUs do not report temperatures on a per-core basis. If the **Show Temperatures Per-Core** option is unchecked, the **Override TjMax** option _must_ be checked because SpeedFan cannot report this value even for Intel CPUs.

### Using HWiNFO
The HWiNFO plugin requires an extensive amount of configuration to successfully work with Rainmeter. Once successfully configured, the main HWiNFO application handles temperature unit conversion; the HWiNFO plugin relies on the main HWiNFO application to do the conversion. By default, HWiNFO reports temperatures in Celsius. To configure HWiNFO, do the following:
1. Start HWiNFO and, if the Welcome screen appears, run the program.
2. Right-click the HWiNFO tray icon and select the **Settings** option.
3. On the Settings dialog, check the **Shared Memory Support** option. Click **OK** to save your changes.
   + **IMPORTANT**: If you are using HWiNFO v7.0 or later, note that the "Shared Memory Support" option will automatically disable itself after _12 hours_ of use.  If you want this setting to be permanently enabled, you must purchase the HWiNFO Pro edition.  The GPU Meter is the only Gadget that requires HWiNFO.  If you are only using the All CPU Meter, SpeedFan is an alternative that fully supports all Gadget features.  CoreTemp can also be used but does not report fan speeds.
   + If you are using the free non-Pro version of HWiNFO and your Gadgets suddenly stop displaying temperature/fan/GPU data, you will need to re-enable the "Shared Memory Support" option.
   + Unless you need the latest features of HWiNFO, it is recommended you do not upgrade to v7.x or later (if possible). Be aware that at some point older versions will stop recognizing the latest motherboards, CPUs, GPUs, etc., and will become obsolete.
4. Right-click the HWiNFO tray icon and select the **Sensors** option.
5. At the bottom of the Sensors screen, click the **Configure Sensors** button.
6. In the **Polling Period** section, change the **Global** option to `1000` milliseconds and click the **Set** button.
7. If you want temperatures in Fahrenheit, change the **Temperature Units** setting to **Fahrenheit**.
8. Click **OK** to save your changes and then minimize the window.
9. From the All CPU Meter, click the wrench icon in the upper right corner to open the All CPU Meter Settings.
10. Click the **Notepad** icon to display the HWiNFO configuration file, and carefully follow the instructions in the file to record the values for your various devices. You will need to open the **Shared Memory Viewer** by clicking the Viewer icon, and then use the application to determine the sensor and interface IDs for your system. Further instructions can be found in the configuration file, on the Rainmeter forums, and on the HWiNFO website.
11. In the Settings, check the **Show Core Temperatures** option.
12. If you want temperatures to be shown in Fahrenheit, check the **Show Temperatures In °F** option.
13. Users with AMD CPUs should uncheck the **Show Temperatures Per-Core** option and check the **Override TjMax** option. AMD CPUs do not report temperatures on a per-core basis, nor do they report the TjMax value.

---
For more information on the Rainmeter plugins, see the [CoreTemp](https://docs.rainmeter.net/manual/plugins/coretemp) and [SpeedFan](https://docs.rainmeter.net/manual/plugins/speedfan) documentation.<br>Tips on using HWiNFO with Rainmeter can be found [here](https://forum.rainmeter.net/viewtopic.php?f=118&t=21939).<br>
For more information on HWiNFO, see the [HWiNFO](http://www.hwinfo.com/) website. The HWiNFO application can be downloaded [here](http://www.hwinfo.com/download.php). The Rainmeter plugin can be downloaded [here](http://www.hwinfo.com/addons.php) and documentation can be found [here](http://www.hwinfo.com/forum/Thread-Rainmeter-plug-in-for-HWiNFO-3-2).