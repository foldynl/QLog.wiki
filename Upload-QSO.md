<img src="https://foldynl.github.io/QLog/screens/uploadqso.png" width="40%" height="40%">

Open **Upload QSOs** from `Service` → `Upload`. You can filter logbook contacts by your station callsign and locator, or by Station Profile. The dialog shows how many QSOs are queued for each selected service.

Each service has its own upload status. QLog includes queued contacts and previously uploaded contacts whose edits require another upload. Ordinary Wavelog uploads skip contacts marked **Modified**. Use **Reupload All** in the Wavelog section to include modified and previously uploaded contacts.

When several services are selected, HRDLog also receives QSOs queued for LoTW or eQSL so that it gets the updated sent fields. QRZ.com also receives QSOs queued for LoTW, eQSL, Club Log or HRDLog. QLog updates the status for each service after a successful upload.

To include QSOs whose service status is `No` (do not send) or `Ignore`, select the matching checkbox under `Include QSOs Status`.

## Monitoring

Monitoring helps keep track of QSOs waiting to be uploaded. **It does not upload QSOs automatically.** It uses the upload status saved in QLog and does not check the online logbooks.

### Set up monitoring

1. Open **Upload QSOs** and tick the services to watch, such as LoTW and Clublog.
2. Open the **Monitoring** menu and choose:

   - **Watch all QSOs without filter** to watch the whole logbook for the ticked services.
   - **Watch QSOs matching the selected filter** to watch only QSOs for the selected callsign and locator, or Station Profile. Select the filter in the dialog before choosing this option.

3. The choice is saved immediately and is remembered after restarting QLog. The dialog can be closed without starting an upload.

The **Monitoring** menu shows the saved services and filter. Changing the service checkboxes or filter in the dialog does not change monitoring until a watch option is chosen again. The new choice replaces the previous one.

### Read the upload indicators

When monitoring is on, **Uploads** appears in the bottom bar of the main window, with one indicator for each watched service:

- **Green dot**: no QSOs are waiting to be uploaded within the saved filter.
- **Orange dot**: some QSOs are waiting to be uploaded.
- **Grey circle**: QLog is updating the counts. Wait a moment.
- **Red cross**: QLog cannot show a reliable count. Hold the mouse over **Uploads** to read the reason. If the saved Station Profile no longer exists, select another filter and save the monitoring choice again.

Hold the mouse over **Uploads** to see the service names, QSO counts and saved filter. The counts update automatically as the logbook changes. For services that support it, the counts also include edited QSOs that need to be uploaded again.

Click **Uploads** to open the upload dialog. Check the services and filter, then click **Upload** to send the QSOs. After a successful upload, the counts update automatically.

To turn monitoring off, open **Monitoring** in the upload dialog and choose **Stop watching**. The **Uploads** indicators disappear.

## eQSL

**Settings**: `File` → `Settings` → `Sync & QSL` → `eQSL`

The upload dialog lets you choose the eQSL QTH profile and the text to use as the QSL message.

**Logbook fields included in the upload**

| Field Name   | Field Name | Field Name      | Field Name |
| ------------ | ---------- | --------------- | ---------- |
| `start_time` | `submode`  | `sat_name`      | `qslmsg`   |
| `callsign`   | `sat_mode` | `my_cnty`       | `comment`  |
| `mode`       | `rst_sent` | `my_gridsquare` |            |
| `freq`       | `band`     | `prop_mode`     |            |

## LoTW

**Settings**: `File` → `Settings` → `Sync & QSL` → `LoTW`

QLog uses TrustedQSL (TQSL) to sign and upload QSOs. Set the executable under `TQSL Path`. The Flatpak includes TQSL and uses its bundled executable. [TrustedQSL download](http://www.arrl.org/tqsl-download)

Select the **TQSL Station Location** that matches the QSOs being uploaded, or leave **Unspecified** to let TQSL choose. QLog warns if the selected location's callsign or grid does not match the upload filter.

**Logbook fields included in the upload**

| Field Name | Field Name   | Field Name         | Field Name |
| ---------- | ------------ | ------------------ | ---------- |
| `callsign` | `submode`    | `my_vucc_grids`    | `rst_sent` |
| `freq`     | `start_time` | `operator`         | `rst_rcvd` |
| `band`     | `prop_mode`  | `my_state`         | `my_cnty`  |
| `freq_rx`  | `sat_name`   | `station_callsign` | `mode`     |
| `band_rx`  |              |                    |            |

## QRZ.com

**Settings**: `File` → `Settings` → `Sync & QSL` → `QRZ.com`

You can set one API key per additional callsign. QLog looks up the key by the QSO's **station callsign**, using the **operator callsign** if the station callsign is empty. If no additional key matches, QLog uses the **default API key**.

This mechanism allows users to manage multiple callsigns (such as personal, portable, or club callsigns) and ensures that the correct credentials are applied during upload.

**Uploaded ADIF Fields:**

Full export - [QRZ lossless ADIF](https://www.qrz.com/docs/logbook30/lossless-adif) policy

## Clublog

**Settings**: `File` → `Settings` → `Sync & QSL` → `ClubLog`

For a manual upload, QLog uses the callsign chosen in the filter or the callsign of the selected Station Profile.

Enable **Immediately Upload** in the ClubLog settings to send new QSOs as you log them. Real-time upload uses the station callsign stored in each QSO, or the operator callsign if the station callsign is empty.

* In **QSO Detail**, changing the worked callsign, date or time, band, mode or upload callsign can replace the entry on Club Log. Ordinary edits wait for the next manual upload. Batch edits from the logbook also wait for a manual upload. Corrections saved in [[Check Logbook]] can update Club Log immediately.
* When deleting up to five QSOs from the logbook, QLog also attempts to remove the matching Club Log entries. For larger deletions, QLog asks whether to continue with the deletion in the local logbook only.

`Clear Clublog and reupload QSOs` clears the entire Club Log logbook for the selected callsign. QLog then uploads the QSOs allowed by the current filters and status options, including previously uploaded ones. QSOs outside that selection are lost from the online logbook.

**Logbook fields included in the upload**

| Field Name   | Field Name       | Field Name      | Field Name   |
| ------------ | ---------------- | --------------- | ------------ |
| `start_time` | `band_rx`        | `lotw_qsl_rcvd` | `gridsquare` |
| `qsl_rdate`  | `freq`           | `qsl_sent`      | `vucc_grids` |
| `qsl_sdate`  | `qsl_rcvd`       | `dxcc`          | `sat_name`   |
| `callsign`   | `credit_granted` | `rst_sent`      |              |
| `operator`   | `prop_mode`      | `rst_rcvd`      |              |
| `mode`       | `band`           | `notes`         |              |

## HRDLog

**Settings**: `File` → `Settings` → `Sync & QSL` → `HRDLog`

Enter the registered callsign and the **Upload Code** from HRDLog. **Send On-Air** is off by default. When enabled, QLog sends periodic On-Air messages while the rig is connected.

**Logbook fields included in the upload**

| Field Name   | Field Name | Field Name      | Field Name      |
| ------------ | ---------- | --------------- | --------------- |
| `start_time` | `rst_sent` | `eqsl_qsl_rcvd` | `lotw_qslrdate` |
| `freq`       | `qsl_sent` | `eqsl_qslsdate` | `lotw_qsl_sent` |
| `band`       | `qsl_rcvd` | `eqsl_qsl_sent` | `lotw_qslsdate` |
| `callsign`   | `qsl_via`  | `lotw_qsl_rcvd` | `gridsquare`    |
| `mode`       | `distance` | `dxcc`          | `operator`      |
| `submode`    | `comment`  | `sat_mode`      | `sat_name`      |
| `rst_rcvd`   | `qslmsg`   | `prop_mode`     |                 |
| `eqsl_qslrdate` |         |                 |                 |

## Cloudlog/Wavelog

**Settings**: `File` → `Settings` → `Sync & QSL` → `Wavelog`

Enter the server endpoint and API key. In the upload dialog, **Station Profile ID** identifies the destination station profile on the server.

**Uploaded ADIF Fields:**

Full export
