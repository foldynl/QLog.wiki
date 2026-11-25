<img src="https://foldynl.github.io/QLog/screens/setup.png" width="40%" height="40%">

If the program is started for the first time, the user is automatically redirected to the `Settings` dialog where at least one Station profile must be filled. This is done in the next steps:
* fill in the **Profile Name**
* fill in the **Callsign**
* fill in **ITU**, **CQZ** and **Gridsquare**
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

The Antennas Profile contains parameters below:

- **Profile Name**

- **User's antenna description** - free text

- **Azimuth Beamwidth** - angular span of the main lobe of the antenna radiation pattern. QLog uses this parameter when plotting the antenna path on the online map. Valid range is 0° (unspecified) - 100°

- **Azimuth Offset** - antennas can be configured with an Azimuth Offset, and QLog adjusts the  actual azimuth value based on the input from the rotator and azimuth offset (`real azimuth = rotator azimuth + offset`). Valid value range is -180° to 180°.

- **Assigned Rotator** - The rotator that is automatically selected and connected when this antenna is in use.

- **Auto-Select on Bands** - The antenna is automatically selected when the band changes to one of the selected bands.

### CW Keyers

The CW Keyers Profile contains parameters to define a connected Keyer and its type

* **Model**
  1) Dummy - only for testing - CW text is sent to console
  2) Morse over CAT - Hamlib & FLRig Interfaces supports to send CW text over CAT. Only selected rig supports this feature. CW parameters are defined via your RIG. Please, refer your rig how the rig has to be set to accept the morse over CAT (example: IC7300 has to be switched to CW mode).
  3) WinKey v1 & v2 - all keyers that support WinKey1&2 protocol (Original Winkey, K3NG emulator, etc.)
  4) [CWDaemon](https://cwdaemon.sourceforge.net/) - Qlog can send text of CWDaemon and increasing/decreasing the Keys Speed, echo text is not supported.
  5) [FLDigi](http://www.w1hkj.com/) - QLog can send text over FLDigi, increasing/decreasing the Keys Speed is not support. Be careful not to confuse FLDigi and FLRig. FLRig is a Rig Interface and can send `Morse over CAT`. FLDigi is a different application use as Keyer Interface.


* **Keyer Mode** - currently supported key modes are: Single Paddle, Iambic A/B, Ultimate. The Key Mode is reflected only in case of Winkey model. Not all keyers support the Key Mode change
* **Default Speed** - the speed that is set when keyer is connected. If the keyer provides a speed pot for speed selection, the available speeds will be the default ± 15wpm. Not all keyers support the Key Speed change.
* **Port** - Port definition depends on platform. For Windows, there is expected string in format COMx, where x is the number of the COM port (ex. COM1, COM2 etc.). For Linux, the full path to device must be defined (ex. /dev/ttyUSB0)
* **Baudrate** – supported values are 1200, 2400, 4800, 9600, 19200, 38400, 57600, 115200. Winkey default baudrate is set to 1200 but it can be redefined.
* **Host Name** – IP Address or hostname where network keyer is running. Currently only CWDaemon and FLDigi are network-attachable keyers.
* **Host Port** – Port number for network-attachable keyers.
* **Swap Paddles** – Swaps the dit and dah paddle inputs. Available for WinKey v1 & v2 keyers only.
* **Paddle Only Sidetone** – When enabled, sidetone is muted for CW sent from the host (QLog CW Console, macros); paddle entry still produces sidetone. Available for WinKey v2 only.
* **Sidetone Freq** – Sets the sidetone frequency. Available for WinKey v2 and CWDaemon. Supported values: 400, 444, 500, 571, 666, 800, 1000, 1333, 2000, 4000 Hz.

### CW Shortcut Profiles

It can be defined profiles that define CW macros for function keys F1 - F7.

It can be defined:

* **Keyer Short Description**
* **Keyer Macro**

Keyer Macro can contain a plain text that is send when function key is pressed but it can also contain build-in tags that represent current QSO data.

#### Macros

These macros work in CW messages and DX Cluster spot comment templates. CW uses the current QSO. DX Cluster uses the current QSO, or the last saved QSO if no callsign is entered in `New QSO`.

For the current QSO, your station details come from the selected profile. For a saved QSO, macros use the values stored with that QSO, including your station details and transmit power.

| Tag           | Description                                                  |
| ------------- | ------------------------------------------------------------ |
| `<DXCALL>`    | DX Callsign                               |
| `<NAME>`      | DX Operator Name                          |
| `<RST>`       | Report (RSTs)                             |
| `<RSTN>`      | Report (RSTs), 9 is mapped to N (ex. 5NN) |
| `<GREETING>`  | Greeting based on DX local hour (`GM`/`GA`/`GE`); current QSO only |
| `<QTH>` | DX QTH |
| `<COMMENT>` | Text from the QSO Comment field |
| `<MYNOTES>` | Text from My Notes |
| `<MYCALL>`    | My callsign                 |
| `<MYNAME>`     | My name                     |
| `<MYQTH>`     | My QTH                      |
| `<MYLOCATOR>` | My Locator                  |
| `<MYGRID>` | Same as `<MYLOCATOR>` |
| `<MYSIG>`     | My SIG                      |
| `<MYSIGINFO>` | My SIG Info                 |
| `<MYIOTA>`    | My IOTA                     |
| `<MYSOTA>`    | My SOTA                     |
| `<MYWWFT>`    | My WWFT                     |
| `<MYVUCC>`   | My VUCC                     |
| `<MYPWR>`     | My transmit power in watts               |
| `<EXCHSTR>` | Contest Exchange Message                                     |
| `<EXCHNR>`    | Contest Exchange Serial Number                               |
| `<EXCHNRN>`   | Contest Exchange Serial Number (9→N, 0→T)                    |
| `<DXLOCATOR>` | DX Gridsquare |
| `<DXGRID>` | Same as `<DXLOCATOR>` |
| `<MODE>` | QSO Mode |
| `<PROPMODE>` | Propagation Mode, such as ES |
| `<PROP>` | Propagation Mode with angle brackets, such as `<ES>` |
| `<+>` | Speed +5 WPM (`<++>` = +10 WPM, etc.) |
| `<->` | Speed -5 WPM (`<-->` = -10 WPM, etc.) |

`<COMMENT>` and `<MYNOTES>` replace line breaks with spaces for both CW and DX Cluster. The original QSO fields stay unchanged. The speed controls `<+>` and `<->` are for CW only.

Key macro example:

`CQ CQ CQ DE <MYCALL> <MYCALL> <MYCALL> K`

**Notes**: Prosigns are not supported now.

**Important:** In the case of Rigs connected via Hamlib, it may happen that messages will be truncated due to internal Hamlib limitation. Unfortunately, each rig defined in Hamlib has a different maximum message length, which cannot be informed in advance. QLog has no way to inform about this length.

For some selected keyers (e.g., WinkeyV2), the hardware buttons are mapped to the classic `F1`–`Fx` keys, depending on the number of hardware buttons and the support provided by the keyer’s firmware.

### Rigs

The Rigs Profile contains many parameters depend on a rig type (Serial/USB attached, Network attached or Special Attached).

it is possible to choose the type of interface from these options.

* **[Hamlib](https://github.com/Hamlib/Hamlib/releases)** - Windows: distributed with QLog package, Linux: must be installed from an external source or package
* **[Omnirig v1](https://www.dxatlas.com/omnirig/)** - only Windows; must be installed from an external source.
* **[Omnirig v2](https://www.hb9ryz.ch/omnirig/)** - only Windows; must be installed from an external source.
* **[TCI](https://eesdr.com/en/)** - network interface
* [**FLRig**](https://www.w1hkj.org/) - network interface

**Serial/USB attached devices** are defined by:

* **TX Range** – TX Range of the rig. This range is used in [[Rig]] widget.
* **RX Offset** – Manually entered RX offset for the rig or transverter.
* **TX Offset** – Manually entered TX offset for the rig or transverter.
* **Default PWR** – Manually entered a rig PWR value. Used in cases when a rig is disconnected or does not support "GET PWR" function. For TCI interface, this value represents the maximum transmitter power output (100%). The actual transmitted power is then calculated as a percentage of this value.
* **Assigned CW Key** - the key profile that will be automatically connected when the rig will be connected. Keep in mind that there will be present only CW Key profiles that can be handled by selected rig model. Example: in case when rig does not support Morse over CAT then the profiles with such key model will be omitted. 
* **Output Setup** - Opens the CW output and PTT timing settings for this Rig Profile. Select an **Assigned CW Key** first. Each rig can have its own settings, even when several rigs share the same keyer.
  * **Output** - Select **A** or **B**, or leave **Unchanged** to keep the keyer's current output. If rigs share a WinKeyer, select the correct output in each Rig Profile. Output selection requires WinKeyer 2 firmware version 21 or later.
  * **Set PTT timing for this rig** - Enable this to apply the rig's lead-in and tail values. When disabled, QLog leaves the keyer's current timing unchanged; values set by another rig or application may remain active.
  * **PTT lead-in** - Delay between activating PTT and starting CW, for example to allow an external amplifier to switch to transmit. WinKey supports 0–2500 ms in steps of 10 ms. CWDaemon supports 0–50 ms; zero disables its automatic PTT.
  * **PTT tail** - Delay before releasing PTT after CW. Available for WinKey, with values of 0–2500 ms in steps of 10 ms. WinKey adds three dot lengths at the current speed; paddle hang time is configured separately.

  For FLDigi and Morse over CAT, configure timing in FLDigi or the transceiver. If a value does not match the selected keyer's limits, the dialog explains what to enter.
* **Port Type** - some Rigs support a dual connection type (Serial/Network attached). QLog gives you the option to choose between these two connection types.
* **Port** – Port definition depends on platform. For Windows, there is expected string in format COMx, where x is the number of the COM port (ex. COM1, COM2 etc.). For Linux, the full path to device must be defined (ex. /dev/ttyUSB0)
* **Baudrate** – supported values are 1200, 2400, 4800, 9600, 19200, 38400, 57600, 115200
* **CIV Addr** - defines CIV Address. Available only for Icom and Ten-Tec
* **Data Bits** – supported values are 5, 6, 7, 8
* **Stop Bits** – supported values are 1, 1.5, 2
* **Flow Control** – supported values are None, Hardware, Software
* **Parity** – supported values are No, Even, Odd, Space and Mark
* **Poll Interval** – a poll interval used by QLog to query a hamlib back-end. The minimum poll interval is limited by the minimum poll interval of hamlib. It also depends on the type of rig model.
* **PTT Type** - supported values are None (no PTT), CAT, RTS, DTR
* **DTS/RTS** - force line control; supported values are None, High and Low. If you don't know what it's about, leave it empty.
* Additional, it can be defined which information are retrieved from the rig or RX/TX offset for particular profile (used mainly for transverters)

**Network attached devices** are defined by:

* **Host name** – a host name of the devices.
* **Port** – number of port. Default 4532.

The operator can defined which **Rig features** can be use by QLog if the rig is online. The currently support features are:

- **Mode** - QLog gets currently used mode
- **VFO** - QLog gets currently used VFO 
- **Freq** - QLog gets currently a tuned frequency
- **QSY Wiping** - Enable/Disable QSY Contact Wiping
- **Power** - QLog gets current a power
- **PTT State** - QLog gets current PTT State
- **TX Offset (XIT)** - QLog gets TX Offset (XIT)
- **RX Offset (RIT)** - QLog gets RX Offset (RIT)
- **Split** - QLog gets Split state;
- **CW Key Speed** - QLog gets an Internal Rig CW Key speed from the rig - it is used when Morse Over CAT is used as a keyer.
- **CW Speed Sync** - QLog syncs CW Speed with Rig. This synchronisation can be used if, for example, Winkey2 is connected to a Rig and the Rig (eg K3X) has a build-in key. Then operators can begin QSO via Winkey2 or QLog CW Console and finish it via  build-in key in the same CW Key speed. This option is not available, when CW Key is Morse over CAT or Rig does not support "Set CW Speed" function.
- **DX Spots to Rig** - Available only for TCI Rig. Filtered DX Spots are sent to Rig

QLog automatically change the setting capabilities based on the device type which is defined inside the HamLib.

### Rig Sharing

Rig Sharing allows QLog to start a `rigctld` daemon process that exposes the connected rig to other applications on the same machine (e.g. WSJT-X, fldigi). This eliminates the need to configure a separate rigctld instance manually.

**Note:** Rig Sharing is only available for **Hamlib** driver with a **Serial/USB** connected rig. It is not available for network-attached rigs or other driver types (Omnirig, TCI, FLRig).

The following settings are available:

* **Share Rig via port** – Enable the checkbox to activate rig sharing. Enter the TCP port number on which `rigctld` will listen. The default port is `4532`.
* **Advanced** – Opens the advanced settings dialog with the following options:
  * **Rigctld Path** – Path to the `rigctld` executable. Leave empty for automatic detection. Use **Auto-Detect** to locate the executable automatically or **Browse** to select it manually. The detected version is shown for reference.
  * **Additional Arguments** – Optional extra arguments passed to `rigctld` on startup (e.g. `-v` for verbose logging).

When rig sharing is enabled and the rig is connected in QLog, `rigctld` is started automatically in the background. Other applications can then connect to `localhost:<port>` using the **Hamlib NET rigctl** (model 2) interface.

### Rotators

The Rotators Profile contains many parameters depend on a rotator type (Serial/USB attached or Network attached). The same way is in cases of Rig, the Rotator profile is defined.

It is possible to choose the type of interface from these options.

* **[Hamlib](https://github.com/Hamlib/Hamlib/releases)** - Windows: distributed with QLog package, Linux: must be installed from an external source or package
* **[PTSRotator](https://pstrotator.com/)** - Network UDP connection is supported.

The operator can define user-defined button to pre-defined directions.

## Callbook
<img src="https://foldynl.github.io/QLog/screens/callbook.png" width="40%" height="40%">

QLog can use [HamQTH](https://www.hamqth.com/) and [QRZ.com](https://www.qrz.com) servers to obtain information about the entered Callsign like Operator Name, QTH, Locator, email, homepage URL, IOTA information etc.

Both callbooks can be active at the same time. If both servers are active at the same time, then it is possible to define the query order. If QLog is unable to find callsign information on the primary server, then QLog sends a query to the secondary server. 

Passwords for particular callbook are stored in a secure store. The secure store depends on an operation system. No plain text password is stored in configuration file.

**Notes** - [QRZ.com](https://shop.qrz.com/) needs a paid subscriptions to send callbook queries. [HamQTH.com](https://www.hamqth.com/) needs just a registration. These requirements come from the respective callbook.

QLog can also query the QSL Manager service provided by [QSLInfo.de](https://www.qslinfo.de/) to supplement callbook data. Its primary purpose is to identify the QSL manager for a given callsign.

If the callbook lookup has not already populated `QSL_VIA`, QLog stores the value returned by the QSL Manager service in this field.

QLog queries the QSL Manager service only after the callbook lookup. An existing `QSL_VIA` value supplied by the callbook is therefore not overwritten.

QLog can present Callsign information through a web browser (by clicking the `Web` button on the main screen). The URL used for the lookup can be configured using  the the `Web Lookup Button` option.  It is  possible to use the `<DXCALL>` macro here, which expands to a specific Callsign to URL.

## Clubs

<img src="https://foldynl.github.io/QLog/screens/clubs.png" width="40%" height="40%">

QLog can lookup a club membership. The operator can activate/deactivate clubs based on his/her interest. Enabled Club lists are regularly updated once a week if a new version of list is available. The list of available clubs is also updated on a weekly basis from [Github repository](https://github.com/foldynl/hamradio-membeship-lists). Contributions to this repository are welcome and appreciated! However, we only accept pull requests from the original sources of the membership lists. If you have membership lists that you would like to share with the ham radio community, please contact the repository maintainers to discuss your contribution.

## Sync
<img src="https://foldynl.github.io/QLog/screens/sync.png" width="40%" height="40%">

Using this tab, it is possible to set services such as [LoTW](https://lotw.arrl.org/lotwuser/default), [ClubLog](https://clublog.org/loginform.php), [eQSL](https://www.eqsl.cc/QSLCard/Home4G.cfm), [QRZ.com](https://www.qrz.com/), [HRDLog](https://www.hrdlog.net/),  [Cloudlog](https://www.magicbug.co.uk/cloudlog/) / [Wavelog](https://www.wavelog.org/)

All passwords and QRZ.com LogBook API are stored in a secure store. No plain text password is stored in configuration file.

It is possible to enable the On-AIR function for HRDLog. QLog sends the On-Air message to HRDLog every 1 minute if this feature is enabled and the Rig is connected.

Last but not least, in the Other tab, it is possible to specify which QSL type (Paper, LoTW, eQSL) is considered by the operator as a Confirmed QSO.

The **Startup ADI** tab can be used to load QSOs appended to selected ADI/ADIF files when QLog starts. This is useful for programs that write QSOs to a file while QLog is not running.

Configured files are checked only at startup. A newly added file starts at its current end, so only later appended QSOs are loaded. This is not a live file watcher. If many new QSOs are found, loading stops and the standard Import should be used.

Each Startup ADI file has:

- **Enabled** - enables or disables this file.
- **Path** - ADI/ADIF file path.
- **Station Profile** - station profile used for imported QSOs.
- **Missing QSL Sent** - default QSL sent status used when the file does not contain a value.
- **Last Recovery** - last saved recovery position.

If **Missing QSL Sent** is set to **Custom**, the **Custom QSL Sent Defaults** section defines defaults for Paper QSL, LoTW, eQSL, and DCL. Explicit ADIF values are kept.

## Chat

<img src="https://foldynl.github.io/QLog/screens/chat_setting.png" width="40%" height="40%">

QLog provides support for connecting to the Hamradio Chat server ON4KST. Within QLog, you can utilize a dedicated tab for configuring your username and password for this service (your account has to be created before configuration).

**Security Notice:** QLog follows stringent security practices and securely stores all passwords, including those used for the ON4KST chat server. However, it's important to note that the ON4KST chat server employs a communication protocol that transmits passwords in plain text over an unencrypted channel. Therefore, it is strongly advised that you select a unique password for this service and refrain from using it for any other purpose.

## Bands

<img src="https://foldynl.github.io/QLog/screens/bands.png" width="40%" height="40%">

Tab shows all supported bands. The user can selectively enable or disable certain bands that will not be used. The band can be enabled/disabled by double clicking on the State value.

The tab also contains the **Bandmap Guide** setting. The guide shows colored frequency hints in the Bandmap. It can be turned off or set to one of the available guide profiles. The default profile is `IARU Region 1`.

Use **Manage** to edit guide profiles. A guide profile contains frequency ranges with a color and optional label. The guide is only a visual help and does not change mode identification.

## Modes
<img src="https://foldynl.github.io/QLog/screens/modes.png" width="40%" height="40%">

Tab show all supported modes. The same way as in case of Band, the Modes can be enabled/disabled by double-clicking  of the State value.

The default `Report` can be edited according to each operator’s preference. It can be left empty or set to a predefined value. Operator can also define which position the cursor will automatically jump to when the `Report` field is focused in the Main Window. This is done using the `>` symbol. For example, `5>99` means the default RPT is `599`, and the cursor will jump to the second position when the field is focused. If the symbol is missing the cursor will jump to the first position.

## Network

<img src="https://foldynl.github.io/QLog/screens/network.png" width="40%" height="40%">

Tab allows to defined a listen Port for WSJTX incoming messages or whether QLog should forward a **raw UDP messages** received from WSJTX to another IP.

It is also possible to enable/disable Multicast type connection. In case of enabled **Multicast**, it is needed to specify a valid [Mutlicast address](https://en.wikipedia.org/wiki/Multicast_address) and Time-to-Live ([TTL](https://en.wikipedia.org/wiki/Time_to_live)) value. Multicast is sent/received via all available network multicast-capable interfaces. Keep in mind that on some Linux systems it may be necessary to enable multicast on the loop-back network interface.

**Color CQ spots** option controls whether QLog sends callsign color highlighting back to WSJTX. When enabled, QLog sends color-coded status indicators back to WSJT-X for each callsign calling CQ, providing visual feedback about each station's status (e.g., new DXCC, needed band, worked before). 

To receive **ADIF QSOs over UDP** from fldigi, configure the port on which QLog listens for incoming records.

An user can also define a list of IP addresses to which the QLog's **Network Notification** will be sent. More about the QLog's Notification in section [[Notifications]].

## GUI

A user can modify GUI settings - date and time format, distance unit (metric/imperial), QSO DXCC Status Colors and keyboard shortcuts.

The **QSO DXCC Status Colors** table defines user colors used for DX spots, Bandmap, WSJT-X and QSO status hints. Click a color cell to choose a color or set **No Color**.

The following statuses can be configured:

- **Duplicate** - already worked QSO (Contest Only.
- **New Entity** - DXCC entity not worked yet.
- **New Band / Mode** - new band, mode, or band and mode.
- **New Slot** - new band and mode combination.
- **Worked** - worked but not confirmed.
- **Confirmed** - confirmed QSO. It has no highlight by default.

QLog has two groups of keyboard shortcuts:

1. **Fixed Keyboard Shortcuts**: These keyboard shortcuts are statically assigned and cannot be changed (list of the fixed [[Shortcuts]]).
2. **Changeable Keyboard Shortcuts**: These keyboard shortcuts can be modified in the Settings menu.

<img src="https://foldynl.github.io/QLog/screens/guisettings.png" width="40%" height="40%">

The recording of the shortcut is initiated when the Shortcut column receives focus and ends one second after the user releases the last key. QLog checks if the new shortcut is not in conflict with an already used shortcut or fixed shortcuts. If a conflict is detected, the new shortcut is not applied.

The `DXCC Entity Flags` option can be disabled in countries where displaying certain flags may be considered controversial.

## Backup

QLog automatically backs up QSOs in ADX format at startup when seven days have passed since the last backup, and before a database upgrade. ADX preserves accented characters. These backups contain QSOs, not all QLog settings.

- **Keep an additional copy in another folder** - enables extra copies while keeping the internal backups. Changes take effect at the next startup.
- **Folder** - selects where the extra copies are saved. Use **Browse** to choose a folder.
- **Copies to keep** - sets how many extra backups are kept (default: 10). Older copies are removed after a successful copy.

The tab shows the date of the last successful internal backup and any backup error. A warning also appears in the main window if a backup fails.

## Danger Zone

This tab is intended for non-standard operations that must be performed with caution, as they cannot be undone and will result in data loss. In other words, use these functions only if you truly know what you are doing.

<img src="https://foldynl.github.io/QLog/screens/dangerzone.png" width="40%" height="40%">

These two options are available:

1. **Delete All QSOs** – this option can be used when the operator needs to delete all QSOs from the log.
2. **Delete Passwords from the Secure Store** – this option can be used if you want to permanently remove and subsequently uninstall QLog, including all stored passwords in the operating system’s secure store.
