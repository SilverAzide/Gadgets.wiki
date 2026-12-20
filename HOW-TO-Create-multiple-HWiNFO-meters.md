<!-- markdownlint-disable MD059 -->
<!-- markdownlint-disable-next-line MD041 -->
## HOW TO: Create multiple HWiNFO Meters

You can easily configure your Gadgets to show multiple HWiNFO Meters simultaneously. To do this you simply make copies of the `HWiNFO Meter` folder with different names, as follows:

1. Navigate to your Gadgets installation folder, typically `C:\Users\<username>\Documents\Rainmeter\Skins\Gadgets`.
2. Create additional `HWiNFO Meter` folders under the `Gadgets` folder; for example, "HWiNFO&nbsp;Meter&nbsp;(Fans)", "HWiNFO&nbsp;Meter&nbsp;(Drive&nbsp;Temps)".
3. Copy all the files and subfolders from the main `HWiNFO Meter` folder into the new folders.
4. Right-click the Rainmeter icon in the system tray and select the **Refresh all** option to refresh Rainmeter.
5. Select the new HWiNFO Meter gadgets and configure each one as needed. Please note that while each gadget is independent, they do share a few common settings like backgrounds and colors.

<!-- markdownlint-disable-next-line MD033 -->
:bulb: **Tip:**<br/>
To customize the HWiNFO Meter title and icon, navigate to the `HWiNFO Meter` folder (or folders, if you've created copies) and open the `Variables.inc` file with your preferred text editor. Change the `Title` variable to the title you prefer (e.g., "Fan&nbsp;Meter", "Drive&nbsp;Temps", etc.). Change the `Icon` variable to point to a Rainmeter-compatible image (PNG, JPG, BMP) on your PC. To ensure that the image is retained even when upgrading the Gadgets to a newer version, ensure that the image file is _not_ located in the Gadgets folder or any subfolder. When Rainmeter upgrades a skin suite, it moves the entire folder structure under the `Rainmeter\Skins\@Backup` folder, which will cause your settings to point to a file that no longer exists.

---
<!-- markdownlint-disable MD033 -->
Tips on using HWiNFO with Rainmeter can be found [here](https://docs.rainmeter.net/tips/hwinfo/).<br>
For more information on HWiNFO, see the [HWiNFO](https://www.hwinfo.com/) website. The HWiNFO application can be downloaded [here](https://www.hwinfo.com/download/).<br>
