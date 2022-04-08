QLog automatically exports the full log to the ADX file before each run. The ADX file is exported to directories:

* **Linux** - `$HOME/.local/share/hamradio/QLog`
* **Windows** - `C:/Users/<USER>/AppData/Roaming/hamradio/QLog`

Old backup files are delete automatically based on following rules:

* keep the minimum number of backup files. The minimum is set to 5.
* If a number of backup is greater than 5 then QLog removes files older 30 days but always protects a minimum number of backup file (5)

