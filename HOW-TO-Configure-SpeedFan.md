## HOW TO: Configure SpeedFan
Using SpeedFan with Rainmeter skins requires installing the SpeedFan monitoring application. SpeedFan can be downloaded [here](http://www.almico.com/speedfan.php).

### SpeedFan Settings
SpeedFan's indexes to the temperature and fan values are dependent on your system configuration. Temperature and fan sensor data do not necessarily display in any particular order, which means the plug-in cannot tell the difference between a CPU core temperature and a hard drive temperature. Fortunately, SpeedFan allows manually ordering the temperature and fan sensors, so that items will appear in a predictable order. To configure SpeedFan, do the following:

1. After installing SpeedFan, start the application.
2. The main SpeedFan screen is the **Readings** tab, which will show your current fan speeds and device temperatures.<br>![SpeedFan Readings](https://github.com/SilverAzide/Gadgets/wiki/Images/SpeedFan.png)
   + NOTE: If you are missing some or all temperature data (in the right pane) or if you don't see any fan data (in the left pane), and you have a Dell laptop, click the **Configure** button and proceeed to step #6.
   + Click the **Configure** button.
3. On the Configure dialog, select the **Temperatures** tab. Use your mouse to drag and drop all the "Core" items to the top of the list and arrange them in order from lowest to highest. Unlike Intel CPUs, AMD CPUs have only a single "Core" temperature sensor, so arrange this sensor at the top of the list. The Gadgets do not use any other temperature sensors at this time, so the remaining temperature sensors can be ignored.<br>![SpeedFan Configure Temperatures](https://github.com/SilverAzide/Gadgets/wiki/Images/SpeedFan-Configure-Temperatures.png)
4. Select the **Fans** tab. Arrange your CPU fan at the top of the list. It may be difficult for you to tell which fan in the list is your CPU fan, so you may need to do a little experimentation to determine which fans are which.<br>![SpeedFan Configure Fans](https://github.com/SilverAzide/Gadgets/wiki/Images/SpeedFan-Configure-Fans.png)
5. Select the **Options** tab. In the **Tray bar** section, check the **start minimized** and **static icon** options. For the optimal user experience, check the **Minimize on close** option.<br>![SpeedFan Configure Options](https://github.com/SilverAzide/Gadgets/wiki/Images/SpeedFan-Configure-Options.png)
6. If you have a Dell laptop, you must check the **Enable DELL support** option. Click **OK** to save your change and return to the **Details** tab. If you still do not see your fans and/or temperatures, restart SpeedFan. Return to step #2.
7. Finally, on the **Options** tab, **_do not_** change the temperature option to Fahrenheit. The temperature option must stay set to **Celsius**. The SpeedFan plug-in will handle any temperature conversions for you.
8. Click the **OK** button to save your changes, then **Minimize** the SpeedFan window.

### OK, What's Next?
The configuration of SpeedFan is complete at this point. The final step is to configure your All CPU Meter Gadget.

+ [HOW TO: Configure the All CPU Meter to show core temperatures](./HOW-TO-Configure-the-All-CPU-Meter-to-show-core-temperatures#using-speedfan)

---
For more information on the SpeedFan plug-in for Rainmeter, see the [SpeedFan](https://docs.rainmeter.net/manual/plugins/speedfan/) documentation.
