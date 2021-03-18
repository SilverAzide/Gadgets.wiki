## HOW TO: Configure HWiNFO
Using HWiNFO with Rainmeter skins requires two components: the HWiNFO monitoring application and a Rainmeter plug-in for HWiNFO. HWiNFO runs in the background while the plug-in reads sensor data from the application and makes it available to Rainmeter skins. HWiNFO can be downloaded [here](https://www.hwinfo.com/download/). The Rainmeter plug-in for HWiNFO is supplied with the Gadgets, so no additional download is needed.

> ##### IMPORTANT
> Beginning with HWiNFO v7.0, the application is changing from being free to a "freemium" model. The author of HWiNFO wrote [an explanation](https://www.hwinfo.com/forum/threads/important-changes-to-hwinfo64-coming-soon.7092/) of this change and why it was necessary. The free version of HWiNFO will limit the functionality of a feature called **Shared Memory Support**. This feature necessary for third-party applications to work, such as the Rainmeter plug-in for HWiNFO. Starting with v7.0, the free version of HWiNFO will automatically disable the Shared Memory Support option after 12 hours of use. Once 12 hours elapses, you will need to manually re-enable the option again. If you would like the option to stay permanently enabled, you will need to purchase **HWiNFO Pro**.
> 
> Please note that older versions of HWiNFO will remain free to use forever. If you do not need the features of HWiNFO v7.0 and later, you can use HWiNFO v6.42 (or earlier) instead. Older versions can be found [here](https://www.fosshub.com/HWiNFO-old.html). Be aware that at some point older versions will stop recognizing the latest motherboards, CPUs, GPUs, etc., and will become obsolete.

### HWiNFO Settings
The first step is to configure the HWiNFO settings.

1. After installing HWiNFO, start the application.
2. For the best user experience, check the **Sensors-only** option. Next, click the **Settings** button.<br>![HWiNFO Welcome](https://github.com/SilverAzide/Gadgets/wiki/Images/HWiNFO-Welcome.png)
3. On the Settings dialog, make sure to check the **Shared Memory Support** option. _If you are using the free version of HWiNFO 7.0 or later, you will need to repeat this step after every 12 hours of use!_
4. If you would like HWiNFO to start automatically when you log into Windows, check the **Auto Start** option. If you are using an older version of HWiNFO and do not wish to upgrade to the latest version, be sure to uncheck the **Automatic Update** option (if you are using HWiNFO Pro v7.0 or later, leave this option checked if desired).<br>![HWiNFO Settings](https://github.com/SilverAzide/Gadgets/wiki/Images/HWiNFO-Settings.png)
5. If your computer has multiple GPUs, you may need to check the **Poll Sleeping GPUs** option if HWiNFO cannot find your GPU when it is inactive.
6. Click **OK** to save your changes. On the Welcome screen click **Run** to run HWiNFO.

### Sensor Settings
The next step is to configure the sensors.

1. Right-click the HWiNFO tray icon and select the **Sensors** option.
2. At the bottom of the Sensors screen, click the **Configure Sensors** button (gear icon).<br>![HWiNFO Sensor Settings](https://github.com/SilverAzide/Gadgets/wiki/Images/HWiNFO-Sensor-Settings.png)
3. In the **Polling Period** section, change the **Global** option to `1000` milliseconds and click the **Set** button.
4. If you want temperatures in Fahrenheit, change the **Temperature Units** setting to **Fahrenheit**.
5. Check the **Show all fans (including stopped or not present)** option. Normally, HWiNFO will only show fans that are running (or have run since the program was started). This can make configuration of your Gadgets difficult, especially for laptops where the fans do not run all the time.
6. Click **OK** to save your changes.
7. On the Sensor Settings diloag, click the **Close and Save Changes** button (blue 'X' icon) to minimize the window.

### OK, What's Next?
The configuration of HWiNFO is complete at this point. The final &mdash; and most tedious &mdash; step is to configure your Gadgets to work with the Rainmeter plug-in for HWiNFO.

+ [HOW TO: Configure the All CPU Meter to show core temperatures](./HOW-TO-Configure-the-All-CPU-Meter-to-show-core-temperatures#using-hwinfo)
+ [HOW TO: Configure the All CPU Meter to show fan usage](./HOW-TO-Configure-the-All-CPU-Meter-to-show-fan-usage#using-hwinfo)
+ [HOW TO: Configure the GPU Meter](./HOW-TO-Configure-the-GPU-Meter)

---
Tips on using HWiNFO with Rainmeter can be found [here](https://forum.rainmeter.net/viewtopic.php?f=118&t=21939).<br>
For more information on HWiNFO, see the [HWiNFO](https://www.hwinfo.com/) website. The HWiNFO application can be downloaded [here](https://www.hwinfo.com/download/).<br>
The Rainmeter plug-in for HWiNFO can be downloaded [here](https://www.hwinfo.com/addons/) and documentation can be found [here](https://www.hwinfo.com/forum/Thread-Rainmeter-plug-in-for-HWiNFO-3-2).