In general, the Online or Offline map show the path to the station, which is entered in the `New QSO` window.

The user can choose from two possible maps

1. Online - uses maps based on [OpenStreetMap](https://www.openstreetmap.org) data and requires an internet connection. QLog can fall back to a simpler map when the vector map is unavailable.

2. Offline - no internet connection is required.

   The Offline map can be zoomed with the mouse wheel and panned by dragging. The zoom level and map position are remembered between QLog sessions.

   When a valid QSO path is displayed, the map automatically adjusts the zoom and position to show the complete great-circle path. If the station and QSO locations span more than 180 degrees of longitude, the complete world map is shown to avoid splitting the path across the map boundary.

   Changing the active Station Profile keeps the current zoom level and recenters the map on the new station location.

   <img src="https://foldynl.github.io/QLog/screens/onlinemap.png" width="40%" height="40%">

   <img src="https://foldynl.github.io/QLog/screens/offlinemap.png" width="40%" height="40%">

Both maps display signal path between My Location and DX Location. 

Online map shows additional layers:

- **Aurora** - shows the probability of aurora, from low in blue through green and yellow to high in red.

- **Beam** - Shows the antenna beam while the rotator is connected. The orange dashed lines represent the actual rotator azimuth. Their angle is taken from `Azimuth Beam Width` in the active Antenna Profile.

    Without an active QSO path, the beam covers the full currently visible map. When a purple path to a QSO is displayed, the beam length is limited to the distance of that QSO.

    The blue antenna symbol represents the requested azimuth and can be dragged directly to a target location. The resulting great-circle bearing is sent to the rotator. Requests made from the Rotator widget also update the blue symbol, while the orange lines continue to show the actual rotator position.

    The selected target remains at its original geographic position while it is visible. If map movement or zoom places it outside the viewport but its direction still crosses the visible map, the symbol temporarily moves to the nearest visible point on the same bearing. It returns to the original location when that location becomes visible again.

    Right-clicking the map opens an antenna targeting menu:

    - **Target Antenna Here** - moves the blue target to the selected map location and starts rotating the antenna.
    - **QSO Short Path** - when a purple QSO path is available, points the antenna toward the QSO using the short-path bearing.
    - **QSO Long Path** - points the antenna toward the same QSO using the opposite initial bearing. The blue symbol is displayed in the outgoing long-path direction.
    - **Stop Antenna** - stops an ongoing rotation at the currently reported antenna azimuth.

    The antenna actions are enabled only when an antenna path is available from a connected rotator and a valid station locator. The QSO actions are shown only while a purple QSO path is displayed.

- **Chat** - shows the stations in the selected ON4KST chat room. Double-click a callsign to select it for the chat.

- **Grid** - Shows Maidenhead grid lines and labels.

- **Grid Status** - colors worked and confirmed Maidenhead squares. It is off by default, and QLog remembers your choice. You can use it with or without the **Grid** layer.

    - **Yellow** - You worked a station in the square, and none of the contacts is confirmed.
    - **Green** - At least one contact in the square is confirmed.

    In **New QSO**, set **Propagation Mode** to **SAT** to see grids worked or confirmed via satellite across all bands. With any other setting, Grid Status shows grids from non-satellite contacts on the current receive band.

    Grid Status counts contacts logged from the same DXCC entity as your active Station Profile and skips SWL reports. A contact with locator `JO70ML` counts toward `JO70`. If the QSO has a valid **VUCC Grids** list, QLog counts the squares in that list.

    Grid Status uses the DXCC confirmation sources selected under **Settings → Sync & QSL → Others**.

- **Gray-Line** - shades the night side of the Earth and shows the civil, nautical and astronomical twilight boundaries.

- **Heard Me** - This option shows where the operator's transmitted signal has been heard. Reception reports from [PSK Reporter](https://www.mqtt.pskreporter.info/) and [RBN](https://www.reversebeacon.net/) (Reverse Beacon Network) are currently supported. The option is disabled by default.

    When the layer is enabled, QLog monitors reception reports in which the `Station Callsign` from the active Station Profile appears as the transmitting callsign. This value is
    referred to as `My Callsign` in QLog. If the Station Callsign is empty, QLog does not connect to either Heard Me service.

    Network connections are controlled by the Heard Me layer:

    - QLog connects to PSK Reporter while the layer is enabled and a Station Callsign is available.
    - QLog additionally connects to RBN when the current mode is `CW` or `RTTY`. RBN remains disconnected in other modes to avoid receiving and processing its high-volume spot stream.
    - Disabling the layer disconnects both services and clears all currently received Heard Me spots.

    The displayed source depends on the current operating mode:

    - `CW`: CW spots from RBN
    - `RTTY`: RTTY spots from RBN
    - Other modes: spots from PSK Reporter

    Only spots matching the currently tuned band are displayed. A report must also contain a valid frequency and location before it can be placed on the map.

    Each circle represents a receiving station or RBN skimmer that reported hearing the operator's Station Callsign. The circles have no permanent callsign labels, distinguishing them from the markers displayed by the **WSJTX - CQ** layer. Clicking a circle displays the reporting station's callsign and reported value.

    QLog keeps one circle for each reporting station, band, and reporting source or mode. A new report from the same station updates the existing circle and restarts its expiration timers.

    If no new report is received from the same station, the circle gradually expires:

    - PSK Reporter: opacity is reduced by 50% after 30 minutes; the spot is removed after 45 minutes.
    - RBN: opacity is reduced by 50% after 5 minutes; the spot is removed after 10 minutes.

    A circle with an additional ring (halo) indicates that the reported value exceeds the following threshold:

    - PSK Reporter: `SNR > -15 dB`
    - RBN: `SNR > 15 dB`

- **IBP** - shows the beacons scheduled to transmit now (yellow) and next (green) on the current band. Red means the beacon is off. QLog checks the [International Beacon Project](https://www.ncdxf.org/beacon/) status at startup and every hour, and uses its built-in status if the download fails. The beacon frequencies are 14.100, 18.110, 21.150, 24.930 and 28.200 MHz. Double-click a beacon to tune to its frequency in CW.

- **MUF** - shows the Maximum Usable Frequency. It is the highest frequency that is expected to bounce off of the ionosphere on a path 3000km long. The data displays MUF with a maximum age of 45 minutes. If no current information is available, the point is not displayed.

- **WSJTX - CQ** - shows CQ spots from the WSJTX widget that pass its filters and have a valid locator. The label background shows the log status, and a ring marks reports above −15 dB. Double-click a spot to tune to that callsign in WSJT-X.

    Each marker begins to fade after 30 seconds, fades further at 45 seconds and disappears after one minute.

QLog uses its interface language for map labels where translated place names are available.
