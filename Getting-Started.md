Please follow these steps carefully to ensure we get you playing GSPro as quickly as possible.

## Steps:

### A. Install Connector
1. Download the ZIP file for the [latest release](https://github.com/springbok/MLM2PRO-GSPro-Connector/releases)
2. Unzip the contents of the ZIP file into a directory of your choosing.

### B. Create/Update Configuration Files
The application will create a set of default device config files when you run it for the first time. By default, the iPhone/iPad config files are created using the AirPlay application, and for Android the EasyCast application. If you are happy with the default settings you can skip this step.
1. Run MLM2Pro-GSPro-Connector.exe which will create the default config files in the appdata directory:
```
appdata\
    device_iphone.json 
    device_ipad.json
    device_android.json
```
2. Edit the files you want to change and update the 'window_name' property to the window name of your screen mirror application.
```
"window_name": "AirPlay"
```    
3. Once the config files are updated you can press 'Q' to Quit the application. When you restart the application it will load the new settings.

For more information about the application config files see the [[Configuration Files]] section.

### C. Start Rapsodo MLM2PRO Application

1. Open the Rapsodo MLM2PRO app on your device.
2. Connect to your Launch Monitor.
3. Select Simulation --> Rapsodo Range. 
4. If using a phone, show all metrics by clicking on the arrow(<) next to "Ball Speed".
5. Mirror you device's screen to your PC so the Rapsodo Simulation Screen is shown.

### D. GSPro Connect

1. Open GSPRO and GSPRO Connect Open API window.
2. To test you can go to Range or Local Match.

### E. Set Region of Interest(ROI's)
The connector uses the screen mirror image of the Rapsodo Range to extract the required data, which it then sends to GSPro. As part of the initial setup you will need to specifiy the coordinates of each metric.

1. Start the connector if it's not already running, select the device from the device list:
```
Select the device you want to connect:
1 -- iphone
2 -- ipad
3 -- android
Q -- Keep selected device
```
2. If this is the first time you are running the connector for the selected device you will be prompted to specify the ROI's for the device:
```
Selected device: iphone
CONNECTOR || Checking for saved ROI's...
CONNECTOR || Saved ROI's not found, please define ROI's from your first shot.
- Press enter after you've hit your first shot and correctly resized the screen mirror window to remove black borders. -
```
3. After you've hit your shot, wait for the metrics to populate on the screen mirror of the Rapsodo Range.
4. Adjust the screen mirror window size so that the Rapsodo MLM2Pro app fills it with little or no black borders.
5. Go back to the connector and press the Enter key.
6. You will then be prompted to specify the coordinates for each metric by clicking first in the top left corner and then the bottom right.
```
Please select the ROI for Ball Speed.
Please select the region of interest (ROI).
...
```

7. Once coordinates for all metrics have been entered the menu will be displayed and the first shot should be processed and sent to GSPro.
```
CONNECTOR || Starting processing threads...
CONNECTOR || Connecting to GSPro...
CONNECTOR || Connector is ready
M -- Display Menu
R -- Reset ROI
G -- Reset GSPro Connection
T -- Test GSPro Connection
U -- Unpause Connector
C -- Change Connected Device
V -- Display Connector Version
Q -- Exit
CONNECTOR || Success: {"speed": 33.0, "spin_axis": 15.8, "total_spin": 3042.0, "hla": -3.5, "vla": 22.4, "club_speed": 26.0, "back_spin": 2927, "side_spin": 828}
```
8. You are done, you should now able to play.
9. The next time you restart the connector all the setting will automatically be loaded from the configuation file.


Next: [FAQ](FAQ)