`WSJTX` Window displayes activities received from [WSJT](https://physics.princeton.edu/pulsar/k1jt/wsjtx.html)-X application. 

<img src="https://foldynl.github.io/QLog/screens/wsjtx.png" width="50%" height="50%">

The window shows only stations calling CQ and tracks their activities. Stations displayed in grey were received in the previous period.

**Interaction with WSJT-X**

The operator can double-click the station and QLog will tune the station with WSJTX interface (this requires enabling WSJTX setting `File` → `Settings` → `Reporting` → `Accept UDP Requests` ). 

The receiving of ADIF formatted log messages is also supported. For some applications, this type of logging needs to be turned on explicitly in the applications (JTDX etc.)

**Column Customization**

Each column can be reordered by dragging it to your preferred position. This layout is automatically saved for future sessions. Columns can be sorted according to your preference, with the default setting being sort by time.

Color meaning is the same as it is described in [[Main Window]].

**POTA Integration**

Based on information from [pota.app](https://pota.app/#/), QLog can add details about [POTA](https://parksontheair.com/index.html). If a spot is not reported as a POTA spot via WSJTX but is listed as POTA spot on pota.app, QLog will add POTA information to the received **Message** field and mark it with `[+]`. The POTA information is added only in case of CQ-message.

**WSJTX Color CQ Spot**

When enabled in QLog Setting (`File` → `Settings` → `Network` → `Color CQ Spot`), QLog sends color-coded status indicators back to WSJT-X for each callsign calling CQ, providing visual feedback about each station's status (e.g., new DXCC, needed band, worked before). 

| Context Menu Field | Description                       |
| ------------------ | --------------------------------- |
| Filter             | CQ Spot Filtering                 |
| Column Visibility  | Logbook column visibility setting |

