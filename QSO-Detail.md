There are two options to show QSO detail:

1) Main Window - Callsign tooltip - it provides a limited set of information
2) QSO Detail Dialog - it provides an extended set of information

## Callsign Tooltip

QSO fast detail can be invoked as a callsign tooltip (placing a mouse cursor over the callsign text).

<img src="https://raw.githubusercontent.com/foldynl/foldynl.github.io/master/QLog/screens/callsigntooltip.gif" width="70%" height="70%">

## QSO Detail Dialog

Double-click the callsign in the logbook to open QSO Detail.

<img src="https://foldynl.github.io/QLog/screens/qsodetailraw.png" width="70%" height="70%">

The dialog has two modes:

- **Display Mode** - operator can only browse QSO fields.

- **Edit Mode** - when an operator can modify QSO fields.

### Display Mode

The QSO fields are read-only. In the QSL tab you can still manage paper QSL images and open received eQSL cards.

### Edit Mode

<img src="https://foldynl.github.io/QLog/screens/qsodetail.png" width="70%" height="70%">

Select `Edit` to make changes. QLog highlights fields that need attention, such as a callsign and country that do not match. Hold the mouse over the field label for details. If these warnings are expected for your contact, you can confirm that you want to save anyway.

1) `Lookup` fills selected fields, such as Name or Locator, from a callbook enabled under `Settings` → `Callbook`.
2) Use the link icon ![](https://foldynl.github.io/QLog/screens/connect.svg) to move both times together and keep the contact duration, or to move both frequencies together and keep their offset. Unlink the pair to edit the values independently.
3) Use `Esc` in a field to restore its original value, or `Reset` to discard all edits. Use `Save` to save the changes, or `OK` to finish and confirm whether to save them.

### QSL Management

In the QSL tab, the operator can change or view paper QSL cards, Lotw QSL confirmation or eQSL confirmation and e-cards images.

<img src="https://foldynl.github.io/QLog/screens/qsodetailqsl.png" width="70%" height="70%">

#### Paper QSL Workflow

If an operator has a scanned QSL card, they can import the image file  into QLog by pressing the `Manage QSL Card` button. QLog then imports  the file into its database. Once the QSL file is imported, users can view it by pressing the `Open` button or delete it by pressing  `Remove`. QLog uses the default  viewer for a given file depending on the file extension and OS settings.

#### LoTW QSL Workflow

An operator can only see whether the LoTW Confirmation was already received and state of Sending process.

#### eQSL Workflow

Similar to how an operator can view Paper QSL cards,  operator can also view eQSL cards in QLog. To do this, simply click the `Show QSL Card` button.

When you click this button, QLog checks if the corresponding image file for the QSL card is already saved in the database. If the file is already in the database, QLog displays the image using a default image viewer.

If the file isn't in the database, QLog downloads the image from the eQSL server, imports it into its own database, and then opens it via a default image viewer.
