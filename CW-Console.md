The `CW Console` helps the operator during CW operation. Basic operations, such as sending a message via shortcut keys, changing the shortcut key profiles, displaying the echoed characters (if key type supports it) and changing the CW speed.

<img src="https://raw.githubusercontent.com/foldynl/foldynl.github.io/master/QLog/screens/cwconsole.gif" width="40%" height="40%">

The main window contains two sub-windows:

1) The window where **the sent CW text** is shown
2) The window where **the echoed CW text** is show. This window is active only in case when a connected keyer support "Echo" chars (currently only WinKey)

The operator can define CW Keyer profiles that can be switched via a combo box in the upper left corner. Next to this combo box is a combo box used to select currently used shortcuts profile. Both profiles can be defined via `Settings` → `Equipment` →`CW Keyers`.

In addition to shortcuts F1 to F7, shortcuts are also defined for quickly switching the shortcuts profiles and adjusting the CW speed. Detailed description in the section [[Shortcuts]].

Button `Halt` immediately stops CW sending (if it is supported by the connected keyer firmware or in case of Morse over CAT, HAMLib is 4.x and newer). 

Button `Clear` clears both (send/echoed) consoles.

Keyer can be connected/disconnected the same way as a common rig via main menu `Equipment` → `Connect CW Keyer` or you can associate a rig to selected keyer in `Settings` →`Rigs`. This means a selecting and autoconnect of the assigned keyer when rig is connected.

Current CW Speed is obtained from the keyer (if its firmware supports it). In case of Morse over CAT, the keyer speed is getting from the rig only in case when Rig's setting `CW Keyer Speed` is enabled and rig support the feature.

QLog can sync CW Speed with Rig. This synchronisation can be used if, for example, Winkey2 is connected to a Rig and the Rig (eg K3X) has a built-in keyer. Then operators can begin QSO via Winkey2 or QLog CW Console and finish it via  build-in keyer in the same CW Keyer speed. This option is not available, when CW Keyer is Morse over CAT or Rig does not support "Set CW Speed" function. The sync can be enabled via `Settings` →`Rig`→`CW Speed Sync`