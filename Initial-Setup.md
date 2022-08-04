<img src="https://foldynl.github.io/QLog/screens/setup.png" width="40%" height="40%">

If the program is started for the first time, an user is automatically redirected to the `Settings` dialog where at least one Station profile must be filled. This is done in the next steps:
* fill in the **Profile Name**
* fill in the **Callsign**
* fill in **Gridsquare**
* the rest of fields are optional
* Press the **Add** button to enter your first profile.

Defining the first station profile meets the prerequisites of the first setting, which can be saved with the Save dialog button. 

Other settings are not required to run the QLog but it is recommended to go through the whole setting in the first step. The configuration include following Tabs and possible settings

## Station Tab
The Tab contains all things related to setting of own station.

## Equipment Tab
<img src="https://foldynl.github.io/QLog/screens/equipment.png" width="40%" height="40%">

Antennas Rigs and Rotators profiles can be defined the same way as the Station profile.

### Antennas

The Antennas Profile contains two basic parameters

1. **Profile Name**

2. **User's antenna description** - free text

### Rigs

The Rigs Profile contains many parameters depend on a rig type (Serial/USB attached or Network attached)

**Serial/USB attached devices** are defined by:

* **TX Range** – TX Range of the rig. This range is used in [[Rig]] widget.
* **RX Offset** – Manually entered RX offset for the rig or transverter.
* **TX Offset** – Manually entered TX offset for the rig or transverter.
* **Default PWR** – Manually entered a rig PWR value. Used in cased when a rig is disconnected or does not support "GET PWR" function
* **Port** – Port definition depends on platform. For Windows, there is expected string in format COMx, where x is the number of the COM port (ex. COM1, COM2 etc.). For Linux, the full path to device must be defined (ex. /dev/ttyUSB0)
* **Baudrate** – supported values are 1200, 2400, 4800, 9600, 19200, 38400, 57600, 115200
* **Data Bits** – supported values are 5, 6, 7, 8
* **Stop Bits** – supported values are 1, 1.5, 2
* **Flow Control** – supported values are None, Hardware, Software
* **Parity** – supported values are No, Even, Odd, Space and Mark
* **Poll Interval** – a poll interval used by QLog to query a hamlib back-end.
* Additional, it can be defined which information are retrieved from the rig or RX/TX offset for particular profile (used mainly for transverters)

**Network attached devices** are defined by:

* **Host name** – a host name of the devices.
* **Port** – number of port. Currently, Hamlib does not support to change a port number therefore it is not possible to change the default 4532.

The operator can defined which **Rig features** can be use by QLog if the rig is online. The currently support features are:

- **Mode** - QLog gets currently used mode
- **VFO** - QLog gets currently used VFO 
- **Freq** - QLog gets currently a tuned frequency
- **QSY Wiping** - Enable/Disable QSY Contact Wiping
- **Power** - QLog gets current a power
- **PTT State** - QLog gets current PTT State
- **XIT** - QLog gets TX Offset (XIT)
- **RIT** - QLog gets RX Offset (RIT)

QLog automatically change the setting layout based on the device type which is defined inside the HamLib. 

### Rotators

The Rotators Profile contains many parameters depend on a rotator type (Serial/USB attached or Network attached). The same way is in cases of Rig, the Rotator profile is defined.

## Callbook
<img src="https://foldynl.github.io/QLog/screens/callbook.png" width="40%" height="40%">

QLog can use [HamQTH](https://www.hamqth.com/) and [QRZ.com](https://www.qrz.com) servers to obtain information about the entered Callsign like Operator Name, QTH, Locator, email, homepage URL, IOTA information etc.

Both callbooks can be active at the same time. If both servers are active at the same time, then it is possible to define the query order. If QLog is unable to find callsign information on the primary server, then QLog sends a query to the secondary server. 

Passwords for particular callbook are stored in a secure store. The secure store depends on an operation system. No plain text password is stored in configuration file.

**Notes** - [QRZ.com](https://shop.qrz.com/) needs a paid subscriptions to send callbook queries. [HamQTH.com](https://www.hamqth.com/) needs just a registration.

## Sync
<img src="https://foldynl.github.io/QLog/screens/sync.png" width="40%" height="40%">

Using this tab, it is possible to set services such as [LoTW](https://lotw.arrl.org/lotwuser/default), [ClubLog](https://clublog.org/loginform.php), [eQSL](https://www.eqsl.cc/QSLCard/Home4G.cfm).

Passwords and QRZ.com LogBook API are stored in a secure store. No plain text password is stored in configuration file:

## Bands
<img src="https://foldynl.github.io/QLog/screens/bands.png" width="40%" height="40%">

Tab shows all supported bands. The user can selectively enable or disable certain bands that will not be used. The band can be enabled/disabled by double clicking on the State value.

## Modes
<img src="https://foldynl.github.io/QLog/screens/modes.png" width="40%" height="40%">

Tab show all supported modes. The same way as in case of Band, the Modes can be enabled/disabled by double-clicking  of the State value.

## DXCC
<img src="https://foldynl.github.io/QLog/screens/dxcc.png" width="40%" height="40%">

Used in case of [LoTW](https://lotw.arrl.org/lotwuser/default). Starting date of your operator’s career. Unchecked the box means that there is not date limit.

## Network

<img src="https://foldynl.github.io/QLog/screens/network.png" width="40%" height="40%">

Tab allows to defined a listen Port for WSJTX incoming messages or whether QLog should forward a raw UDP messages received from WSJTX to another IP.

An user can also define a list of IP addresses to which the QLog's Notification will be sent. More about the QLog's Notification in section [[Notifications]].