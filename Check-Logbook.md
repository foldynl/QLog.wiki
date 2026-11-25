**Check Logbook** finds QSOs that need review and lets you correct their values in one window. This is useful, for example, after importing contacts. You can work one contact at a time or correct several together.

**Checking does not change your logbook. Changes are saved only when you confirm them.**

## Start here

1. Open `Logbook` → `Check Logbook`.
2. Click **Start Check**. QLog checks the whole logbook.
3. Look at the list on the left. An **issue** is something QLog asks you to check.

Each QSO appears once, even with several issues. A warning does not always mean the contact is wrong. If the list is empty, read the status message: a stopped or failed check may be incomplete. Otherwise, the enabled checks found no problems.

You can close this window while checking. Leave QLog running and open **Check Logbook** again later to see the progress or results.

<!-- Screenshot: Main dialog with one QSO selected. Highlight the QSO list, the issue explanation, Original value, New value and Save & Validate. -->

## Correct your first QSO

1. Click a QSO in the left list. Its callsign, date, band and mode help you identify the contact.
2. Read the explanation on the right. If the QSO has more issues, the arrows let you review them one at a time.
3. Look at **Original value**, then enter the correction under **New value**. An issue may affect several fields, such as the band and frequency; review them together. Typing here only prepares a change; nothing is saved yet.
4. Check the proposed values and click **Save & Validate**. This saves all your edits for this QSO and checks it again.

Resolved issues disappear. When the QSO has no remaining issues or unsaved changes, it leaves the list. You can then continue with another contact.

If you are unsure, leave the value unchanged and select another QSO. The issue remains for later review.

Review any repair suggestion before saving; you can adjust it. Some related values are read-only and updated automatically.

QSOs with unsaved changes are highlighted. You can switch contacts without losing your edits. **Discard** cancels the unsaved changes for the current QSO. Closing the window asks before discarding remaining edits. Saved changes stay in your logbook.

## Make the same correction to several QSOs

For example, two listed QSOs need their band changed to **20m**:

| QSO | Original band | New band |
| --- | --- | --- |
| First contact | 40m | 20m |
| Second contact | 30m | 20m |

**The original values can be different. The new value must be correct for every contact you select.**

1. Save or discard earlier edits first. Select the QSOs: hold **Ctrl** (**Command** on macOS) while clicking individual contacts. For a range, click the first, then hold **Shift** and click the last.
2. Make the correction in the QSO now shown on the right. Leave it unsaved for now.
3. Click that same QSO in the list with the **right mouse button**. Choose **Use these edits for selected QSOs**.
4. Review every row in the preview, including related changes. **Save** confirms the changes; **Cancel** returns without saving.

If QLog cannot apply the same edits to the whole selection, it explains why. Review those contacts individually.

<!-- Screenshot: Bulk change preview showing several QSOs with different current values and the same proposed new value. -->

### Save different corrections together

Edit several QSOs individually, leaving their changes unsaved. Select them, click the selection with the right mouse button, and choose **Save & Validate selected edits**. Review the preview and confirm. Each QSO keeps its own proposed values.

### Right-click menu

This menu appears for a selection of two or more QSOs. It shows only actions available for their unsaved changes.

| Context Menu Field | Description |
| ------------------ | ----------- |
| Use these edits for selected QSOs | Copy the current QSO's new values to all selected QSOs. |
| Save & Validate selected edits | Save each selected QSO's own corrections. |
| Discard selected edits | Cancel selected unsaved edits and deletion marks. Saved changes stay. |

## Other useful options

Use the search and filters above the list to find a callsign or show only errors or warnings. You can also change the list order.

**Rules** are the checks QLog runs. Open **Rules** to read their descriptions and turn checks on or off. Your choices are remembered; saving them starts a new check. Finish running operations and save or discard edits before changing rules.

For a possible duplicate, choose a related QSO on the right to compare the contacts. Differences are shown; other compared fields match. **No differences** means all compared fields match. You can mark an unwanted QSO for deletion and undo the mark before saving. At least one contact in the group must remain. QLog asks before permanent deletion. Review deletions separately from bulk corrections.

## If saving stops or the logbook changes

Large corrections are saved in small batches. If saving stops or fails, some batches may already be saved. Read the message for the saved and unsaved counts. Remaining changes stay available. **Discard does not undo batches already saved.**

If a QSO changes elsewhere, QLog refuses to overwrite it. Discard the rejected edit, save or discard other edits, then use **Check Again** to load fresh results. Do the same after a **Logbook changed** message.
