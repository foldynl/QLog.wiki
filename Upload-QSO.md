<img src="https://foldynl.github.io/QLog/screens/uploadqso.png" width="40%" height="40%">

The **Upload QSOs** function uploads selected QSOs to the chosen online services. QLog uploads all QSOs for selected callsign and locator or for selected Station profile that have not yet been uploaded and all QSOs that have been modified since the last upload (exclude eQSL and LoTW).

If the selected service requires additional configuration QLog will display additional settings directly in the dialog.

After a successful upload, the status of each QSO is updated accordingly to reflect that it has been uploaded.

It is also possible to send QSOs that are currently marked as "do not send" or "ignore". By selecting `Included QSO with Sent Status` = `No`/`Ignore`, these QSOs will be sent. Under normal circumstances, there is no need to use this option, but some log applications, including earlier versions of QLog (up to v0.19), may have mistakenly marked the Sent status.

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

**Settings**: `File` → `Setting`→ `Sync & QSL`→ `eQSL`

**Uploaded ADIF Fields**

| Field Name   | Field Name | Field Name      | Field Name |
| ------------ | ---------- | --------------- | ---------- |
| `start_time` | `submode`  | `sat_name`      | `qslmsg`   |
| `callsign`   | `sat_mode` | `my_cnty`       | `comment`  |
| `mode`       | `rst_sent` | `my_gridsquare` |            |
| `freq`       | `band`     | `prop_mode`     |            |

## LoTW

**Settings**: `File` → `Setting`→ `Sync & QSL`→ `LoTW`

For successful uploading to LoTW it is necessary to have the [TQSL](http://www.arrl.org/tqsl-download) utility installed and define a correct path in `File` → `Setting`→ `Sync & QSL`→ `TQSL Path` (the utility is executed by QLog during the upload process).

**Uploaded ADIF Fields:**

| Field Name | Field Name   | Field Name         | Field Name |
| ---------- | ------------ | ------------------ | ---------- |
| `callsign` | `submode`    | `my_vucc_grids`    | `rst_sent` |
| `freq`     | `start_time` | `operator`         | `rst_rcvd` |
| `band`     | `prop_mode`  | `my_state`         | `my_cnty`  |
| `freq_rx`  | `sat_name`   | `station_callsign` | `mode`     |

## QRZ.com

**Settings**: `File` → `Setting`→ `Sync & QSL`→ `QRZ.com`

In the service settings, it is possible to define multiple API keys for each callsign. These API keys are automatically selected based on the **station callsign** first. If the station callsign is not available in the QSO record, QLog then tries to use the **operator callsign**. If neither callsign is present or matched, the **default API key** is used.

This mechanism allows users to manage multiple callsigns (such as personal, portable, or club callsigns) and ensures that the correct credentials are applied during upload.

**Uploaded ADIF Fields:**

Full export - [QRZ lossless ADIF](https://www.qrz.com/docs/logbook30/lossless-adif) policy

## Clublog

**Settings**: `File` → `Setting`→ `Sync & QSL`→ `Clublog`

**The current My Callsign value is used as the upload callsign to Clublog**. 

Real-time upload can be enabled in `Settings` → `Sync & QSL` →`Clublog`. The current station callsign is used as the upload callsign. Real-Time upload currently support `Add`, `Update` and `Delete` QSOs with following limitations:

* Operation `Add` - no limitation, every added QSO is sent to Clublog if QLog is online and has a connection to Clublog;
* Operation batch `Update` - it does not send updated QSOs to Clublog due to Clublog Interface restrictions;
* Operation single `Update` (edited via QSO Detail dialog) - no limitation, updated QSO is sent to Clublog if QLog has a connection to Clublog;
* Operation `Delete` - The delete operation is synchronised with Clublog only if the number of deleted records does not exceed 5. If there are more records to be deleted, then due to Clublog restrictions, this request is not sent to clublog, but is executed in QLog. 

Keep in mind that real-time upload is not 100% reliable due to various restrictions from the Clublog site. Therefore, Clublog itself recommends uploading all QSOs to Clublog one at a time. For this purpose, use the `Clear Clublog and reupload QSOs` option. This option deletes all QSOs in the Clublog log and based on the filter, it uploads all QSOs regardless of their status.

It is also possible to upload QSOs that are currently marked as "do not upload". In this case, by selecting "Included QSO with Upload Status" = No, these QSOs will be uploaded. Under normal circumstances, there is no need to use this option, but some log applications (and QLog up to version v0.19) mistakenly set Upload status.

**Uploaded ADIF Fields:**

| Field Name   | Field Name       | Field Name      | Field Name   |
| ------------ | ---------------- | --------------- | ------------ |
| `start_time` | `band_rx`        | `lotw_qsl_rcvd` | `gridsquare` |
| `qsl_rdate`  | `freq`           | `qsl_sent`      | `vucc_grids` |
| `qsl_sdate`  | `qsl_rcvd`       | `dxcc`          | `sat_name`   |
| `callsign`   | `credit_granted` | `rst_sent`      |              |
| `operator`   | `prop_mode`      | `rst_rcvd`      |              |
| `mode`       | `band`           | `notes`         |              |

## HRDLog

**Settings**: `File` → `Setting`→ `Sync & QSL`→ `HRDLog`

Additionally, QLog supports sending an On-Air message to HRDLog. To  enable this feature, navigate to `File`→ `Settings`→ `Sync & QSL`→ `HRDLog`.  QLog will then send the message if the feature is enabled and  Rig  is connected. By default, On-Air notifications are turned off.

**Uploaded ADIF Fields:**

| Field Name   | Field Name | Field Name      | Field Name      |
| ------------ | ---------- | --------------- | --------------- |
| `start_time` | `rst_sent` | `eqsl_qsl_rcvd` | `lotw_qslrdate` |
| `freq`       | `qsl_sent` | `eqsl_qslsdate` | `lotw_qsl_sent` |
| `band`       | `qsl_rcvd` | `eqsl_qsl_sent` | `lotw_qslsdate` |
| `callsign`   | `qsl_via`  | `lotw_qsl_rcvd` | `gridsquare`    |
| `mode`       | `distance` | `dxcc`          | `operator`      |
| `submode`    | `comment`  | `sat_mode`      | `sat_name`      |
| `rst_rcvd`   | `qslmsg`   | `prop_mode`     |                 |

## Cloudlog/Wavelog

**Settings**: `File` → `Setting`→ `Sync & QSL`→ `Wavelog`

Cloudlog/Wavelog server of version 2.x or higher is required.

**Uploaded ADIF Fields:**

Full export