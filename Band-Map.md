The `Bandmap` contains spots received from DX Cluster. It follows the DX Cluster filter setting.

The frequency range is selected according to information from a rig or a frequency defined in the Frequency field (`New QSO`). The band view can be switched also via a context menu of the Bandmap.

Users can open multiple Bandmap windows, each displaying a specific band. This allows monitoring of different bands at the same time. Opened Bandmaps are automatically saved in the Classic Layout profile. Otherwise, the Bandmap layout is saved when `Save Arrangement` is called.

Users can also define a spot ageing period. Spots are removed from the Bandmap after the specified time.

The spot's colors depend on DXCC status (Worked, New Band, New Country - more details in [Main Window](https://github.com/foldynl/QLog/wiki/Main-Window#callsign-colors).) and the colors are recalculated after each QSO.

The blue bar next to each frequency indicates the selected operating mode and its place in the amateur radio band. This gives the operator a quick visual reference.

<img src="https://foldynl.github.io/QLog/screens/bandmap.png" width="25%" height="25%">

If the operator clicks on a callsign, QLog tunes to the spot frequency.

Move the mouse over a callsign to see the spot details, including the spotter, frequency, mode, comment and any personal note. The callsign becomes bold and the line connecting it to its frequency becomes thicker. When a spot is within 1 kHz of the current receive frequency, the nearest one is shown in bold with a green line.

QLog can add a mark to the current Bandmap. Enter mark text into the Callsign field and press `CTRL`+`M`. The rig can be tuned by clicking on a mark or callsign.

The current RX frequency is marked with a green arrow and the TX frequency with a red arrow beside the frequency scale.

Hold the left mouse button and drag to move around the Bandmap. Dragging does not change the rig frequency. Click a callsign to tune to the spot.

Use `Ctrl` + mouse wheel or the zoom slider to zoom in or out. With `Center RX` enabled, the receive frequency stays in the center when zooming. Otherwise, the view stays centered on the frequency currently in the middle of the window.

## Spot Notes

Add a personal note to a spot as a reminder, such as “Try at 08:00” or “Too weak — try calling again in 10 minutes”. You can keep it in the Bandmap or carry it over to `New QSO` when you choose the spot.

Use the bookmark icon or `Add note` in the callsign's context menu to open the editor. `Ctrl` + `Shift` + `N` opens the note for the spot nearest the receive frequency in the main Bandmap. You can change this shortcut under `Settings` → `GUI` → `Shortcuts`.

The menu beside the Save button controls where the note goes.

- `Save locally` keeps the note in the Bandmap. This is the initial choice.
- `Save to My Notes` adds it to `My Notes` in `New QSO` after any notes copied from earlier QSOs.
- `Save to Comment` adds it to `Comment` in `New QSO`. If [Comment Takeover](DX-Cluster#comment-takeover) is enabled, the note follows the spotter's comment.

Save the note with the main part of the button or `Ctrl` + `Enter`. QLog remembers the chosen destination as the default for new notes in all Bandmap windows, even after a restart. Existing notes keep the destination saved with each note.

The bookmark stays visible on spots with notes. Hover over the spot to read the note and see its destination. You can use `Edit note` or `Remove note` from any Bandmap window showing that spot.

Clicking a spot or using the Whisperer shortcut (`Alt` + `Enter` by default) copies its note to `New QSO` if you chose a QSO field. That copy is saved when you log the QSO. Bandmap notes are temporary and disappear when their spot is removed or QLog closes.

Select `Focus on Notes` in the right-click menu to make spots with notes easier to find. Other spots appear fainter but can still be clicked. If there are no notes on the displayed band, all spots appear as usual.

## Bandmap Guide

The Bandmap Guide shows colored frequency ranges on the left side of the Bandmap. It can be used as a visual guide for mode or band plan areas. The default guide is `IARU Region 1`.

The guide can be selected in the Bandmap context menu or in `File` → `Settings` → `Bands`. A guide profile contains a name and one or more frequency ranges. Each range has:

- Start frequency
- End frequency
- Color
- Optional label

Guide profiles can be imported and exported as QLog Bandmap Guide files.

The Bandmap Guide is only a visual helper. It has no impact on the mode detection.

## IBP Frequencies

QLog can show **IBP** markers for the [International Beacon Project](https://www.ncdxf.org/beacon/) frequencies:

- 14.100 MHz
- 18.110 MHz
- 21.150 MHz
- 24.930 MHz
- 28.200 MHz

When the user clicks an **IBP** marker, QLog tunes the rig to that frequency and sets the mode to CW.

IBP markers can be enabled or disabled via the context menu (**Show IBP Frequencies**).

## Emergency Frequencies

When the current band contains an internationally recognized emergency frequency, QLog marks it with a red horizontal line and a red **SOS** label. 

The following emergency frequencies are marked: 3.760 MHz,  7.110 MHz, 14.300 MHz, 18.160 MHz, 21.360 MHz, 145.550 MHz, 433.550 MHz

When the user clicks an **SOS** marker, QLog tunes the rig to that frequency and sets the correct mode. USB and LSB emergency frequencies are set as SSB with the correct submode.

Emergency frequency markers can be enabled/disabled via the context menu (**Show Emergency Frequencies**).

| Context Menu Field | Description |
| ------------------ | ----------- |
| Show Band | Changes the displayed band. The current band is checked. |
| Center RX | Keeps the Bandmap centered on the RX frequency. |
| Focus on Notes | Makes spots with notes stand out by showing other spots more faintly. |
| Show Emergency Frequencies | Shows or hides emergency frequency **SOS** markers. |
| Show IBP Frequencies | Shows or hides International Beacon Project **IBP** markers. |
| Show Guide | Selects a Bandmap Guide profile or turns the guide off. |
| Edit Guide... | Opens the Bandmap Guide editor. |
