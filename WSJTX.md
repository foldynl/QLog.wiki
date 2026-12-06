The `WSJTX` window displays activity received from [WSJT-X](https://physics.princeton.edu/pulsar/k1jt/wsjtx.html).

<img src="https://foldynl.github.io/QLog/screens/wsjtx.png" width="50%" height="50%">

The window lists stations calling CQ and tracks their later messages in the **Activity** column.

**Interaction with WSJT-X**

Send WSJT-X's UDP messages to QLog's listening port under `Settings` → `Network` → `Wsjtx` (default `2237`). Double-clicking a station in QLog asks WSJT-X to reply to the CQ. Enable `File` → `Settings` → `Reporting` → `Accept UDP Requests` in WSJT-X to use this feature.

QLog also saves contacts logged in WSJT-X. If your application has a separate option to send ADIF log messages, enable it there.

**Multiple WSJT-X Instances**

QLog can receive data from several WSJT-X instances at the same time. Each instance must use a different instance ID and send UDP messages to QLog's configured port.

- Spots from each instance are kept separate, even when several instances receive the same callsign. **Frequency** shows the instance's dial frequency; hover over it to see the instance ID.
- Double-clicking a station sends the reply to the instance that received it.
- **New QSO** follows the instance that reports the selected DX station. If a rig is connected, frequency and mode still come from the rig.
- Changing dial frequency or mode clears only that instance's spots. Logging a QSO keeps spots for the same callsign on other bands.

**Activity Column**

**Activity** contains a small history graph.

- Each position represents a recent receive period, with the newest on the right.
- Bars have three heights based on SNR: taller bars mean a stronger signal. A short line means no message from that station was decoded in that period.
- Hover over the graph to see decode times in UTC and SNR values in dB.
- Each WSJT-X instance uses its own timing, so different modes can be shown together.

**Column Customization**

Each column can be reordered by dragging it to your preferred position. This layout is automatically saved for future sessions. Columns can be sorted according to your preference. By default, stations with the most recent activity appear first.

Color meaning is the same as it is described in [[Main Window]].

**POTA Integration**

When a CQ callsign matches a POTA spot near the dial frequency, QLog adds `[+] POTA` and the park reference to **Message**. The park information comes from [pota.app](https://pota.app/#/).

**WSJTX Color CQ Spot**

Enable `Color CQ Spots` under `Settings` → `Network` → `Wsjtx` to send QLog's callsign colors back to WSJT-X for CQ spots that pass the QLog filter. These colors show log status, such as a new DXCC entity or a new band.

| Context Menu Field | Description                       |
| ------------------ | --------------------------------- |
| Filter             | CQ Spot Filtering                 |
| Column Visibility  | Choose which columns the WSJTX window shows. |

