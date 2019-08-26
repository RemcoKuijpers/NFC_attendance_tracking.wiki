# Gui
![Alt text](![Alt text](https://github.com/RemcoKuijpers/NFC_attendance_tracking/blob/master/Images/Gui_screenshot.png))

## Introduction
The Gui.py program is the main program of the project. The Gui.py program uses methods of the Reader, Logger and Database modules that were created before.

## Buttons
There are three buttons available in the gui. The button **'Nieuwe gebruiker aanmelden'** is to register new users. When the button is pushed a popup and a keyboard will be shown on the screen. In the popup you can fill in the name of the new user. When the new user's NFC card is on the NFC reader, you can press **'OK'** to register the new user. The new user is coupled to the NFC card that's on the NFC reader. The second button **'Afsluiten'** is used to close the application. When the gui is closed you'll end up at the desktop of Raspbian. A password is required to close the application. The last button **'Opslaan'** is used to save the excel log files to a USB stick. To save the excel files to a USB stick, you first have to insert a USB stick in the Raspberry Pi. Then you need to push the **'Opslaan'** button. At last you'll need to fill in the password. The excel files should automatically be stored on the USB stick. When there's no USB stick detected, it should appear in the info window of the gui. The excel sheets contain the working times of the employees.

## Present list
All the present employees are displayed at the **'Aanwezigen'** window. When a employee clocks in, the employee is atomically added to the present list. When a employee clocks out, the employee automatically gets deleted from the present list.