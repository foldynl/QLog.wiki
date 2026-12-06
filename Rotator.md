The `Rotator` widget controls the rotator and shows the antenna's heading.

<img src="https://foldynl.github.io/QLog/screens/rotator.png" width="30%" height="30%">

The fuchsia needle shows the short-path bearing to the station in **New QSO**. The orange needle shows the antenna's reported heading. The white needle shows the requested heading until the report is close to it. The needles retain a consistent line width when the map is zoomed.

Save up to four preset headings in a user-button profile under `Settings` → `Equipment` → `Rotators`. The QSO bearing button can aim the antenna along the short path or the long path.

With a rotator connected, click the map to aim the antenna in that direction, or enter an azimuth and use **Goto**. Drag the map to pan and use the mouse wheel to zoom. QLog remembers the zoom level and map position between sessions. Changing the station profile recenters the map on the station while preserving the zoom level.

While the antenna is turning, the azimuth field follows the position reported by the rotator. Pressing **Goto** again requests the heading shown in the field.

Set the azimuth offset and `Assigned Rotator` in the antenna profile under `Settings` → `Equipment` → `Antennas`. QLog applies the offset to both reported and requested headings. When the antenna profile becomes active, QLog selects and connects its assigned rotator. An activity's `Rotator Override` takes priority. With `Assigned Rotator` set to `None` and no activity override, activating the antenna leaves the current rotator and its connection as they are.
