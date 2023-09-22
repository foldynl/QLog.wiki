There are two options to show QSO detail:

1) Main Window - Callsign tooltip - it provides a limited set of information
2) QSO Detail Dialog - it provides an extended set of information

## Callsign Tooltip

QSO fast detail can be invoked as a callsign tooltip (placing a mouse cursor over the callsign text).

<img src="https://raw.githubusercontent.com/foldynl/foldynl.github.io/master/QLog/screens/callsigntooltip.gif" width="70%" height="70%">

## QSO Detail Dialog

QSO Detail / Edit dialog can be invoked by double-clicking on QSO record.

<img src="https://foldynl.github.io/QLog/screens/qsodetailraw.png" width="70%" height="70%">

The dialog has two modes:

- **Display Mode** - operator can only browse QSO fields.

- **Edit Mode** - when an operator can modify QSO fields.

### Display Mode

An operator can only browse QSO fields in the Display mode. All fields are read-only, no changes are possible except adding paper QSL cards via QSL Manager and showing eQSL QSL Images.

### Edit Mode

<img src="https://foldynl.github.io/QLog/screens/qsodetail.png" width="70%" height="70%">

The dialog can be used for editing the QSO fields when `Edit` button is pressed. There are a few things to keep in mind when Edit mode is active

1) Operator can modify all displayed fields.
2) Dialog automatically validate QSO fields. If an entered value is invalid (ex. DX callsign and country do not match), the invalid field is highlighted yellow and tooltip of the field reports what is wrong. But it does not mean that the invalid values cannot be store. If an operator agrees the invalid values as correct (a warning is displayed when `Save` button is pressed), then invalid values will be saved.
3) Selected fields (Name, QTH, Locator, IOTA etc.) can be auto-completed by pressing `Lookup` from external callbooks (at least one callbook must be active in `Settings` → `Callbook` ).
3) All changes are highlighted when field is edited. The fields value can be returned to the original value by pressing `Esc` in the Edit Box. If it is necessary to delete all changes, it is possible to use `Reset`.
3) Time (and also Frequency) is a field that must be edited as a whole (Time On and Off and RX/TX Frequency). In this case, there is a button ![](https://foldynl.github.io/QLog/screens/connect.svg) that allows you to freeze the difference between the two fields. When editing one field, the second field is also edited but the value difference remains unchanged. If the operator does not want to keep this difference in values, it is possible to turn this off ![](https://foldynl.github.io/QLog/screens/disconnect.svg).
3) Edited fields are save by pressing `Save` or `OK` buttons.

### QSL Management

In the QSL tab, the operator can change or view paper QSL cards, Lotw QSL confirmation or eQSL confirmation and e-cards images.

<img src="https://foldynl.github.io/QLog/screens/qsodetailqsl.png" width="70%" height="70%">

#### Paper QSL Workflow

If an operator has a scanned QSL card, it is possible to import the  image file into QLog by pressing the `Manage QSL Card` button. QLog will then copy the source file from the source folder to its own folder,  which is defined in `Settings` → `Sync & QSL` → `Paper QSL`. If the  QSL file is imported, it is possible to view the file by pressing the  `Open` button or delete it by pressing `Remove`. QLog uses the default  viewer for a given file depending on the file extension and OS settings.

#### LoTW QSL Workflow

An operator can only see whether the LoTW Confirmation was already received and state of Sending process.

#### eQSL Workflow

Similar to how an operator can view Paper QSL cards,  operator can also view eQSL cards in QLog. To do this, simply click the `Show QSL Card` button.

When you click this button, QLog will check if the corresponding image file for the QSL card is already saved in the designated QSL card folder, which is defined in `Settings` → `Sync & QSL` → `eQSL` → `Save QSLs to`. If the file is already in the folder, QLog will show the image using a default image viewer.

If the file isn't in the folder, QLog will download the image from the eQSL server, save it to the folder, and then open it via a default image viewer.
