The main windows is divided into the following sections:
* **QSO Table**
* **QSO Filters**
* **New QSO**
* **Additional Windows**

![Screenshot](https://foldynl.github.io/QLog/screens/qlog_main.png)

## QSO Table
QSO table is a core component of the main windows where all user’s QSO are shown. The default setting of the table shows only selected QSO information such as Time, Call, RST, Frequency etc. 

To edit a value directly in the table, right-click it and choose `Edit Value`. Double-click a callsign to open the [[QSO-Detail]] dialog.

The table shows standard [ADIF](https://www.adif.org/) fields and has an `Additional Fields` column. This column stores fields from an ADIF file that have no dedicated column, including fields written by other logging applications. Edit it only if you are familiar with JSON and ADIF field names.

Example of the Additional Fields format
``
{
    "app_cqrlog_dxcc": "F",
    "app_cqrlog_profile": "2|JO70GD|Bohdanecska||"
}
``

ADI and ADX exports can include additional fields. Each online service has its own list of fields for uploads. See [[Upload QSO]] for details.

The QSO summary information can be displayed as a tooltip of the Callsign column.

Each column can be moved by the operator to the order based on preferences. This column layout is saved for future use. Operator only needs to drag the column and move it to the desired position.

|   Context Menu Field | Description                                                  |
| -------------------: | ------------------------------------------------------------ |
|           Edit Value | Editing of the currently selected logbook field.<br>If more than one row is selected, these row are changed so that the value of the edited item is used for all selected records |
|      Export Selected | Export currently selected logbook record                     |
| Update from Callbook | For selected QSOs, add missing information from the callbook |
|      Filter Callsign | Use currently selected callsign as a callsign filter         |
|        Lookup on Web | Search for the callsign on the web. Set the URL under `Settings` → `Callbook` → `Web Lookup Button`. |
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
Use the search menu to look for a callsign, gridsquare or a reference such as a POTA park. You can combine the search with the band, mode, country, club and user-defined filters. QLog shows contacts that match all active filters.

Create or edit saved filters under `Logbook` → `QSO Filters`. Use the `...` button beside a selected filter to change its values temporarily. QLog keeps the saved filter as it is.

## New QSO

An user can insert many QSO parameters (``Details`` Tab). Some of them are computed automatically (`Continent, ITU, CQZ etc`), some of them have an auto-completion feature (`IOTA, SOTA, WWFF`), some of them have a free text format.

QSO time can be manually started by pressing ![](https://foldynl.github.io/QLog/screens/play.svg) or stopped by pressing ![](https://foldynl.github.io/QLog/screens/stop.svg). Time is automatically started when `RSTs` is focused. The time can be restarted by pressing `F8` (or stopped by `F9`). Time-off is flashing green when QSO Time is running.

Use `Tab` to move through the fields. After entering a callsign, press `Space` to skip both reports and go straight to the next field in your layout. If the timer is running, `Enter` saves the QSO from the report fields and most quick-entry fields. Use `Save` or `F10` to log a contact from any field. `Ctrl` + `S` is the default keyboard shortcut for `Save`.

In `Callsign`, `Enter` starts a lookup when the callbook is active ![](https://foldynl.github.io/QLog/screens/search-globe_green.svg). When the callbook is inactive ![](https://foldynl.github.io/QLog/screens/search-globe_red.svg) or paused ![](https://foldynl.github.io/QLog/screens/search-globe_orange.svg), `Enter` saves the QSO. In `POTA`, `SOTA` and `WWFF`, `Enter` looks up the reference.

### Frequency and Band Selection

The `Band/Freq` field can contain either an exact frequency or only a band. Use the arrow inside the field to select `MHz` for exact frequency entry or one of the enabled bands when the exact frequency is not known. In `MHz` mode, QLog derives the band from the entered frequency. A frequency outside a known band is shown in red. When you enter only a band, QLog saves the band and leaves the frequency empty. The list shows bands enabled under `Settings` → `Bands`.

Band selection is available when the rig is disconnected or Manual Entry mode is active. When a rig is connected, the selector is disabled and the frequency follows the rig. QLog remembers the selected input mode. Switching from a band back to `MHz` restores the last exact frequency if it belongs to that band; otherwise, it uses the band's starting frequency. The same behavior applies to the RX and TX fields when both are shown.

### Manually Entered and Automatically Filled Fields

QLog can fill callsign-related fields from previous QSOs, spots, callbooks, and POTA, SOTA, or WWFF directories. A value entered or changed manually by the operator takes precedence over these automatic sources. Typing, confirming, or correcting the Callsign therefore does not clear or replace manually edited `Name`, `Locator`, `QTH`, `DOK`, `IOTA`, `Email`, `County`, `Web`, `State`, or `QSL via` values. Other fields that were not edited manually continue to be cleared and filled for the current Callsign as usual.

Clearing a manually edited field allows an automatic source to fill it again during a subsequent lookup or update. Clearing the entire Callsign or resetting, cancelling, or saving the QSO clears this manual-field protection for the next QSO.

If `POTA`, `SOTA`, or `WWFF` is entered and `Enter` is pressed, QLog fills `QTH` and `Locator` from the corresponding directory unless those fields were edited manually. To replace a manually edited `QTH` or `Locator` with xOTA data, clear the field first and press `Enter` in the corresponding xOTA field. If more than one xOTA reference is present, pressing `Enter` in a particular field selects the data from that directory. For `SOTA`, QLog also shows and stores the altitude when it is available.

``DXCC`` Tab shows DXCC information related to the current callsign.

``My Station`` Tab contains information related to an own station. The important parameter is Station Profile. The station profile defined own callsign, own gridsquare, own QTH and operator name. Beside mentioned the station profile, the Tab contains Antenna, Rig profiles.

``My Notes`` Tab is used to store your own general notes about the QSO – free text. 

If the current Rig Profile contains a RX/TX frequency offsets the QLog shows recalculated RX/TX frequencies.

If a new QSO is saved then additional information are stored or computed:
* Distance (when Locator is present)
* value of SFI, k-index, a-index
* etc.

The `Web` button opens a callsign lookup in your browser. Set the URL under `Settings` → `Callbook` → `Web Lookup Button`.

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
  | $$\color{green}{New Band/Mode}$$ | The entity has been worked before. This band, this mode group, or both are new for it. |
  | $$\color{blue}{New Slot}$$       | This DXCC entity has already been worked on this band and in this mode group, but not in this exact band + mode combination. |
  | $$\color{orange}{Worked}$$       | This DXCC entity, band, mode group, and band/mode slot have already been worked, but not confirmed. |
  | $$\color{lightgray}{Duplicate}$$ | The QSO is a duplicate under the active contest dupe rules. |
  | $${Confirmed}$$                  | This DXCC entity, band, mode group, and band/mode slot have already been confirmed by one of the enabled DXCC confirmation sources. |

  The table shows the default colors. Change them under `Settings` → `GUI`. Choose which confirmations count under `Settings` → `Sync & QSL` → `Others`.

  When you select `SAT` as the propagation mode, QLog checks Satellite DXCC across all bands and modes. For other propagation modes, it checks band and mode using contacts made outside satellite operation.


### Club Member Status Color

QLog uses different colors to indicate status depending on the state of Club Member status.

| State Name                       | Description                                         |
| -------------------------------- | --------------------------------------------------- |
| $$\color{red}{New Club}$$        | New Club                                            |
| $$\color{green}{New Band/Mode}$$ | New Band Mode for the club                          |
| $$\color{blue}{New Slot}$$       | Club has already been worked on this band and in this mode group, but not in this exact band + mode combination. |
| $$\color{orange}{Worked}$$       | Already Worked                                      |
| $${Confirmed}$$                  | A contact with a club member on this band and in this mode group is confirmed by one of the enabled confirmation sources. |

### QSY Wiping

Enable `QSY Wiping` for the rig profile under `Settings` → `Equipment` → `Rigs`. If you have started filling in a contact and the timer is stopped, QLog clears the entry when you tune far enough from its frequencies. The tuning distance depends on the rig's filter width or QLog's normal filter width for the mode. In split operation, switching between the two frequencies keeps the entry.

QSY Wiping needs a connected rig that reports its frequency. It is inactive during Manual Entry.

### Callsign Whisperer

When you tune close to a Bandmap spot, Callsign Whisperer shows its callsign beside the `Callsign` label. Move to `RSTs` with the callsign field empty to use the suggestion and start the timer.

Press `Alt` + `Return` on the main keyboard to use the suggestion without starting the timer. The shortcut also applies [Comment Takeover](DX-Cluster#comment-takeover) and copies any [Bandmap note](Band-Map#spot-notes) set to go into the QSO. You can change the shortcut under `Settings` → `GUI` → `Shortcuts`.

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
