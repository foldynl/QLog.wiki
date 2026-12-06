QLog backs up QSOs at startup when at least seven days have passed since the last backup. Before upgrading an existing database, QLog makes a safety copy and uses it to create an ADX backup of the pre-upgrade logbook.

The automatic `.adx` backup contains QSOs in ADIF XML format. It preserves accented characters and can be imported into QLog or another logger that supports ADX. Use [[Pack-Unpack-Data]] to back up or migrate the logbook database, its settings and supported service credentials together. QLog stores service credentials in the operating system's secure store. Packing the database includes an encrypted copy of supported credentials.

## Backup settings

Under `File` → `Settings` → `Backup`, you can see the last successful backup and any error, and open the internal backup folder. QLog normally keeps the ten most recent internal ADX backups.

Enable **Keep an additional copy in another folder** to keep copies in a folder of your choice. **Copies to keep** controls how many ADX files QLog keeps there. The default is ten and changes take effect at the next startup.

## File locations

The internal backup files are stored alongside the `qlog.db` database. These are the usual locations.

* **Linux** - `$HOME/.local/share/hamradio/QLog`
* **Linux (Flatpak)** - `$HOME/.var/app/io.github.foldynl.QLog/data/hamradio/QLog`
* **Windows** - `C:/Users/<USER>/AppData/Local/hamradio/QLog`
* **macOS** - `$HOME/Library/Application Support/hamradio/QLog`

QLog stores some local settings outside the database.

* **Linux** - `$HOME/.config/hamradio/QLog.conf`
* **Linux (Flatpak)** - `$HOME/.var/app/io.github.foldynl.QLog/config/hamradio/QLog.conf`
* **Windows** - Windows Registry
* **macOS** - `$HOME/Library/Preferences/com.hamradio.qlog.plist`

