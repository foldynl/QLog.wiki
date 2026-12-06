Use the `CW Console` to send typed text or saved messages and adjust the sending speed.

<img src="https://raw.githubusercontent.com/foldynl/foldynl.github.io/master/QLog/screens/cwconsole.gif" width="40%" height="40%">

The console shows the text QLog sent to the keyer. A second pane shows characters echoed by a compatible keyer, such as a WinKey. The keyer profile and the shortcut profile can be selected separately. Define both under `Settings` → `Equipment` → `CW Keyers`.

In **Word** mode, a space sends the word you just typed. In **Whole** mode, Enter sends the text in the entry field. A saved message always goes to the keyer as a whole.

**Limitations** 

* the capacity for sending CW is limited by the buffer space, which varies depending on the keyer type and the model of your rig. Pasting excessively long text could overflow the CW keyer buffer,  particularly observed with Morse Over Cat (Hamlib), especially when text length varies greatly based on rig type. This may lead to message  truncation. Hence, when using Hamlib, it's advisable to avoid sending  lengthy texts or consecutive strings of many words. 
* When sending text via the Morse Over CAT interface to FLRig, the text and macros must not contain the `[` or `]` characters, as these are used by FLRig to control PTT (Push-To-Talk). QLog manages PTT control automatically, so users should not include these characters manually. Their presence could interfere with proper transmission.

The `F1`–`F7` buttons can send a saved message once or repeat it. To set the interval, send the message once and then hold `Shift` while using the same button or shortcut again. The time between the two presses becomes the repeat interval. The bar on the button shows the time until the next send. The same button stops the repeat. Changing the callsign or clearing **New QSO** (by default with `Esc`) also stops it. Use `Shift` plus the shortcut again to resume with the saved interval.

For some selected keyers (e.g., WinkeyV2), the hardware buttons are mapped to the classic `F1`–`Fx` keys, depending on the number of hardware buttons and the support provided by the keyer’s firmware.

In addition, there are shortcuts for quickly switching shortcut profiles and adjusting the CW speed. A detailed description can be found in the [[Shortcuts]] section.

The `Halt` button cancels repeating messages and stops sending when the connected keyer interface supports it.

The `Clear` button clears both (send/echoed) consoles.

Use `Equipment` → `Connect CW Keyer` to connect a keyer manually. To connect it automatically with a radio, set `Assigned CW Keyer` in the rig profile under `Settings` → `Equipment` → `Rigs`.

QLog displays the speed reported by a keyer that supports speed reporting. For Morse over CAT, the rig must support speed reporting and `CW Keyer Speed` must be enabled in the rig profile.

With a separate keyer and a radio that supports setting CW speed, `CW Speed Sync` passes the console's speed to the radio's built-in keyer. Enable it in the rig profile under `Settings` → `Equipment` → `Rigs`.
