### _**Requires connector version 1.04.10 or later**_

This connector also supports the Uneekor software, using the OCR (screen capture) method.
There are two main options here, using the included View software that comes with your unit.
1. Within the View application, there's a Numbers tab which displays all the shot metrics
2. You can launch a Multi View window which will display the Numbers screen in its own window.  Choosing this option allows this connector to continue watching the shot metrics while you still have access to all other areas of the View application (such as club impact video and any swing cameras)

Start by launching the Uneekor Launcher, then launch the View application.  Select the user and session.  You can hit cancel on the Session screen if you don't need to create a new session.  Take your first shot, and confirm all the shot metrics appear on the Numbers page.

Under this connector's Gear icon (Settings), select Uneekor Eye Mini/Lite
![image](https://github.com/user-attachments/assets/b0a24248-115d-4599-b13d-3f8fce3794c7)
You will be asked to restart the connector.

## Option 1 ROIs setting (Numbers screen):
Click the Devices icon on the toolbar (phone icon), then click New to create a new device and in the Window Title box, enter View.
In the Name box, enter a name such as ViewFullScreen.  There can be no spaces or hyphens in this name.  Click save and close.

![image](https://github.com/user-attachments/assets/66b159df-9640-4214-962c-6913e0a8cb40)

You can leave the Mirror Application Path blank.  I find View takes too long to launch for this option to be useful

Click the Device button then select the new device name you just added.  Click the ROIs button to set all the boxes as shown

![uneekor numbers rois](https://github.com/user-attachments/assets/56f64832-104d-4a75-94ff-4637363b1e28)

Click Verify and confirm all the numbers were read correctly.  Click Save and close.  The click Select on the Device Name screen to use your newly created device ROI profile.

You can set the default OCR device on this connector's Settings page:
![image](https://github.com/user-attachments/assets/a142cf82-e38f-48f1-8e24-90647662271d)

## Option 2 ROIs setting (Multi View):
Under the Devices tab, click New to create a new device and in the Window Title box, enter Multi View.
In the Name box, enter a name such as MultiView.  There can be no spaces or hyphens in this name.  Click save and close.

![image](https://github.com/user-attachments/assets/cfc40773-045a-46f1-bfd0-e89779c9976d)

You can leave the Mirror Application Path blank.  I find View takes too long to launch for this option to be useful

In the View SW, click the multi view button (shown as dark gray here, with the arrow pointing up and to the right)

![image](https://github.com/user-attachments/assets/04de4f09-cefb-48d0-84d1-e8ed7233961e)

In the window that appears, select the 4th icon to see the shot metrics

![image](https://github.com/user-attachments/assets/173367c5-b4e7-458a-93d2-39c9d4c775b0)

Initially this screen may appear with all dashes instead of numbers.  Take another shot or select a shot from a previous session before setting ROI boxes.
In this connector, click the Device button then select the new device name you just added.  Click the ROIs button to set all the boxes as shown

![uneekor multiview numbers rois](https://github.com/user-attachments/assets/cc0e8d85-59db-48fc-81d1-c8499fffae47)

Click Verify and confirm all the numbers were read correctly.  Click Save and close.  The click Select on the Device Name screen to use your newly created device ROI profile.  You can now keep using the View application and this connector will stay connected to the Multi View window

You can set the default OCR device on this connector's Settings page:

![image](https://github.com/user-attachments/assets/7bef5266-34b3-414a-a35a-7ab9a22650d7)
