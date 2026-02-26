# HamClockCYD
## Clock For Amateur Radio Operators using a CYD (Cheap Yellow Display)

Ham Clock is intended for use in a Ham shack. It is implemented using inexpensive components:

The software is Arduino, using lvgl graphics library to implement the UI. The UI implementation was aided through the use of the excellent “EEZ Studio” software. The UI design is tab based including tabs for:
|  |  |
|:--------------------------------------------------|:--------------------------------------------------|
|CYD (Cheap Yellow Display). This component includes a 320x240 color LCD display, and a resistive touch screen.|<img src="../images/CYD_Front.jpg" width="300">|
|An I2C BME280 Temperature/Humidity Sensor|<img src="images/BME280.jpg" width="300">|
|An I2C DS3231 Realtime clock|<img src="images/RTC.jpg" width="300">|

The software is Arduino, using lvgl graphics library to implement the UI. The UI implementation was aided through the use of the excellent “EEZ Studio” software. The UI is implemented as a set of tabs:

1.	Clock – This tab is the default display and includes|
1.1.	UTC Time and date|
1.2.	Zone 1 (Home zone) Time and date
1.3.	Zone 2 Time and date
1.4.	Seconds display
1.5.	Temperature, Humidity, Barometric pressure and Altimeter from the BME280 sensor.
1.6.	Sunrise/Sunset times for Zone 1
1.7.	Call sign
1.8.	Indicators for WiFi, Updating time/Date from Internet (optional), Weather from open weather (Optional), Solar Conditions (Optional)
<img src="ClockTab.png" width="300">

2.	Weather – This tab will be active if WiFi is enabled and configured and the Weather option is enabled. If enabled the info is pulled from the internet every 10 minutes. The tab display includes:
2.1.	Current Temperature. Feels like, Humidity
2.2.	Weather conditions
2.3.	Wind speed, direction, gust speed
2.4.	Forecast high/low and cloud coverage
<img src="weatherTab.png" width="300">

3.	Solar Conditions – This tab will be active if WiFi is enabled and configured and the Solar option is enabled. If enabled the info is pulled from n0nbh’s solar forecast every 3 hours. The tab display includes:
3.1.	Solar Conditions
3.2.	Calculated band conditions
3.3.	VHF band conditions
<img src="SolarTab.png" width="300">

4.	Tools – This tab controls various options and settings include:
4.1.	Display backlighting settings
4.2.	Call sign setting
4.3.	Enable for WiFi Time-sync. If WiFi is configured and enabled, time will be updated every 24 hours.
4.4.	Enable for WiFi Solar conditions. If WiFi is configured and enabled, solar conditions will be updated from Open Weather every 10 minutes. If disabled the info on the Solar tab will be hidden.
4.5.	Enable for WiFi Weather. If WiFi is configured and enabled, weather will be updated from n0nbh every 3 hours. If disabled, the info on the Weather tab will be hidden.
4.6.	Enable for WiFi. Controls if WiFi will be used. If disabled will disable Time sync, Solar and weather. 
4.7.	Zone one and two UTC offsets
4.8.	Temperature setting (Imperial or Metric).
4.9.	Clear settings control. This control will clear out all settings.
4.10.	Manual Set Time control. Using this control will pop up further controls for manually setting the RTC. The time/date should be UTC.
4.11.	WiFi control. This control will put the WiFi into AP mode. This will start an AP SSID, “HamClock_AP” with a password of “HamClock”. Connect to this AP and launch a browser and connect to 192.168.4.1. This webpage will collect the SSID and password for the WiFi you will be using. There is a field for collecting Open Weather 
4.12.	parameters including:
4.12.1.	API Key 
4.12.2.	Latitude
4.12.3.	Longitude
<img src="ToolsTab.png" width="300">

5.	Connect the RTC and the Temperature sensor to the Extended IO port (I2C connection
<img src="HamClock.png" width="300">

