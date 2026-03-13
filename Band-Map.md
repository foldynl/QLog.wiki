The `Bandmap` contains spots received from DX Cluster which reflects DX Cluster filter setting.

The frequency range is selected according to information from a rig or a frequency defined in the Frequency field (`New QSO`). The band view can be switched also via a context menu of the Bandmap.

Users can open multiple Bandmap windows, each displaying a specific band. This allows monitoring of different bands simultaneously, providing greater flexibility in tracking DX activity. Opened Bandmaps are automatically saved in the case of Classic Layout profile. Otherwise, the Bandmaps layout are saved when `Save Arragement` is called.

Users can also define a spot ageing period - the spots are removed from the Bandmap after a specified time.

The spot's colors depend on DXCC status (Worked, New Band, New Country - more details in [Main Window](https://github.com/foldynl/QLog/wiki/Main-Window#callsign-colors).) and the colors are recalculated after each QSO.

The blue bar next to each frequency indicates the selected operating  mode and its application within the designated amateur radio frequency  band. This feature provides operators with a quick visual reference.

<img src="https://foldynl.github.io/QLog/screens/bandmap.png" width="25%" height="25%">

If the operator clicks on the callsign then QLog "tunes" the frequency.

The callsign's tooltip contains Callsign, Frequency, Mode and DX Cluster comment - if a mouse position is on a callsign then the tooltip is shown.

QLog can add a mark to current Bandmap. Enter mark text into Callsign text field and press `CTRL`+`M`. Rig can be tuned by clicking on mark or callsign.

Currently tuned RX frequency is marked with a green triangle, the TX frequency is marked with a red triangle. 

## Emergency Frequencies

When the current band contains an internationally recognized emergency frequency, QLog marks it with a red horizontal line and a red **SOS** label. 

The following emergency frequencies are marked: 3.760 MHz,  7.110 MHz, 14.300 MHz, 18.160 MHz, 21.360 MHz, 145.550 MHz, 433.550 MHz

Emergency frequency markers can be enabled/disabled via the context menu (**Show Emergency Frequencies**).

| Context Menu Field | Description                                  |
| ------------------ | -------------------------------------------- |
| Show Band          | the displayed band can be changed            |
| Center RX          | the Bandmap  is centered on the RX frequency |
| Show Emergency Frequencies | Toggles the display of emergency frequency markers |
