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