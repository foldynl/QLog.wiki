`WSJTX` Window show activities received from [WSJT](https://physics.princeton.edu/pulsar/k1jt/wsjtx.html)-X application. 

<img src="https://foldynl.github.io/QLog/screens/wsjtx.png" width="50%" height="50%">

The window shows only stations which are calling CQ and then show their activities.

Stations in grey are the stations which were received in previous period.

The operator can double-click the station and QLog will tune the station with WSJTX interface (must be enabled WSJTX `File` → `Settings` → `Reporting` → `Accept UDP Requests`). 

The receiving of ADIF formatted log messages is also supported. For some applications, this type of logging needs to be turned on explicitly in the applications (JTDX etc.)

Each column can be moved by the operator to the order based on preferences. This column layout is saved for future use. Operator only needs to drag the column and move it to the desired position. Columns are sorted according to the user's preference. The default setting is to sort by time. 

Color meaning is the same as it is described in [[Main Window]].

Based on information from [pota.app](https://pota.app/#/), QLog can add details about [POTA](https://parksontheair.com/index.html). If a spot is not reported as a POTA spot via WSJTX but is listed as POTA spot on pota.app, QLog will add POTA information to the received **Message** field and mark it with `[+]`. The POTA information is added only in case of CQ-message.

| Context Menu Field | Description                       |
| ------------------ | --------------------------------- |
| Filter             | CQ Spot Filtering                 |
| Column Visibility  | Logbook column visibility setting |

