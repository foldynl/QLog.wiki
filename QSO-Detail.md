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

