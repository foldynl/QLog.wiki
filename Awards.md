The statistic about worked and confirmed award references can be shown via the `Awards` window.

Currently following awards can be displayed:

* **General awards:** DXCC, ITU, WAC, WAS, WAZ, WPX, IOTA
* **Activity programs:** POTA Hunter, POTA Activator, SOTA, WWFF
* **Gridsquare awards:** Gridsquare 2-Chars, Gridsquare 4-Chars, Gridsquare 6-Chars
* **County and district awards:** US Counties, Russian Districts, Japanese Cities/Ku/Guns, NZ Counties, Spanish DMEs, Ukrainian Districts, WAJA, Polish PGA
* **Other regional awards:** WAIP, WAAC, Canada Award, Worked All North America (WANA), Worked All RAC (WARAC)

Green color means confirmed record, yellow means worked record.

Most awards are calculated for the selected `My DXCC Entity`. This means through all the callsigns from the given DXCC entity in the log. Some awards, such as county and district awards, do not use `My DXCC Entity`.

<img src="https://foldynl.github.io/QLog/screens/awards.png" width="40%" height="40%">

The result can be limited by:

- **User Filter**
- Confirmation source (**LoTW**, **eQSL**, **Paper**) where supported by the award
- Mode group: **CW**, **Phone**, **Digi**
- **Not-Worked Only**
- **Not-Confirmed Only**

The available filters depend on the award. For example, WAZ does not count eQSL confirmations, and Polish PGA shows worked and own-operation progress.

The **Rules** button opens award rules in the default web browser when QLog knows the rules URL for the selected award.

QSOs related to particular row or cell can be shown by double-clicking it. The selection is then displayed in the [[Main Window]] using the appropriate filters. This selection is only temporary in the [[Main Window]]. If the Awards window is closed, the filters in the [[Main Window]] will return to the original selection.

## County and District Awards

The data is taken from the `County` (`CNTY`) ADIF field of each QSO record for county and district awards.

| Award | Coverage |
| ----- | -------- |
| **US Counties** | Counties of the contiguous USA, Alaska, and Hawaii |
| **Russian Districts** | Districts of European Russia, Asiatic Russia, Kaliningrad and associated entities |
| **Japanese Cities/Ku/Guns** | Cities, special wards (ku) and rural districts (gun) of Japan |
| **NZ Counties** | Counties of New Zealand |
| **Spanish DMEs** | Municipalities (Diplomas de Municipios Españoles) of Spain and its territories |
| **Ukrainian Districts** | Districts of Ukraine |

The `County` field must be filled in the QSO record for the contact to be counted. This field can be set manually in the [[QSO-Detail]] dialog or populated automatically when data is received from a callbook.

## Other Regional Awards

| Award | Coverage |
| ----- | -------- |
| **WAIP** | Italian provinces. Data is taken from the `State` ADIF field. |
| **WAAC** | African DXCC entities. |
| **Canada Award** | Canadian provinces and territories. Data is taken from the `State` ADIF field. |
| **Worked All North America (WANA)** | North American DXCC entities from the official RAC WANA list. Contacts are matched using the `DXCC` ADIF field. |
| **Worked All RAC (WARAC)** | RAC stations from the official RAC application form. Contacts are matched using the `Callsign` ADIF field. |

## DXCC Submission List

Use `Logbook` → `DXCC Submission List` to find confirmed QSOs for a DXCC application. **My DXCC Entity** selects which of your logged station entities to use, including all callsigns you logged from that entity.

<img src="https://foldynl.github.io/QLog/screens/dxccsubmissionlist.png" width="40%" height="40%">

Use `Service` → `Download LoTW DXCC Credits` to update the granted credits on matching QSOs. The submission list uses those credits.

**DXCC Scope** determines which contacts are considered. **Any Band (Entity Level)** shows one candidate per entity. **Satellite DXCC** shows one satellite contact per entity across all modes and bands. The 5-band, all-band and custom scopes show one candidate per entity and band.

Use **Category** to limit the mode for non-satellite scopes, **Confirmed by** to choose LoTW or paper confirmations, and **User Filter** to limit the log. Under **Show**, choose whether to include contacts for credits that are **Not Yet Submitted**, **Submitted (Not Granted)** or **Already Granted**.

The table updates as you change the options. **Export** opens the ADIF export for the contacts currently listed.
