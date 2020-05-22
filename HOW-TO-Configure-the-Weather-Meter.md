## HOW TO: Configure the Weather Meter
To display the weather in your location, the Weather Meter gadget must be configured with the **Location Code** used by [The Weather Channel](https://weather.com/). The Weather Channel supports three (3) different location code formats: "long" codes, "short" codes (the legacy format codes, which include ZIP codes and postal codes), and decimal latitude and longitudes.

### To configure your gadget to use decimal latitude/longitude codes, do the following:
1. Open the Settings for the Weather Meter by clicking the wrench icon in the upper right corner.
2. Click the **Search** icon (magnifying glass) to open the Location Search window.
3. In the search box, enter your city and country (e.g., "London, UK" or "Manhattan, NY, US"), and press Enter. To get more precise coordinates, you can enter street addresses in addition to city, and state/country names (e.g., "1600, Pennsylvania, Washington, DC"). Note that it is best to use commas between house numbers and street names as each component of the address is a different search term.
4. From the list of locations, click the entry that matches the location you want. Your gadget will refresh and show the current weather at your location.
5. Alternatively, you can use Google Maps to find your coordinates.
    * Open your browser and go to <https://www.google.com/maps/>.
    * Find the location you want to use and left-click the map to drop a pin, or right-click the map and select "What's here?".
    * In the small pop-up window, click the location coordinates to be taken to that location.
    * In the left pane, select the _decimal_ coordinates and copy them to your Windows clipboard (do **not** select the DMS coordinates).
    * Paste the coordinates into the **Location Code** text box in the Weather Meter Settings, being sure to remove any spaces after the comma (e.g., `40.781240,-73.966547`), then hit Enter. Your gadget will refresh and show the current weather at your location.

### To configure your gadget to use the "long" location codes, do the following:
1. Open your browser and go to <https://weather.com/>.
2. On The Weather Channel home page, enter your city and country in the search box (e.g., "London, UK" or "New York, NY, US"), and press Enter. You can also enter US ZIP codes or postal codes.
3. When you find your correct location you will be taken to the page where the weather is displayed.
4. Check the URL displayed in the address bar of your browser. It should look something like:<br>
`https://weather.com/weather/today/l/f892433d7660da170347398eb8e3d722d8d362fe7dd15af16ce88324e1b96e70`.
5. The location code is the 64-character hex string shown at the end of the URL ("`f892433d7660da170347398eb8e3d722d8d362fe7dd15af16ce88324e1b96e70`"). Select this text and copy it to your Windows clipboard.
6. Open the Settings for the Weather Meter by clicking the wrench icon in the upper right corner.
7. Paste the text into the **Location Code** text box and hit Enter. Your gadget will refresh and show the current weather at your location.

### To configure your gadget to use the "short" or "legacy" location codes, do the following:
1. Open your browser and go to <https://weather.codes> and search for your location (e.g., "London" or "New York").
2. A list of 8-character codes will be shown (e.g., "USNY0998"). Select the code that most applies to your desired location and copy it to your Windows clipboard.
3. Open the Settings for the Weather Meter by clicking the wrench icon in the upper right corner.
4. Paste the text into the **Location Code** text box and hit Enter. Your gadget will refresh and show the current weather at your location.
5. Please note that ZIP code and postal codes are also valid location code entries (e.g., "10019").

---
:bulb: **Tips:**
* In the Weather Meter, click the weather icon to pop up the 5-Day Forecast.
* Click the location name to go to the location on Google Maps.  Note that the map will show the center of the region where the observation station is located, nearest to your selected coordinates.
