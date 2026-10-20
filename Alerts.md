An operator can define rules that will trigger an alert in QLog. The rules can be added/updated via clicking on the bell (right bottom corner of the Main Window ) and selecting `Edit Rules`. 

<img src="https://foldynl.github.io/QLog/screens/alertdetail.png" width="40%" height="40%">

The alerts are

1. shown in the Alert Window; Callsign order is given by this approach. If the Callsign does not exist in the list then it is added to the  first position. If it already exists, only the "Updated" count is  updated (its position is not changed). The sorting in the window can be chosen by the user. Double-clicking will tune the DX frequency as requested. The specific tune process depends on the information source. When using a DX Cluster as the source, only the frequency and Callsign are used. When using WSJTX, tune is made within the WSJTX application.

   <img src="https://foldynl.github.io/QLog/screens/alerts_main.png" width="40%" height="40%">

2. sent as the Spot Alert Notification message (see [[Notifications]] for more details).

3. shown as native operating system notifications when **Notification Popup** is enabled for the rule.

**Notification Popup**

- **Enable** - shows a native OS notification when the rule matches.
- **Sound** - requests the OS notification sound when checked, or a silent notification when unchecked. QLog does not offer a custom sound. The OS controls the sound, volume, and Do Not Disturb.
- **Test** - sends a test notification using the current Sound setting.
- **Notification Dedup** - sets the time in minutes before the same rule can notify again for the same callsign, band, and mode. A spot on another band or mode can notify immediately. The default is 5 minutes. This only limits OS notifications; matching spots still appear in the Alert Window.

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
- **DXCC has not been confirmed** - matches a DXCC entity you have not confirmed for those options. Confirmation sources are selected in Settings.
- **Band / mode**  - checks all bands and modes, the spot's band, the spot's mode, or the spot's band and mode.

For a custom selection, choose **Selected DXCC statuses...**. The **Custom Log Status Condition** dialog lets you select:

- **New Entity** - DXCC entity not worked yet.
- **New Band** - DXCC entity not worked on the spot's band.
- **New Mode** - DXCC entity not worked in the spot's mode.
- **New Slot** - DXCC entity not worked on the spot's band and mode combination.
- **Worked** - worked, but not confirmed for that band and mode.
- **Confirmed** - confirmed for that band and mode.

A spot matches if it has any selected status. Use **OK** to apply the selection or **Cancel** to keep the previous settings. Use **Edit...** to change a custom selection, or choose a standard condition to return to the band and mode options.
