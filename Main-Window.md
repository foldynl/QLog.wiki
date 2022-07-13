The main windows is divided into the following sections:
* **QSO Table**
* **QSO Filters**
* **New QSO**
* **Additional Windows**

![Screenshot](https://foldynl.github.io/QLog/screens/qlog_main.png)

## QSO Table
QSO table is a core component of the main windows where all user’s QSO are shown. The default setting of the table shows only selected QSO information such as Time, Call, RST, Frequency etc. 

The QSO information can be edited when user presses CTRL+E on the selected value. It is also possible to start Field Edit mode via window Context Menu (Right-click). It is also possible to double-click on the QSO record, that will launch the [QSO Detail]] dialog.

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

| Context Menu Field | Description                                                  |
| ------------------ | ------------------------------------------------------------ |
| Edit Value         | Editing of the currently selected logbook field.<br>If more than one row is selected, these row are changed so that the value of the edited item is used for all selected records |
| Export Selected    | Export currently selected logbook record                     |
| Filter Callsign    | uses currently selected callsign as a callsign filter        |
| Lookup on QRZ      | search callsign on QRZ                                       |
| Column Visibility  | Logbook column visibility setting                            |
| Delete             | deletes currently selected logbook record                    |

### QSL Cards Management

The user can display received QSL cards from eQSL by double-clicking on column `eQSLr`. QSL Image is downloaded from eQSL service and shown in default image viewer. The image is locally store for future usage.

If user wants to import/show a paper QSL then it is possible via double-clicking on the column `QSLr`.

In both cases the field must have the value 'Y'

## QSO Filters
The QSO Table can be filtered via callsign, pre-defined or user-defined filters.

Qlog has 3 pre-defined filters

* **Band Filter** – only enabled bands are shown
* **Mode Filter** – only enabled modes are shown
* **Country Filter** – only countries in the log

**User-defined filter** can be defined via ``Logbook`` → ``QSO Filters`` setting.

All filters, callsign match, pre-defined and user-defined filters can be used in the same table. The result is computed as logical statement

``callsign AND band AND mode AND Country AND user-defined``

## New QSO

An user can insert many QSO parameters (``Details`` Tab). Some of them are computed automatically (`Continent, ITU, CQZ etc`), some of them have an auto-completion feature (`IOTA, SOTA`), some of them have a free text format.

QSO time can be manually started by pressing ![](https://foldynl.github.io/QLog/screens/play.svg) or stopped by pressing ![](https://foldynl.github.io/QLog/screens/stop.svg). Time is automatically started when `RSTs` is focused. The time can be restarted by pressing `F8` (or stopped by `F9`).

The ``SAT`` Tab is active only in case when Propagation mode is set to “SATELLITE”. An user can define the name of SAT and used mode.

``DXCC`` Tab shows DXCC information related to the current callsign.

``My Station`` Tab contains information related to an own station. The important parameter is Station Profile. The station profile defined own callsign, own gridsquare, own QTH and operator name. Beside mentioned the station profile, the Tab contains Antenna, Rig profiles.

``My Notes`` Tab is used to store your own general notes about the QSO – free text. 

If the current Rig Profile contains a RX/TX frequency offsets the QLog shows recalculated RX/TX frequencies.

If a new QSO is saved then additional information are stored or computed:
* Distance (when Locator is present)
* value of SFI, k-index, a-index
* etc.

## QT Style and Dark Mode

QLog supports changing the QT style via the `-style` input parameter. However, there are some limitations. 

1) If the input parameter is not specified, the default style is `Fusion` style;
2) `Dark mode` is only supported for `Fusion` style. If another style is selected, the `Dark Mode` is disabled;
3) The QLog layout is optimized and tuned for the default style (`Fusion`).

## Additional Windows

Qlog contains additional Windows
* [[Band Map]]
* [[Clock]]
* [[DX Cluster]]
* [[Online/Offline Maps]]
* [[Rig]]
* [[Rotator]]
* [[WSJTX]]

All Windows can be docked inside the Main Application Window or floated as a top-level window on the desktop. The windows layouy is saved automatically.

<img src="https://github.com/foldynl/foldynl.github.io/blob/67ff45df05322a93b86b034428ad7578c40117d0/QLog/screens/dock.gif" width="60%" height="60%">