# QLog - Hamradio Logbook

QLog is an amateur radio logging application for Linux, MacOS, Windows. It is based on the Qt framework and uses SQLite as the database back-end.

QLog aims to stay simple, but still provide the tools expected from a daily station log. It is focused on general logging, station operation, awards, QSL workflows, and service integration. It is not primarily a contest logger.

Which DXCC entities have I worked on 20 m but still need on 15 m? With the optional [QLog-MCP](https://github.com/foldynl/QLog-MCP) server, you can ask an AI assistant questions like this about your own logbook. The project page includes setup instructions and more questions to try.

## Features

### Station Operation

* Customizable GUI and station profiles
* Rig control via [Hamlib](https://hamlib.github.io/), [Omnirig v1](https://www.dxatlas.com/omnirig/) (Windows only), [Omnirig v2](https://www.hb9ryz.ch/omnirig/) (Windows only), [TCI](https://eesdr.com/en/), and [FLRig](https://www.w1hkj.org/)
* Rotator control via [Hamlib](https://hamlib.github.io/) and [PSTRotator](https://pstrotator.com/)
* Bandmap, DX cluster, WSJT-X integration, CW Console, and basic contest support
* CW keyer support: [CWDaemon](https://cwdaemon.sourceforge.net/), [FLDigi](http://www.w1hkj.com/), Morse over CAT, and WinKey v1/v2 compatible hardware

### Logbook and Services

* SQLite database back-end
* Custom QSO filters, exports, statistics, awards, and QSL gallery
* [HamQTH](https://www.hamqth.com/) and [QRZ.com](https://www.qrz.com/) callbook integration
* [LoTW](https://lotw.arrl.org/lotwuser/default), [eQSL](https://www.eqsl.cc/qslcard/Index.cfm), [QRZ.com](https://www.qrz.com/), [Clublog](https://clublog.org/), [HRDLog.net](https://www.hrdlog.net/), [ON4KST](http://www.on4kst.com/chat/start.php), [Cloudlog](https://www.magicbug.co.uk/cloudlog/) and [Wavelog](https://www.wavelog.org/) integration
* Secure password storage for all services with a password or security token
* Club member lookup

### Maps and Extras

* Online and offline maps
* Profile images
* QSL label printing
* Backup, migration, notifications, and external-source management
* No ads, no user tracking, no hidden telemetry - simply free and open-source

## Content

### Start Here

* [[Installation]]
* [[Initial Setup]]
* [[Main Window]]
* [[Shortcuts]]
* [[Tips-&-Tricks]]

### Logging and QSO Workflows

* [[QSO Detail]]
* [[Check Logbook]]
* [[QSO Export]]
* [[QSO Statistics]]
* [[Awards]]
* [[Contest Support]]
* [[POTA Activations]]

### QSL and Online Services

* [[Upload QSO]]
* [[Download QSL]]
* [[QSL Gallery]]
* [[QSL Label Print]]
* [[External Sources]]

### Station Tools

* [[Rig]]
* [[Rotator]]
* [[Band Map]]
* [[DX Cluster]]
* [[WSJTX]]
* [[CW Console]]
* [[Fldigi]]
* [[Clock]]

### Maps, Alerts and Communication

* [[Online/Offline Maps]]
* [[Alerts]]
* [[Chat]]
* [[Notifications]]
* [[Profile Image]]

### Maintenance and Reference

* [[Autobackup]]
* [[Pack-Unpack Data]]
* [[Opened Ports]]
* [[Debug Log Level]]
* [[Multi language Support]]
* [[Unofficial-Repositories]]

## Changelog

This table summarizes all changes in QLog wiki.

| Date      | Description                                                  |
| --------- | ------------------------------------------------------------ |
| 13/12/2026 | **QLog v0.55.1 Release**<br/>- Updated [[Download QSL]] - Added QSO Date Range |
| 06/12/2026 | **QLog v0.55.0 Release**<br/>- Added [[Check Logbook]] - QSO validation, corrections and duplicate review<br/>- Updated [[Band Map]] - Added drag panning and spot notes<br/>- Updated [[DX Cluster]] - Added Comment Takeover; spots stay in place while reading<br/>- Updated [[Initial Setup]] - Added CW output and PTT timing per rig, `<COMMENT>` and `<MYNOTES>` macros<br/>- Updated [[Online Offline Maps]] - Added Grid Status and automatic IBP status updates<br/>- Updated [[POTA Activations]] - Added automatic park lookup from POTA.app spots<br/>- Updated [[Download QSL]] - Described separate saved download dates for each eQSL/LoTW account and date option |
| 20/10/2026 | **QLog v0.54.0 Release**<br/>- Updated [[QSL Label Print]] - Added Ordering, Routing and QSL Manager<br/>- Updated [[Awards]] - Added WAJA, Polish PGA<br/>- Updated [[Initial Setup]] - Added an additional backup folder option<br/>- Updated [[Alerts]] - Added native OS notifications and notification deduplication; reworked Log Status filtering<br/>- Updated [[WSJTX]] - Added Multiple WSJT-X Instances, Activity Bars<br/>- Updated [[DX Cluster]] - Updated Spot QSO / Last QSO; added Comment Template<br/>- Updated [[Installation]] - Updated sources<br/>- Updated [[External Sources]] -  Described Postponed update of sources.<br/>- Updated [[Rig]] - Added Tune frequency by hovered digi; Changed the default step from 10kHz to 10Hz. |
| 18/09/2026 | **QLog v0.53.0 Release**<br/>- Updated [[Awards]] - Added WANA, Canada Awards, RAC<br/>- Updated [[Main Window]] - Added Clearing a manually edited fields; Added Frequency and Band Selection; Added an editing of User-defined filter parameters |
| 21/08/2026 | **QLog v0.52.0 Release**<br/>- Updated [[External Sources]] - Added PSK Reporter, QSLInfo.de, and RBN; updated the Terminator URL<br/>- Updated [[Download QSL]] - Added the `All Log Callsigns` option for LoTW and LoTW DXCC credit downloads<br/>- Updated [[Fldigi]] - Added ADIF logging over UDP<br/>- Updated [[Initial Setup]] - Updated the Antenna Profile (Assigned Rotator and Auto-Select on Bands)<br/>- Updated [[Initial Setup]] - Added QSL Manager Database settings to the Callbook section<br/>- Updated [[Initial Setup]] - Added fldigi ADIF-over-UDP network settings<br/>- Updated [[Initial Setup]] - Added the DXCC Entity Flags option<br/>- Updated [[Installation]] - Added Fedora installation instructions<br/>- Updated [[Online Offline Maps]] - Added the `Heard Me` layer and SNR visualization for `WSJTX-CQ`<br/>- Updated [[Online Offline Maps]] - Added Antenna Targeting by Click - Context Menu<br/>- Updated [[Opened Ports]] - Added the fldigi UDP port<br/>- Updated [[QSL Label Print]] - Added a custom page-size option<br/>- Updated [[QSO Statistics]] - Added a per-operator histogram<br/>- Updated [[Rotator]] - Added antenna assignment, Added zooming and moving maps to Rotator Widget<br/>- Updated [[Main Window]] - Added the `Mark QSL Sent` context-menu action<br/>- Updated [[Tips-&-Tricks]] - Removed the Distance Unit chapter<br/>- Updated [[Contest Support]] - Added Flexible Linking for the received exchange field |
| 07/06/2026 | **QLog v0.51.0 Release**<br/>- Updated [[QSL Label Print]] - Added QSL Card Print Support<br/>- Updated [[Band Map]]  - Added Guide, IBP clickable markers<br/>- Updated [[Rig]] - Added Bandmap Guide, IBP, SOS Labeles<br/>- Updated [[Awards]] - Added WAIP, WAAC, Rule Button<br/>- Updated [[Download QSL]] - Added LoTW DXCC Credits<br/>- Updated [[Initial Setup]] - Added StartupADI, Bandmap Guide, Colors for DXCC Status<br/>- Updated [[External Sources]] - Added Value List Refresh |
| 26/04/2026 | **QLog v0.50.0 Release**<br/>- Updated  [[Initial Setup]] - Added Rig Split Mode, Added Danger Zone Tab description<br/>- Updated [[Debug Log Level]] - Added Developer Tools<br/>- Added [[QSL Label Print]] - Added Label Print Support<br/>- Updated [[Main Window]] - Updated QSO Context menu; Added Mark QSL RCV and Mark QSL Requested<br/>- Updated [[Awards]] - Added DXCC Submission List.<br/>- Updated [[External Sources]] - Updated sources for POTA, SOTA, WWFF and Sat<br/>- Updated [[DX Cluster]] - Search can contain a pre-filled callsing from NewContact |
| 13/03/2026 | **QLog v0.49.0 Release**<br/>- Added [[Pack-Unpack Data]] - Added Computer to Computer migration option.<br/>- Added [[QSL Gallery]] - Added QSL Gallery<br/>- Updated [[Initial Setup]] - Added Rig sharing description; Added Speed Up/Down CW Macros, Paddle Swap, Sidetone Settings<br/>- Updated [[Band Map]] - Added Emergency frequencies<br/>- Updated [[Awards]] - Added County-Based Awards<br/>- Updated [[Opened-Ports]] - Added Rig Sharing Port<br/>- Updated [[Autobackup]] - Added an explanation about database export and backup. |
| 30/01/2026 | **QLog v0.48.0 Release**<br/>- Updated [[Rig]] - Added fine-tune the frequency description<br/>- Updated [[Awards]] - Updated screenshot<br/>- Updated [[QSO Statistics]] - Updated screenshots<br/>- Updated [[Alerts]] - Updated screenshot<br/>- Updated [[WSJTX]] - Added WSJTX Colort CQ Spot description<br/>- Updated [[Initial Setup]] - Changed Default PWR meaning for TCI Interface, Added WSJTX Color CQ Spot Option description<br/> |
| 06/12/2025 | **QLog v0.47.0 Release**<br/>- Updated [[Installation]] - Added Visual C++ Redistributable for Windows platform<br/>- Updated [[Initial-Setup]] - Added CIV-Addr and RTS/DTR setting to Rig Control, Added the Distance Unit Control |
| 12/09/2025 | **QLog v0.46.0 Release**<br/>- Updated [[CW Console]] - Added Interval Macro Buttons description, Keyer HW Button Mapping<br/>- Updated [[Initial Setup]] - Keyer HW Button Mapping,  Mode's Report cursor position setting<br/>- Updated [[Notifications]] - Added Rig HeartBeat<br/>- Updated [[DX Cluster]] - Adds POTA information other source to the Comment field<br/>- Updated [[WSJTX]] - Adds POTA information to the CQ-Message<br/>- Updated [[External Sources]] - Added POTA API URL<br/>- Updated [[Shortcuts]] - Added auto-repeat CW Macro shortcuts |
| 11/07/2025 | **QLog v0.45.0 Release**<br/>- Added [[Upload QSO]] - a new Upload QSO Dialog<br/>- Added [[Download-QSL]] - a new Download QSL Dialog<br/>- Updtaed [[CW Console]] - Added FLRig CW limitation <br/>- Updated [[Debug Log Level]] - Added Debug Log Under Windows section<br/>- Updated [[Tips-&-Tricks]] - Added Controlling Icom 7300 via Flrig |
| 09/05/2025 | **QLog v0.44.0 Release**<br/>- Updated [[Rotator]] - Updated needles description. |
| 04/04/2025 | **QLog v0.43.0 Release**<br/>- Updated [[Band Map]] - Added Multiple bandmap support<br/>- Updated [[Initial Setup]] - Supported Winkey is v1 and v2<br/>- Updated [[Tips-&-Tricks]] - Added CSN S.A.T. Configuration tip<br/>- Updated [[Tips-&-Tricks]] - Added [HamAward](https://hamaward.cloud/) / HamConnect Connection<br/>- Updated [[eQSL]] - Updated screenshot - new QSL Message Field Selection<br/>- Updated [[Debug Log Level]] - added macOS settings |
| 14/02/2025 | **QLog v0.42.0 Release**<br/>- Updated [[Awards]] - Added Gridsquare 2,4,6-Chars<br/>- Updated [[Initial Setup]] - Added New CW Macro `<QTH>`, Renamed the Shortcuts chapter to GUI <br/>- Updated [[DX Cluster]] - Added 15-min Trend as a new DX View option<br/>- Updated [[External Sources]] - Updated IOTA Download URL, Added DX Trend URL |
| 11/01/2025 | **QLog v0.41.0 Release**<br/>- Updated [[Alerts]] - Added Special Programs IOTA/SOTA/POTA/WWFF Filter<br/>- Updated [[Debug Log Level]] - Added Command line debug switch `-d` description<br/>- Updated [[Initial Setup]] - Added Other Tab to Sync & QSL Tab to defined QSL type for the Confirmed QSO.<br/>- Updated [[Main Window]] - Added a new context menu item - Update from Callbook<br/>- Updated [[QSO Export]] - Added POTA-Specific export Description<br/>- Updated [[Notifications]] - Added Rig Status Notification Description<br/>- Added [[POTA Activations]] - Added a new page about POTA in QLog |
| 24/11/2024 | **QLog v0.40.0 Release**<br/>- Added [[Contest-Support]] - Added new page about a basic support for contesting <br/>- Added [[Tips-&-Tricks]] - Added a new page with tips and tricks from the users<br/>- Updated [[Initial Setup]] - Added CW macros EXCHSTR, EXCHNR, EXCHNRN<br/>- Updated [[Initial Setup]] - Added Operator Callsign and County to Station Profile<br/>- Updated [[QSO Export]] - Added User-filter<br/>- Updated [[Alerts]] - Added CQZ and ITUZ filter options<br/>- Updated [[Main Window]] - Updated New QSO Area Layout - Activity chapter - the Activity is a new function to control layout and device profiles, QSO Color Gray means DUPE<br/>- Updated [[Installation]] - Added details for Windows Compilation |
| 5/10/2024 | **QLog v0.39.0 Release**<br/>- Updated [[DX-Cluster]] - Added Full-text search<br/>- Updated [[Autobackup]] - Change Backup Policy |
| 29/8/2024 | **QLog v0.38.0 Release**<br/>- Updated [[Awards] - Added SOTA/POTA/WWFF support<br/>- Updated [[Main Window]] - Added Context menu item - Send DX Spot<br/>- Updated [[Initial-Setup]] - Added RIG PTT Type, updated screenshots, removed DXCC Tab |
| 10/7/2024 | - Added [[Profile Image]] - Added missing page introduced in the release 0.37.0 |
| 2/7/2024 | - Updated  [[Multi-language-Support]] - Added How-To for translations. |
| 1/7/2024 | **QLog v0.37.0 Release**<br/>- Updated [[Alerts]] - Sortable View; Double-click behaviour described.<br/>- Updated [[DX-Cluster]] - Delete DXC Server only via the Local Menu<br/>- Updated [[External-Sources]] - Big CTY file is used for DXCC<br/>- Updated [[Initial-Setup]] - Added Shortcuts chapter<br/>- Updated [[Multi-language-Support]] - Added Spanish<br/>- Updated [[Online-Offline-Maps]] - Added WSJTX CQ Spots Layer<br/>- Updated [[Shortcuts]] - Fixed and Changeable Shortcuts<br/>- Updated [[WSJTX]] - Sortable View |
| 7/6/2024 | **QLog v0.36.0 Release**<br/>- Updated [[Initial-Setup]] - Updated Bands screenshot<br/>- Updated [[Installation]] - MacOS is marked as an experimental - only for developers<br/>- Updated [[Shortcuts]] - Added PgUp/Dn for band switching.<br/>- Updated [[WSJTX]] - Added that ADIF log messages are supported<br/>- Updated [[Autobackup]] - Added Linux Flatpak paths |
| 3/5/2024 | **QLog v0.35.0 Release**<br/>- Updated [[Initial-Setup]] - Added Rotator Interface PSTRotator<br/>- Updated [[Band Map]] - Added Blue bar to identify tuned mode inside the band. Callsign tooltip shows Callsign, Frequency, Mode, Comments<br/>- Updated [[CW Console]] - Word/Whole mode; Added note about text message length limit<br/>- Updated [[Autobackup]] - Added location of DB file and configuration file.<br/>- Updated [[Initial-Setup]] - Added ITU, CQZ to Station Profile |
| 25/3/2024 | **QLog v0.34.0 Release**<br/>- Updated [[Rotator]] - Added Azimuth by Clicking, Short/Long Path Button<br/>- Updated [[Initial-Setup]] - Added chapter about `Morse over CAT`  message length limitation. |
| 8/3/2024 | **QLog v0.33.0 Release**<br/>- Updated [[Initial-Setup]] - Added Rig Interfaces TCI <br/>- Updated [[Installation]] - Updated supported Rig interfaces and libs<br/>- Updated [[Main Window]]] - Updated description to New QSO chapter how to save QSO by pressing `Enter` - temporary paused Callbook search. |
| 10/2/2024 | **QLog v0.32.0 Release**<br/>- Updated [[Clublog]] - Added Real-time Upload, added Real-time limitation description, added Clear and Re-upload option, changed Upload callsign setting <br/>- Updated [[Installation]] - Updated supported Rig interfaces<br/>- Updated [[Initial-Setup]] - Added Rig Interfaces Omnirig v1 and v2 |
| 5/1/2024 | **QLog v0.31.0 Release**<br/>- Updated [[Online/Offline Maps]] - IBP double-click tunes frequency and switch mode to CW <br/>- Updated [[DX Cluster]] - Changed connect string to form `username@server:port`<br/>- Updated [[DX Cluster]] - Added Clear and Keep Spots items to the context menu<br/>- Updated [[DX Cluster]] - Added password support description<br/>- Updated [[eQSL]] - Change QSL image storage.<br/>- Updated [[Main Window]] - Added description to New QSO chapter how to save QSO by pressing `Enter` |
| 1/12/2023 | **QLog v0.30.0 Release**<br/>- Updated [[Awards]] - Added WPX<br/>- Updated [[Installation]] - Added Flatpak package repository, Added qmake parameters `PTHREADINCLUDEPATH` and `PTHREADLIBPATH`<br/>- Updated [[Multi-language Support]] - Added Support for dynamic i18n file load.<br/>- Updated [[QSO Detail]] - Newly QSL files are imported to database. Local filesystem is no longer in use. All old QSL files are migrated from filesystem to database during upgrade phase. |
| 20/10/2023 | **QLog v0.29.0 Release**<br/>- Updated [[Awards]] - Added WAS<br/>- Updated [[Main Window]] - Updated New QSO Area Layout chapter - Added Col A, B, C for QSO Detail Tab<br/>- Updated [[Multi-language Support]] - Added Time/Date format, Distance Unit (km/miles) setting |
| 22/09/2023 | **QLog v0.28.0 Release**<br/>- Added [[Chat]] - Added Chat description <br/>- Updated [[Online Offline Maps]] - Added Chat Layer, Added Double-click event for IBP layer<br/>- Updated [[Rotator]] - Antenna Azimuth offset and Antenna Azimuth Beamwidth setting description <br/>- Updated [[Initial-Setup]] - Added Antenna Azimuth and Azimuth Beamwidth to Antenna Profile, Chat Setting<br/>- Updated [[QSO Detail]] - Added details about QSL Management workflows. |
| 21/08/2023 | **QLog v0.27.0 Release**<br/>- Added [[HRDLog]] - Added HRDLog <br/>- Updated [[Initial Setup]] - Added HRDLog, Updated Rig Setting - Serial/Network Port Type<br/>- Updated [[External Sources]] - Added HRDLog source |
| 30/07/2023 | **QLog v0.26.0 Release**<br/>- Updated [[Main Window]] - Added New QSO Area Layout chapter.<br/>- Updated [[Initial Setup]] - Added Web Lookup URL option.<br/>- Updated [[Main Window]] - Updated New QSO - Added behaviour of the spacebar press in Callsign field.<br>- Updated [[Shortcuts]] - Added Spacebar behavior in the New QSO Callsign Field |
| 04/07/2023 | **QLog v0.25.0 Release**<br/>- Added [[QSO Export]] - a new page about QSO Exports<br/>- Updated [[Multi-language Support]] - added example of setting Linux/Windows<br/>- Updated [[Debug Log Level]] - Added ThreadID field in the Debug Message |
| 16/06/2023 | **QLog v0.24.0 Release**<br/>- Bugfix release only - no WIKI change|
| 09/06/2023 | **QLog v0.23.0 Release**<br/>- Updated [[Fldigi]] - Added support for CW Keyer<br/>- Updated [[Initial Setup]] - Added new Keyers CWDaemon, FLDigi<br/>- Updated [[Online Offline Maps]] - Added multi-language support<br/>- Updated [[Installation]] - Added Supported Keyers |
| 07/05/2023 | **QLog v0.22.0 Release**<br/>- Updated screenshot only|
| 16/04/2023 | **QLog v0.21.0 Release**<br/>- Updated [[Online Offline Maps]] - Added Antenna Beam<br/>- Updated [[Initial Setup]] - Added Club Tab, Rotator User-defined buttons<br/>- Updated [[Rotator]] - Added User-defined buttons<br/>- Update [[Main Window]] - Added Club Filter, Club Status color description.<br/>- Updated [[Notifications]] - Added Club member information to Alert, DXC and WSJTX messages<br/>- Updated [[Alerts]] - Added `Member` filter<br/>- Update [[External Sources]] - Added Membership sources |
| 14/03/2023 | **QLog v0.20.0 Release**<br/>- Updated [[Online Offline Maps]] - Added MUF and IBP<br/>- Updated [[External Sources]] - Added MUF source |
| 17/02/2023 | **QLog v0.19.0 Release**<br/>- Updated [[Awards]] - Displaying QSOs related to each cell (country or band)<br/>- Updated [[Band Map]]  - Added Callsign color description <br/>- Updated [[DX Cluster]] - Added missing Console, Added Callsign color description<br/>- Updated [[External Sources]] - Added Aurora and Heatmap sources<br/>- Updated [[Initial Setup]] - Added Multicast support for WSJTX<br/>- Updated [[Main Window]]  - Added Callsign color description <br/>- Updated [[Online Offline Maps]] - Added Online Map Layers description<br/>- Updated [[Shortcuts]] - Added missing `F1` - `F7`, Updated `CTRL` + `Mouse Wheel` |
| 15/01/2023 | **QLog v0.18.0 Release**<br/>- Updated [[Alerts]] - Added notes about Spots sorting<br>- Updated [[Alerts]] - updated screenshot<br>- Updated [[Awards]] - Notes about changing DXCC calculation based on My DXCC Entity<br>- Updated [[External Sources]] - Added POTA Source<br>- Updated [[Installation]] - Reorganize page, Added compilation parameters description, QT6 compilation steps<br>- Updated [[Main Window]] - How SOTA/POTA/WWFF are used to fill QTH/Locator<br>- Updated [[Main Window]] - Added Propagation Detail description<br>- Updated [[Notifications]] - Added new DX Spot Status - confirmed<br>- Updated [[WSJTX]] - Added Filter to the context menu description<br>- Updated [[QSO Detail]] - Added Callsign Tooltip QSO Detail chapter |
| 18/12/2022 | **QLog v0.17.0 Release**<br/>- Updated [[CW Console]] - Added Sync CW Speed<br/>- Updated [[Initial Setup]] - Port setting is available for network-connected Rigs<br/>- Updated [[Initial Setup]] - Rig Poll Interval also for network-connected Rigs<br/>- Updated [[Initial Setup]] - Added Sync CW Speed<br/>- Updated [[External Sources]] - Updated sources for IOTA, SOTA, WWFF |
| 20/11/2022 | **QLog v0.16.0 Release**<br/>- Updated [[Main Window]] - Added Manual Entry Mode<br/>- Updated [[Main Window]] - Logbook columns are movable and column layout is saved<br/>- Updated [[DX Cluster]] - Added Context Menu entry -  Column Visibility <br/>- Updated [[DX Cluster]] - Columns are movable and column layout is saved<br/>- Updated [[WSJTX]] - Added Context Menu entry -  Column Visibility <br/>- Updated [[WSJTX]] -  Columns are movable and column layout is saved<br/>- Updated [[Installation]] - Added information for MacOS Users |
| 16/10/2022 | **QLog v0.15.0 Release**<br/>- Updated [[Home]] - Changed Qt5 to the generic Qt<br/>- Updated [[Installation]] - Changed Qt5 to the generic Qt |
| 2/10/2022 | **QLog v0.14.1 Release**<br/>- Updated [[CW Console]] - Halt button added Hamlib 4.x notes|
| 29/9/2022  | **QLog v0.14.0 Release**<br/>- Added [[CW Console]]<br/>- Updated [[DX Cluster]] - Send commands, Switch views<br/>- Updated [[Initial Setup]] - Added CW Key Profiles, Added CW Shortcuts Profiles, Added "Assigned" Key to Rig Profile, Added CW Key Speed to Rig Profile. <br/>- Updated [[Notifications]] - Added message types `wcyspot`, `wwvspot` and `toallspot`<br/>- Updated [[Shortcuts]] - Added `ALT + LEFT/RIGH ARROW`, `ALT + UP/DOWN ARROW`, `ALT + C`<br>-Updated [[Installation]] - Added QT SerialPort module |
| 6/8/2022  | **QLog v0.13.0 Release**<br>- Updated [[Installation]] - Added MacOS Notes for developer<br/>- Updated [[Installation]] - Removed notes about supported versions of Ubuntu<br/>- Updated [[Main Window]] - Newly QSO timer is flashing when QSO is started<br>- Updated [[Main Window]] - Added QSY Wiping chapter<br>- Updated [[Main Window]] - Added Callsign Whisperer chapter<br>- Updated [[Band Map]] - Added Callsign's ToolTips - comments from DX Cluster<br>- Updated [[Shortcuts]] - Added `ALT + Return`, `CTRL` + `Mouse Wheel`<br>- Fixed typos |
| 18/7/2022 | [[Installation]] - Added MacOS compilation section           |
| 15/7/2022 | **QLog v0.12.0 Release**<br>- Updated [[Main Window]] - New QSO time start/stop description; added Automatic QSO Time start when RSTs is focused; Added QT Style and Dark Mode chapter.<br>- Updated [[QSO Statistics]] - Listed all stats; added new `Show on Map` - `ODX` option.<br/>- Updated [[Shortcuts]] - Remove F2 shortcut. |
| 26/6/2022 | **QLog v0.11.0 Release**<br>- Added [[QSO Detail]]<br>- Updated [[External Sources]] - Updated Online services, added build-in sources, added external API  links |
| 24/6/2022 | **WIKI Initial commit**                                      |
