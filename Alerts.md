An operator can define rules that will trigger an alert in QLog. The rules can be added/updated via clicking on the bell (right bottom corner of the Main Window ) and selecting `Edit Rules`. 

<img src="https://foldynl.github.io/QLog/screens/alertdetail.png" width="40%" height="40%">

Matching spots appear in the **Alerts** window. When another spot for the same callsign and mode group arrives within 5 kHz, QLog updates the existing row and increases its **Updated** count. The default sort puts the most frequently updated alerts first. You can sort by another column, clear selected alerts or let old alerts expire.

Double-click an alert to tune to its spot. QLog handles DX Cluster spots and passes WSJTX spots back to WSJT-X.

<img src="https://foldynl.github.io/QLog/screens/alerts_main.png" width="40%" height="40%">

QLog can also send a Spot Alert Notification message when configured. See [[Notifications]].

**Notification Popup**

Enable **Notification Popups** in the bell menu and **Notification Popup** for the rule to show alerts as desktop notifications.

- **Enable** - shows a native OS notification when the rule matches.
- **Sound** - requests the OS notification sound when checked, or a silent notification when unchecked. QLog does not offer a custom sound. The OS controls the sound, volume, and Do Not Disturb.
- **Test** - sends a test notification using the current Sound setting.
- **Notification Dedup** - sets how soon the same rule can show another popup for the same callsign, band and mode group. The default is 5 minutes. A spot on a different band or in a different mode group can show a popup immediately. Matching spots continue to appear in the Alerts window.

The rule can define matching parameters for these fields from **DX Station**:

| Field        | Comment                                                      |
| ------------ | ------------------------------------------------------------ |
| Rule Name    | The name of the rule                                         |
| Enabled      | If the rule should be active / inactive                      |
| Source       | From which source spots are evaluated.<br>Currently supported are: `DX Cluster`, `WSJTX` |
| DX Callsign  | Regular expression for matching DX Callsign. <br>The field implements Perl-compatible regular expressions<br>See more detail in [QRegularExpression](https://doc.qt.io/qt-5/qregularexpression.html). You can also use [Online RegExp Editor](https://regex101.com/) to validate your regular expression. |
| Country      | Specifies the DX callsign's country                          |
| Log Status   | Filters spots by DXCC status in the log (see below).          |
| Spot Comment | Regular expression for matching DX Comment. <br/>The field implements Perl-compatible regular expressions<br/>See more detail in [QRegularExpression](https://doc.qt.io/qt-5/qregularexpression.html). You can also use [Online RegExp Editor](https://regex101.com/) to validate your regular expression. |
| ITU          | ITU Zone - Empty field means inactive                        |
| CQZ          | CQ Zone - Empty field means inactive                         |
| IOTA         | IOTA Spot Detected                                           |
| SOTA         | SOTA Spot Detected                                           |
| POTA         | POTA Spot Detected                                           |
| WWFF         | WWFF Spot Detected                                           |
| Modes        | If the main checkbox is unchecked then mode information is not evaluated. |
| Bands        | If the main checkbox is unchecked then band information is not evaluated. |
| Continent    | If the main checkbox is unchecked then continent information is not evaluated. |
| Member       | If the main checkbox is unchecked then Club Membership information is not evaluated. |

The rule can also define matching parameters for **Spotter**:

| Field     | Comment                                                      |
| --------- | ------------------------------------------------------------ |
| Country   | Specifies the Spotter's country                              |
| Continent | If the main checkbox is unchecked then continent information is not evaluated. |

**Log Status**

Enable **Log Status** to filter by DXCC progress in your log. When disabled, log status is ignored.

- **DXCC has not been worked** - matches a DXCC entity you have not worked for the selected `Band / mode` options.
- **DXCC has not been confirmed** - matches a DXCC entity you have not confirmed for those options. Choose which confirmations count in **Settings → Sync & QSL → Others**.
- **Band / mode**  - checks all bands and modes, the spot's band, the spot's mode, or the spot's band and mode.

For a custom selection, choose **Selected DXCC statuses...**. The **Custom Log Status Condition** dialog lets you select:

- **New Entity** - DXCC entity not worked yet.
- **New Band** - DXCC entity not worked on the spot's band.
- **New Mode** - DXCC entity not worked in the spot's mode.
- **New Slot** - DXCC entity not worked on the spot's band and mode combination.
- **Worked** - worked, but not confirmed for that band and mode.
- **Confirmed** - confirmed for that band and mode.

A spot matches if it has any selected status. Use **OK** to apply the selection or **Cancel** to keep the previous settings. Use **Edit...** to change a custom selection, or choose a standard condition to return to the band and mode options.
