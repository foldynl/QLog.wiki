The statistic about the confirmed continents, islands, DXCC entities can be shown via `Awards` Window.

Currently following awards can be displayed:

* DXCC
* ITU Zones
* WAC
* WAS
* WAZ
* WPX
* IOTA
* SOTA
* POTA (Activator & Hunter)
* WWFF
* Gridsquare 2-Chars
* Gridsquare 4-Chars
* Gridsquare 6-Chars
* Ukrainian Districts
* US Counties
* Japanese Cities/Ku/Guns
* NZ Counties
* Spanish DMEs
* Russian Districts (RDA)

Green color means Confirmed record, Yellow means Worked record. All awards are calculated for the selected `My DXCC Entity`. This means through all the Callsigns from given DXCC Entity in the log.

<img src="https://foldynl.github.io/QLog/screens/awards.png" width="40%" height="40%">

QSOs related to particular cell (country or band) can be shown by clicking the cell. The selection is then displayed in the [[Main Window]] using the appropriate filters. This selection is only temporary in the [[Main Window]]. If the Awards window is closed, the filters in the [[Main Window]] will return to the original selection.

## County and District Awards

The data is taken from the `County` (`CNTY`) ADIF field of each QSO record.

| Award | Coverage |
| ----- | -------- |
| **US Counties** | Counties of the contiguous USA, Alaska, and Hawaii |
| **Russian Districts (RDA)** | Districts of European Russia, Asiatic Russia, Kaliningrad and associated entities |
| **Japanese Cities/Ku/Guns** | Cities, special wards (ku) and rural districts (gun) of Japan |
| **NZ Counties** | Counties of New Zealand |
| **Spanish DMEs** | Municipalities (Diplomas de Municipios Españoles) of Spain and its territories |
| **Ukrainian Districts** | Districts of Ukraine |

The `County` field must be filled in the QSO record for the contact to be counted. This field can be set manually in the [[QSO-Detail]] dialog or populated automatically when data is received from a callbook.

## DXCC Submission List

This feature directly follows the Awards overview and represents the next practical step; preparing contacts for an actual DXCC submission.

<img src="https://foldynl.github.io/QLog/screens/dxccsubmissionlist.png" width="40%" height="40%">

The (`Logbook` → `DXCC Submission List`) dialog allows to identify QSOs relevant for a DXCC application. The primary parameter is **My DXCC Entity**, which defines from which entity the contacts are evaluated. This follows the same principle as the Awards window; all callsigns belonging to the selected entity are included.

Filtering can be further refined using:

- **User Filter** – limits the selection to a specific subset of the log
- **Category (Mixed / CW / Phone / Digital)** – corresponds to DXCC award categories
- **Confirmation method (LoTW / Paper)** – restricts QSOs based on how they are confirmed
- **Record status**:
  - Not Yet Submitted
  - Submitted (Not Granted)
  - Already Granted

This enables clear separation of:

- new entities ready for submission
- already submitted but not yet granted entries
- entities that have already been credited

Additional control is provided through **Band Scope** and explicit band selection. 

The result is a dynamically updated table showing all matching QSOs in a read-only form. 
