The main windows is divided into the following sections:
* **QSO Table**
* **QSO Filters**
* **New QSO**
* **Additional Windows**

![Screenshot](https://foldynl.github.io/QLog/screens/qlog_main.png)

## QSO Table
QSO table is a core component of the main windows where all user’s QSO are shown. The default setting of the table shows only selected QSO information such as Time, Call, RST, Frequency etc. 

The QSO information can be edited when user presses CTRL+E on the selected value. It is also possible to start Field Edit mode via window Context Menu (Right-click). It is also possible to double-click on the QSO record, that will launch the [[QSO-Detail]] dialog.

QSO Table implements full set of [ADIF](https://www.adif.org/312/ADIF_312.htm) fields and one additional field ``Additional Fields``. The ``Additional Field`` contains all non-ADIF field or [ADIF Application-Defined](https://www.adif.org/312/ADIF_312.htm#Application_defined_Fields) fields in [JSON](https://www.json.org/json-en.html) form. It is up to the user to decide what to store here, but the field is limited by the fact that it must be in [JSON](https://www.json.org/json-en.html) format and the fields have to have format described as [ADIF's Application-Defined](https://www.adif.org/312/ADIF_312.htm#Application_defined_Fields) Fields .

Example of the Additional Fields format
``
{
    "app_cqrlog_dxcc": "F",
    "app_cqrlog_profile": "2|JO70GD|Bohdanecska||"
}
``

The additional fields are exported to the files but they are not sent to the external services LoTW, eQSL etc.

The QSO summary information can be displayed as a tooltip of the Callsign column.

Each column can be moved by the operator to the order based on preferences. This column layout is saved for future use. Operator only needs to drag the column and move it to the desired position.

|   Context Menu Field | Description                                                  |
| -------------------: | ------------------------------------------------------------ |
|           Edit Value | Editing of the currently selected logbook field.<br>If more than one row is selected, these row are changed so that the value of the edited item is used for all selected records |
|      Export Selected | Export currently selected logbook record                     |
| Update from Callbook | For selected QSOs, add missing information from the callbook |
|      Filter Callsign | Use currently selected callsign as a callsign filter         |
|        Lookup on Web | Search callsign on web. The URL can be changed in `File`→`Setting` → `Callbook`→ `Web Lookup Button` |
|         Send DX Spot | Prepare DX Spot report in the [[DX Cluster]]                 |
|    Column Visibility | Logbook column visibility setting                            |
|        Mark QSL RCVD | Mark QSO as QSL received                                     |
|   Mark QSL Requested | Mark QSO as QSL Requested                                    |
|        Mark QSL Sent | Mark QSO as QSL sent                                         |
|               Delete | Delete currently selected logbook record                     |

### QSL Cards Management

The user can display received QSL cards from eQSL by double-clicking on column `eQSLr`. QSL Image is downloaded from eQSL service and shown in default image viewer. The image is locally store for future usage.

If user wants to import/show a paper QSL then it is possible via double-clicking on the column `QSLr`.

In both cases the field must have the value 'Y'

## QSO Filters
The QSO Table can be filtered via callsign, pre-defined or user-defined filters.

QLog has 3 pre-defined filters

* **Band Filter** – only enabled bands are shown
* **Mode Filter** – only enabled modes are shown
* **Country Filter** – only countries in the log
* **Club** - only members of the selected club in the log 
* **User-defined filter** can be defined via ``Logbook`` → ``QSO Filters`` setting. The parameters of a User-defined filter can then be quickly edited using the `...` button.

All filters, callsign match, pre-defined and user-defined filters can be used in the same table. The result is computed as logical statement

``callsign AND band AND mode AND Country AND user-defined``

## New QSO

An user can insert many QSO parameters (``Details`` Tab). Some of them are computed automatically (`Continent, ITU, CQZ etc`), some of them have an auto-completion feature (`IOTA, SOTA, WWFF`), some of them have a free text format.

QSO time can be manually started by pressing ![](https://foldynl.github.io/QLog/screens/play.svg) or stopped by pressing ![](https://foldynl.github.io/QLog/screens/stop.svg). Time is automatically started when `RSTs` is focused. The time can be restarted by pressing `F8` (or stopped by `F9`). Time-off is flashing green when QSO Time is running.

QLog allows seamless navigation between individual fields  within the main window by utilizing the tab bar. Additionally, a feature enhances the user experience: when the operator  presses a `Spacebar` in the Callsign field, the application automatically  shifts the focus to the first field following the RSTr field. If the QSO timer is active, you can save the QSO data by pressing either `Enter` or `CTRL + s`. However, it's not possible to use `Enter` for saving the QSO in the POTA, SOTA, and WWFT fields, as `Enter` serves a different purpose in these fields.

The Callsign's `Enter` has two modes. The first mode is activated when a Callbook search is active (`File`→`Setting` → `Callbook` and icon ![](https://foldynl.github.io/QLog/screens/search-globe_green.svg) is shown above the Callsign field). In this scenario, pressing `Enter` in the Callsign field signifies "start searching in the Callbook." The second mode is applicable when Callbook search is inactive (![](https://foldynl.github.io/QLog/screens/search-globe_red.svg)) or temporary paused by the icon (![](https://foldynl.github.io/QLog/screens/search-globe_orange.svg)). In this case, pressing `Enter` saves the QSO. The first mode is useful if you want to quickly search for a Callsign in the active Callbook. On the other hand, the second mode is beneficial in situations where the speed of saving the QSO (especially in a pileup) takes precedence over obtaining information about DX. 

### Frequency and Band Selection

The `Band/Freq` field can contain either an exact frequency or only a band. Use the arrow inside the field to select `MHz` for exact frequency entry or one of the enabled bands when the exact frequency is not known. In `MHz` mode, QLog derives the band from the entered frequency. A frequency outside a known band is shown in red. In band mode, the QSO is saved with the `BAND` ADIF field while `FREQ` remains empty. Only bands enabled in `File` → `Settings` → `Band` are offered.

Band selection is available when the rig is disconnected or Manual Entry mode is active. When a rig is connected, the selector is disabled and the frequency follows the rig. QLog remembers the selected input mode. Switching from a band back to `MHz` restores the last exact frequency if it belongs to that band; otherwise, it uses the band's starting frequency. The same behavior applies to the RX and TX fields when both are shown.

### Manually Entered and Automatically Filled Fields

QLog can fill callsign-related fields from previous QSOs, spots, callbooks, and POTA, SOTA, or WWFF directories. A value entered or changed manually by the operator takes precedence over these automatic sources. Typing, confirming, or correcting the Callsign therefore does not clear or replace manually edited `Name`, `Locator`, `QTH`, `DOK`, `IOTA`, `Email`, `County`, `Web`, `State`, or `QSL via` values. Other fields that were not edited manually continue to be cleared and filled for the current Callsign as usual.

Clearing a manually edited field allows an automatic source to fill it again during a subsequent lookup or update. Clearing the entire Callsign or resetting, cancelling, or saving the QSO clears this manual-field protection for the next QSO.

If `POTA`, `SOTA`, or `WWFF` is entered and `Enter` is pressed, QLog fills `QTH` and `Locator` from the corresponding directory unless those fields were edited manually. To replace a manually edited `QTH` or `Locator` with xOTA data, clear the field first and press `Enter` in the corresponding xOTA field. If more than one xOTA reference is present, pressing `Enter` in a particular field selects the data from that directory. For `SOTA`, QLog also shows and stores the altitude when it is available.

Let's summarise the navigation and saving procedure

* Press `CTRL + s` always saves the QSO
* if Callsign field is focused
  * Press `Spacebar`  to focus the first field following the RSTr field.
  * If Callbook search is active ![](https://foldynl.github.io/QLog/screens/search-globe_green.svg) then press `Enter` to "start searching in the Callbook".
  * If Callbook is inactive ![](https://foldynl.github.io/QLog/screens/search-globe_red.svg) or temporary paused ![](https://foldynl.github.io/QLog/screens/search-globe_orange.svg)then press `Enter` to save the QSO.
* If `POTA`, `SOTA` or `WWFF` field is focused, press `Enter` to fill information from POTA, SOTA or WWFF directories.
* If focus is on other fields, press `Enter` save the QSO.

``DXCC`` Tab shows DXCC information related to the current callsign.

``My Station`` Tab contains information related to an own station. The important parameter is Station Profile. The station profile defined own callsign, own gridsquare, own QTH and operator name. Beside mentioned the station profile, the Tab contains Antenna, Rig profiles.

``My Notes`` Tab is used to store your own general notes about the QSO – free text. 

If the current Rig Profile contains a RX/TX frequency offsets the QLog shows recalculated RX/TX frequencies.

If a new QSO is saved then additional information are stored or computed:
* Distance (when Locator is present)
* value of SFI, k-index, a-index
* etc.

QLog can present Callsign information through a web browser (by clicking the `Web` button). The URL used for the lookup can be configured using  the `File`→`Setting` → `Callbook`→ `Web Lookup Button` option. 

### New QSO Area Layout - Activity

It is not possible to optimise the QSO input dialog for every situation in radio amateur life. Therefore, it is possible to partially adjust the presence and order of the quick input fields in the New QSO Area. This can be done using Activity Menu in the bottom corner of the Main Window (option ``Edit``)  where it is possible to define different layouts, profiles for Rig, Rotator and Antenna.

![Screenshot](https://foldynl.github.io/QLog/screens/activity.png)

Currently, it is possible to adapt rows A and B as shown on the picture below

![Screenshot](https://foldynl.github.io/QLog/screens/newcontactlayout.png)

as well as Columns A, B and C of the QSO Detail Tab (Column C always contains three upper lines - `QSL Send Status`, `QSL Send Via` and `QSL via`)

![Screenshot](https://foldynl.github.io/QLog/screens/newdetaillayout.png)

If the field is hidden and gets a value from an external callbook, this field value will be saved in the log even though this field is not displayed.

It is also possible to save current Main Window state, geometry and dark mode setting to the profile (`Save Arrangement`). To clear saved arrangement, edit the profile via ``Edit`` Menu.

The layout named `Classic`' is designated as the default layout, and it  cannot be edited. Saving the arrangement for the `Classic` layout is not possible. If you wish to save your window arrangement, you must create a  new profile. If the profile does not have an arrangement saved, the last window arrangement will be used upon the next startup.

In addition to defining the layout, it is also possible to define Rig, Rotator, and Antenna profiles that will be used for the given Activity. For Rig and Rotator profiles, it is also possible to specify whether the device should automatically connect. Finally, it is possible to define the values of fields that should be pre-filled when activating the given Activity. The fields are added dynamically according to which are supported and according to which operator added in the Layout tab. This means that, for example, the Contest ID value can only be defined if the Contest ID field is selected in the Layout tab. In case of SAT mode, Sat Name and Mode are only displayed if you have selected Propagation mode on SAT.

### Callsign Colors

  QLog uses different colors to indicate DXCC status depending on what is already in the log.

  | State Name                       | Description |
  | -------------------------------- | ----------- |
  | $$\color{red}{New Entity}$$      | This DXCC entity has not been worked before. |
  | $$\color{green}{New Band/Mode}$$ | This DXCC entity has been worked before, but neither this band nor this mode group has been worked for it. |
  | $$\color{blue}{New Slot}$$       | This DXCC entity has already been worked on this band and in this mode group, but not in this exact band + mode combination. |
  | $$\color{orange}{Worked}$$       | This DXCC entity, band, mode group, and band/mode slot have already been worked, but not confirmed. |
  | $$\color{lightgray}{Worked}$$    | Contest dupe. The QSO is considered a duplicate according to the active contest dupe rules. |
  | $${Confirmed}$$                  | This DXCC entity, band, mode group, and band/mode slot have already been confirmed by one of the enabled DXCC confirmation sources. |

  One important detail: Confirmed depends on the enabled confirmation sources in settings. According to the function, it may use paper QSL, LoTW, and/or eQSL depending on
  configuration.


### Club Member Status Color

QLog uses different colors to indicate status depending on the state of Club Member status.

| State Name                       | Description                                         |
| -------------------------------- | --------------------------------------------------- |
| $$\color{red}{New Club}$$        | New Club                                            |
| $$\color{green}{New Band/Mode}$$ | New Band Mode for the club                          |
| $$\color{blue}{New Slot}$$       | Club has already been worked on this band and in this mode group, but not in this exact band + mode combination. |
| $$\color{orange}{Worked}$$       | Already Worked                                      |
| $${Confirmed}$$                  | Confirmed by paper QSL or LoTW                      |

### QSY Wiping

QSO fields are automatically cleared when the frequency changes. This QSY-Wiping can be enabled or disabled via`Setting`→ `Equipment`→`Rig`  Rig Feature: `QSY Wiping`. QSO fields are delete when all conditions below are met:

1) `QSY Wiping` setting is enabled
2) Rig is online (connected)
3) At least one QSO field has been filled/modified
4) QSO has not been started (QSO Time is not running)
5) The difference between the QSO Frequency and the current frequency is greater than the Rig filter bandwidth for the given mode (CW, SSB etc). If it is possible, the Rig filter bandwidth is taken from the rig. If it is not possible, QLog contain pre-defined bandwidths. 

This feature is not available for rigs that do not provide an information about the current frequency - Rig Feature `Freq` is not active or it is disabled by user.

### Callsign Whisperer

Callsign Whisperer is a little thing that can make the operator's work more pleasant.

If the operator tunes and his/her rig is tuned to the frequency where a station is being announced (via DX Cluster), then the Callsign of spotted station is shown next to the Callsign label. If the operator wants to begin QSO with the spotted station, he/she does not need  to write anything in the Callsign field, just needs to move the focus to the RSTs field. Callsign will be filled automatically . The callsign will be filled without starting QSO - by pressing `ALT + Return` (the main `Enter` button - no numlock's `Enter` button)

<img src="https://raw.githubusercontent.com/foldynl/foldynl.github.io/b765187dd9f6c0af1ab925c4b6c27ad4c2c6c904/QLog/screens/whisperer.gif" width="40%" height="40%">

### Manual Entry Mode

The New Contact Entry dialog can be switched to the Manual Entry mode (`Logbook`→ `Manual Entry`). The new contact can be added as usually however time, frequecy, profiles value are not taken from their common sources. An operator can freely enter these fields without affecting the rest of QLog, and on the other hand QLog does not affect these fields. 

The entered QSO is isolated from fields sources. This mod is useful, for example, in the case when an operator wants to insert QSOs from the past, written down on paper.

All fields whose normal functionality is affected by this mode are highlighted in orange.

### Propagation Data

Current propagation data are shown at the bottom of the main window. Data are updated every 15 minutes. A detailed view of the source data can be obtained as a text tooltip (simply placing  mouse cursor over the text).

<img src="https://raw.githubusercontent.com/foldynl/foldynl.github.io/587449b6118b736f1bfa9fbb83240288d4fc1d7e/QLog/screens/propdetail.gif" width="50%" height="50%">

## QT Style and Dark Mode

QLog supports changing the QT style via the `-style` input parameter. However, there are some limitations. 

1) If the input parameter is not specified, the default style is `Fusion` style;
2) `Dark mode` is only supported for `Fusion` style. If another style is selected, the `Dark Mode` is disabled;
3) The QLog layout is optimized and tuned for the default style (`Fusion`).

## Additional Windows

QLog contains additional Windows
* [[Alerts]]
* [[Band Map]]
* [[Clock]]
* [[Chat]]
* [[CW Console]]
* [[DX Cluster]]
* [[Online/Offline Maps]]
* [[Profile Image]]
* [[Rig]]
* [[Rotator]]
* [[WSJTX]]

All Windows can be docked inside the Main Application Window or floated as a top-level window on the desktop. The windows layout is saved automatically.

<img src="https://raw.githubusercontent.com/foldynl/foldynl.github.io/67ff45df05322a93b86b034428ad7578c40117d0/QLog/screens/dock.gif" width="60%" height="60%">
