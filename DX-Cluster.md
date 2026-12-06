The `DX Cluster` window displays spots from a cluster server. Use the predefined `hamqth.com:7300` server or enter another address in the form `username@hostname:port`. QLog uses the base callsign from your station profile if you leave out the username. After a successful connection, QLog remembers the server. It can also securely store passwords for servers that require them. Use **Connect on startup** in the DX Cluster menu to reconnect to the last server when QLog opens.

<img src="https://foldynl.github.io/QLog/screens/dxc.png" width="35%" height="35%">

The DX Cluster views that are supported are:

* **Spots** - shows DX spots

* **WCY**  - shows received WCY Messages

* **WWV** - shows received WWV messages

* **To All** - shows messages sent to the cluster's ALL group

* **Console** - shows the raw messages from the cluster

* **15-min Trend** - shows the number of DX Cluster spots between continents by band over the last 15 minutes. The arrows show how the counts changed since the previous update. QLog normally uses the continent of your station callsign, and you can choose another under **My Continent**. The trend uses an internet connection and is available even when disconnected from the cluster. Double-click a cell to tune to its band.

<img src="https://foldynl.github.io/QLog/screens/dxctrend.png" width="35%" height="35%">

The supported pre-defined commands that can be sent to DX Cluster servers are:

* **Spot QSO / Last QSO** - prepares a spot for the current QSO when its callsign is filled in, otherwise for the last saved QSO.
* **Show HF Stats** - shows HF statistics collected by server
* **Show VHF Stats** - shows VHF statistics collected by server
* **Show WCY** - shows WCY messages collected by server
* **Show WWV** - shows WWV messages collected by server

**Show HF Stats** and **Show VHF Stats** are available on DXSpider servers.

**Spot Comment Template**

See [Macros in Initial Setup](Initial-Setup#macros) for the full list of QSO macros, including `<COMMENT>` and `<MYNOTES>`.

- **Comment Template** in the command menu or DX Cluster menu sets an automatic spot comment. Use plain text and macros such as `<MODE>`, `<RST>`, or `<DXLOCATOR>`. Leave it empty for no automatic comment.
- **Test Macro** previews the comment using the current QSO, or the last saved QSO if no callsign is entered in **New QSO**. The test does not save or send anything.
- The prepared spot appears in the command field, where it can be edited before sending.
- Missing callsign or exact frequency is shown by a warning icon and tooltip. If a macro needs missing QSO data, the spot is prepared without the comment and a warning explains why.

Example: `<MODE> <RST> in <DXLOCATOR>` becomes `FT8 -10 in JO70AB` when the QSO mode is FT8, the sent report is -10, and the DX gridsquare is JO70AB.

For the common DX Cluster format, `<DXLOCATOR><PROP><MYLOCATOR>` becomes `JO70AB<ES>JN89EF` when the DX gridsquare is JO70AB, propagation mode is ES, and your gridsquare is JN89EF. `<PROP>` adds the angle brackets around the propagation mode.

## Reading Incoming Spots

Move the mouse over a spot to make its row bold. When the list is long enough to scroll, the spot under the mouse stays in the same place as new spots arrive. The alternating row backgrounds also stay steady, making the spot easier to read.

Move the mouse outside the table to return to the newest spots at the top. New spots are received normally while reading.

## Comment Takeover

Enable `Comment Takeover` in the DX Cluster menu to copy the spotter's comment into `New QSO` when you tune a DX Cluster or Bandmap spot. This also applies when you take the nearest spot from the Bandmap with the Whisperer shortcut (`Alt` + `Enter` by default). The option is off by default, and QLog remembers your choice.

The copied comment replaces any text already in the QSO comment field. If the spot has no comment, the field is cleared.

For a personal Bandmap note, choose `Save locally`, `Save to My Notes`, or `Save to Comment`. With `Save to Comment`, the note is added after any copied spotter comment. See [Bandmap spot notes](Band-Map#spot-notes).

Each column can be moved by the operator to the order based on preferences. This column layout is saved for future use so the operator only needs to drag the column and move it to the desired position.

Color meaning is the same as it is described in [Main Window](https://github.com/foldynl/QLog/wiki/Main-Window#callsign-colors).

When the spotter's comment has no POTA information, QLog can look up the station in the latest POTA.app spots. A matching park is shown in the **Comment** column as, for example, `[+] POTA CA-5166`. See [POTA Activations](POTA-Activations#logging-qsos).

| Context Menu Field | Description                                                  |
| ------------------ | ------------------------------------------------------------ |
| Filter             | Spot Filtering - Modes, Bands, Continent, Membership, Spotter etc. |
| Search             | Full-text search; If NewContact contains a callsign, that the callsign is pre-filled when the search is invoked. |
| Column Visibility  | Column visibility setting                                    |
| Clear              | Clear all Spots                                              |
| Keep Spots         | Spots are not deleted between disconnection and connection to DXC server |

