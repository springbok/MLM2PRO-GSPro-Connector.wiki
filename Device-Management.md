The application will create a set of default device config files when you run it for the first time. By default, the iPhone and iPad config files are created using the AirPlay application, and for Android the EasyCast application. If you are happy with the default settings you don't need to do anything further.
1. Run MLM2Pro-GSPro-Connector.exe which will create the default config files in the appdata directory:
```
appdata\
    device_iphone.json 
    device_ipad.json
    device_android.json
    device_.json.template
```
2. You will be presented with a menu of all your devices, initially only the default devices will be shown.
```
Select the device you want to connect:
1 -- iphone
2 -- ipad
3 -- android
R -- Reload Devices
Q -- Quit
```
3. If you want to use a different screen mirror app then edit the files you want to change and update the 'window_name' property to the window title of your screen mirror application, e.g.
```
"window_name": "AirPlay"
```    
4. If you wish to add additional devices simply copy the 'device_.json.template' file to a new file and rename it, e.g.
```
device_newdevice.json
```
5. Use the 'R -- Reload Devices' option to reload any changes or new devices.
```
Select the device you want to connect:
1 -- iphone
2 -- ipad
3 -- android
4 -- newdevice
R -- Reload Devices
Q -- Quit
```
