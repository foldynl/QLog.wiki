This chapter is dedicated to helping to get the Tips & Tricks related to QLog. The chapter is aimed not only at beginners.

# Table of Contents
* [Distance Unit](https://github.com/foldynl/QLog/wiki/Tips-%26-Tricks#distance-unit)
* [Device ID and Path for Rig/ Rotor Control](https://github.com/foldynl/QLog/wiki/Tips-%26-Tricks#device-id-and-path-for-rig-rotor-control)
* [CSN S.A.T. Support](https://github.com/foldynl/QLog/wiki/Tips-%26-Tricks#csn-sat-support)
* [HamAward / HamConnect Connection](https://github.com/foldynl/QLog/wiki/Tips-%26-Tricks#hamaward--hamconnect-connection)
* [Controlling Icom 7300 via Flrig](https://github.com/foldynl/QLog/wiki/Tips-%26-Tricks#controlling--icom--7300--via--flrig)

## Distance Unit

The distance unit used by QLog is determined automatically based on system's locale settings, specifically the `LC_MEASUREMENT` environment variable.

 If locale uses the metric system (e.g., most European countries), distances will be shown in **kilometers (km)**.otherwise in **miles**.

**How to check your current setting:**

Open a terminal and run:

`locale | grep LC_MEASUREMENT`

result:

`LC_MEASUREMENT="en_US.UTF-8"`

In this example, `en_US` indicates the United States, so distances will be shown in **miles**.

**How to override the setting (temporarily):**

 Start QLog with a different measurement locale like this:

`LC_MEASUREMENT=cs_CZ.UTF-8 ./qlog`

This will show distances in **kilometers**, regardless of your default system settings.

## Device ID and Path for Rig/ Rotor Control

Originally published via QLog's email list. Published with the permission of the **author: Adam VK4IM**.

If you are like me and have recently moved to Linux, or are transitioning  away from MS Windows, you would have noticed there are some differences  with regards to USB ports. You can no longer use “COM#” as an entry. It  won't work. 

You can use “ttyUSB#”, but as Ladislav mentioned in this post https://groups.io/g/qlog/message/428 “*It's not a very good practice to use ttyUSB# devices. These device files can change during disconnection or reboot."*

 I have found a couple of ways to determine the correct "Device ID" and  "Path" to use: The Terminal Shell method (Alias: console, or command  prompt) or the Graphical method.

**Note:** Both methods described below relate to Linux Mint 22 Cinnamon. It may,  or may not, be the same for your flavor of Linux, but should give you a  clue on where to look.

**Terminal Shell:**

For the purists and those wanting to learn a little about the Terminal Shell.

**Add Yourself To The "dialout" Group**

1. Open "Terminal" from the menu… right click the Linux logo in the bottom left corner and type "Terminal" in the search bar and click the "Terminal".

2. Type 

   ```groups <your username>```

3. The result is a list of all your groups

   ```<your username> : adm tty dialout cdrom sudo ...```

4. If you do not see "dialout" listed type the following:

   - ```sudo adduser <your username> dialout```
   - Enter your Administrator Password and hit enter.

5. Logout/Login or Reboot the computer to changes to take effect

**Find the Device ID**

1. Open a Terminal Shell 

2. Type

   ```ls /dev/serial/by-id```

3. The result is a list of all serial devices currently connected

   ```TODO```

4. In this example `usb-FTDI...` is my rotator controller and the `USB-Silicone_Labs...` is my Icom IC-7300.

5. In your terminal, select/ highlight the Device ID you want to use, right click and select copy

6. Append the Device ID to the file path: `/dev/serial/by-id/`.

   - Like: `/dev/serial/by-id/` **PLUS** `usb-Silicon_Labs_CP2102_USB_to_UART_Bridge_Controller_IC-7300_02027024-if00-port0`
   - **NOTE:** The Device ID “numbering” will be different for your situation. You  must use the exact same Device ID as listed in you terminal screen.

7. Paste the file name into the Port section under Rigs (or as appropriate) in your setup screen in QLOG.

   ![QLog Setting](https://foldynl.github.io/QLog/wikiscreens/ic7300settings.png)

8. Click “Modify” and “Save”
9. In the Menu bar click "Equipment" and then "Connect"
10. If all is correct your device should connect and keep the same path between reboots.

**Graphical Method:**

**Add Yourself To The "dialout" Group**

1. Open `Users and Groups` from the menu… right click the Linux logo in the bottom left corner and type `Users and Groups` in the search bar and click the `Users and Groups`.

2. Enter your Administrator Password and hit enter

3. Select the user to update

   ![QLog Setting](https://foldynl.github.io/QLog/wikiscreens/dialoutgroup.png)

4. If you do not see `dialout` listed under the `Groups` section, left click  on the red highlighted area to open the `Groups` section.
5. Put a tick in the box for "dialout" and click OK

![QLog Setting](https://foldynl.github.io/QLog/wikiscreens/dialoutgroup2.png)

6. Click 'X" to close and then reboot the computer for changes to take effect



**Find the Device ID**

 This method may be more intuitive than the Terminal Shell method mentioned  above if you are coming from MS Windows. I'd encourage you to try the  Terminal Shell method as it can be quicker and easier.

1. Open your favorite "Files Explorer" from the menu… right click the Linux logo in the bottom left corner and type "Files" in the search bar and click the "Files Explorer".
2. Make sure you are in the root directory. Type “/” in the search bar at the top

![QLog Setting](https://foldynl.github.io/QLog/wikiscreens/deviceidfile.png)

3. Right click on the device you need and select properties.
4. At the top under name hover over the “Name” of the file and right click to select all.

![QLog Setting](https://foldynl.github.io/QLog/wikiscreens/deviceidfile2.png)

5. Right click over the name again and select copy
6. From here, refer to point 5 in the "Terminal Shell Method" under "Find the Device ID" above

## CSN S.A.T. Support

Published with the permission of the **author: Michael AA5SH**.

QLog can receive QSOs from [CSN S.A.T.](http://www.csntechnologies.net/sat)

In the S.A.T. web interface open the Location settings panel. Choose  `MacLogger` from the QSO Log Type setting. In QSO LOG IP, enter the IP address of the computer that is running QLog. The default port  number is `2237` and should be entered for you automatically.

<img src="https://foldynl.github.io/QLog/screens/csn_sat_setting.png" width="60%" height="60%">

## HamAward / HamConnect Connection

HamConnect is a bridge which allows to transfer QSOs from QLog to [HamAward](https://hamaward.cloud). Below are the steps you need to take to connect.

1) Download and install HamConnect from HamAward.
2) Check if HamConnect is started.
3) Click on "Connect to HamConnect" on the HamAward site.
4) Added  IP address `127.0.0.1:12060` to `File` → `Settings` → `Network` → `QSO Changes` as below.

<img src="https://foldynl.github.io/QLog/screens/hamconnect_setting.png" width="60%" height="60%">

## Controlling Icom 7300 via Flrig

In addition to using Hamlib for rig control, it is also possible to control certain rigs via FLRig. This chapter explains how to connect an Icom IC-7300 using FLRig.

1) Open QLog's Menu `File` → `Settings` → `Equipment` → `Rigs`, and create a new rig entry.
   1) Select the `FLRig` interface.
   2) Set the `Host Name` (usually `localhost`) and the `Port` used by the FLRig XMLRPC server.
   3) The port number can be found in the FLRig application under `Config` → `Server`.
2) Assign a CW key to the rig if needed – the FLRig interface also supports all type of Keyers including `Morse Over CAT`
3) If you plan to use `Morse over CAT`, additional configuration is required in both FLRig and the rig itself:
   1) In the FLRig application, open the `Keyer` → `Config` menu.
   2) Enable the `Use CAT` option.
   3) Select the `Keyline` either `RTS` or `DTR`. ⚠️ The same option must also be selected on the Icom IC-7300 in  `Set` →`Connectors`→`USB SEND/Keying` → `USB Keying (CW)`
