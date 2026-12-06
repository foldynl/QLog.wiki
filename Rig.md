The `Rig` widget controls the connected radio. It can change the frequency, band, mode, and rig profile.

![Screenshot](https://foldynl.github.io/QLog/screens/rig.png)

QLog remembers the last used frequency for each band. Selecting a band in the widget tunes to that frequency, or to the start of the band the first time.

When the connected rig reports split operation, the widget shows the transmit frequency in orange next to the receive frequency. The **Disable Split** control asks the rig to return to simplex.

Scroll the mouse wheel over a digit in the frequency display to adjust the frequency by that digit's place value (for example, 1 kHz or 10 Hz per scroll step). When the pointer is over the frequency display but outside the digits, the default step is 10 Hz.

The Rig widget can also show small frequency labels next to the mode information:

- **Bandmap Guide label** - when Bandmap Guide is enabled and the current frequency is inside a guide range with a label, QLog shows that label. If the frequency is outside all valid guide ranges, QLog shows `OUT`.
- **IBP** - shown within 1 kHz of an International Beacon Project frequency.
- **SOS** - shown when the current frequency is on an emergency frequency.

Move the mouse over a label to see the frequency or range details.
