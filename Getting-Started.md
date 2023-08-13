Please follow these steps carefully to ensure we get you playing GSPro as quickly as possible.

## Quick Start

Either follow the steps below or you can watch a short installation & setup video [here](https://www.youtube.com/watch?v=zIqcbsEn4VM)

## Steps:

### A. Install Connector
1. Download the ZIP file for the [latest release](https://github.com/springbok/MLM2PRO-GSPro-Connector/releases)
2. Unzip the contents of the ZIP file into a directory of your choosing.
3. Start the connector by running the MLM2Pro-GSPro-Connector.exe, no need to run it as Administrator.

### B. Devices
The application keeps all device specific settings in device configuration files stored in the 'appdata' sub-directory. When you run the application for the first time, 
by default, the iPhone and iPad config files are created using the AirPlay screen mirror application, and for Android the EasyCast application.

If you want to add new devices or use a different screen mirror app please see [[Device Management]]

### C. Start Rapsodo MLM2PRO Application

1. Open the Rapsodo MLM2PRO app on your device.
2. Connect to your Launch Monitor.
3. Select Simulation --> Rapsodo Range. 
4. If you are using a phone, show all metrics by clicking on the arrow(<) next to "Ball Speed".
5. Mirror you device's screen to your PC so the Rapsodo Simulation Screen is shown.

### D. GSPro Connect

1. Open GSPRO and GSPRO Connect Open API window.
2. To test the connector is working correctly you can go to the Range within GSPro.

### E. Set Region of Interest(ROI's)
The connector uses the screen mirror image of the Rapsodo Range to extract the required metrics, which it then sends to GSPro. As part of the initial setup you will need to specifiy the coordinates of each metric.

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
9. The next time you start the connector all the setting will automatically be loaded from the device configuation file. You will need to do the above for each device you want to use.
10. **Please note: the screen mirror app must not be minimized, if it is, the application will automatically restore it.**
