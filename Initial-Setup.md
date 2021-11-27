<img src="https://foldynl.github.io/QLog/screens/setup.png" width="40%" height="40%">

If the program is started for the first time, the user is automatically redirected to the Settings dialog where at least one Station Location profile must be filled. This is done in the next steps:
* fill in the **Profile Name**
* fill in the **Callsign**
* fill in **Gridsquare**
* **Operator name** and **QTH** are not mandatory.
* Press the **Add** button to enter your first profile.

Defining the first station profile meets the prerequisites of the first setting, which can be saved with the Save dialog button. 

Other settings are not required to run the Qlog but it is recommended to go through the whole setting in the first step. The configuration include following Tabs and possible settings

## Station Tab
The Tab contains all things related to setting of own station. It is possible to define a list of transceivers and antennas. From these lists, it is possible to select the appropriate equipment that is used for particular QSO.

## Hamlib Tab
<img src="https://foldynl.github.io/QLog/screens/hamlib.png" width="40%" height="40%">

Rig and Rotator connection parameters can be defined in this Tab. 
The desired model can be selected using the Model selection box. It can be defined two types of devices

1) **Serial/USB attached device**.
2) **Network attached device**.

The both variants are supported by Qlog. 

**Serial/USB attached devices** are defined by:
* **Communication port** – Port definition depends on platform. For Windows, there is expected string in format COMx, where x is the number of the COM port (ex. COM1, COM2 etc.). For Linux, the full path to device must be defined (ex. /dev/ttyUSB0)
* **Baudrate** – supported values are 1200, 2400, 4800, 9600, 19200, 38400, 57600, 115200
* **Data Bits** – supported values are 5, 6, 7, 8
* **Stop Bits** – supported values are 1, 1.5, 2
* **Flow Control** – supported values are None, Hardware, Software
* **Parity** – supported values are No, Even, Odd, Space and Mark

**Network attached devices** are defined by:
* **Host name** – a host name of the devices.
* **Port** – number of port. Currently, Hamlib does not support to change a port number therefore it is not possible to change the default 4532.

Qlog automatically change the setting layout based on the device type which is defined inside the HamLib. 

## Callbook
<img src="https://foldynl.github.io/QLog/screens/callbook.png" width="40%" height="40%">

Qlog uses [HamQTH](https://www.hamqth.com/) server to obtain information about the Callsign like name, QTH, Locator, email, homepage URL, IOTA information etc. The information retried only in case when you have [HamQTH](https://www.hamqth.com/) account. Your account parameters can be defined via this Tab.

Password is stored in a secure store. The secure store depends on an operation system. No plain text password is stored in configuration file.

## Sync
<img src="https://foldynl.github.io/QLog/screens/sync.png" width="40%" height="40%">

Using this tab, it is possible to set services such as [LoTW](https://lotw.arrl.org/lotwuser/default), [ClubLog](https://clublog.org/loginform.php), [eQSL](https://www.eqsl.cc/QSLCard/Home4G.cfm).

Password is stored in a secure store. No plain text password is stored in configuration file:

## Bands
<img src="https://foldynl.github.io/QLog/screens/bands.png" width="40%" height="40%">

Tab shows all supported bands. The user can selectively enable or disable certain bands that will not be used. The band can be enabled/disabled by double clicking on the State value.

## Modes
<img src="https://foldynl.github.io/QLog/screens/modes.png" width="40%" height="40%">

Tab show all supported modes. The same way as in case of Band, the Modes can be enabled/disabled by double-clicking  of the State value.

## DXCC
<img src="https://foldynl.github.io/QLog/screens/dxcc.png" width="40%" height="40%">

Used in case of [LoTW](https://lotw.arrl.org/lotwuser/default). Starting date of your operator’s career. Unchecking the box means that there is not date limit.