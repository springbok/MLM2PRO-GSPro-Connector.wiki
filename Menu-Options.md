You can display the menu options at anytime by pressing the 'M' key.
```
M -- Display Menu
R -- Reset ROI
G -- Reset GSPro Connection
T -- Test GSPro Connection
U -- Unpause Connector
C -- Change Connected Device
V -- Display Connector Version
Q -- Exit
```
M - Display Menu: Display the menu.

R - Reset ROI: If for any reason you need to redo the Region of Interests (ROI's), for example if you selected the wrong metric or if you are getting errors.

G - Reset GSPro Connection: This will close and re-open the socket connection with GSPro API Connect.

T - Test GSPro Connection: Will generate a test shot and send it to GSPro

U - Unpause Connector: The connector will pause if too many errors are generated, you can fix the error and unpause the connector.
```
CONNECTOR || Process shot_process: Error: Could not convert value 0 for 'Ball Speed' to float 0
CONNECTOR || Process shot_process: Error: Could not convert value 0 for 'Ball Speed' to float 0
CONNECTOR || Process shot_process: Error: Could not convert value 0 for 'Ball Speed' to float 0
CONNECTOR || Process shot_process: Error: Could not convert value 0 for 'Ball Speed' to float 0
CONNECTOR || Too many errors detected, stopping processing. Fix issues and then unpause the connector by pressing U
```
C - Change Connected Device: If for some reason you want to switch the device connected to the launch monitor you can switch to the device without closing the connector, also usefull if you selected the wrong device at startup.

V -- Display Connector Version: Will display the connector version and current device.

Q - Close the connector and exit.
