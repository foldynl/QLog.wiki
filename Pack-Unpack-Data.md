**Pack Data & Settings** and **Unpack Data & Settings** transfer your QLog database to another computer, including QSOs, stored QSL cards, settings saved in the database and supported service credentials. You can use them to move between operating systems.

## Pack Data & Settings

`File` → `Pack Data & Settings`

<img src="https://foldynl.github.io/QLog/screens/pack_password_dialog.png" width="40%" height="40%">

QLog compresses the database into a `.dbe` file and uses the password you choose to encrypt the service credentials inside it. Keep the password with your backup records. QLog checks it before loading a file that contains encrypted credentials. The rest of the database, including the QSOs, is readable without decryption.

- **Random** generates a password for the file.
- **Delete passwords from Credential Store after export** removes supported credentials from this QLog installation after the export succeeds.

The file includes passwords for saved [[DX Cluster]] servers and other supported services. After unpacking on another machine, review any settings stored locally on that machine.

## Unpack Data & Settings

`File` → `Unpack Data & Settings`

<img src="https://foldynl.github.io/QLog/screens/unpack_dialog.png" width="40%" height="40%">

> **Warning**
>
> Unpacking replaces the current database and restores the packaged service credentials. Pack your current data first if you need to keep it. Use `Logbook` → `Import` if you want to add QSOs from an ADIF file to the existing logbook.

Select the `.dbe` file and check the validation message. If the file contains encrypted credentials, enter the password used when it was packed. **Load & Restart** prepares the import. QLog loads the database and restores credentials as it starts again.

If loading fails before the new database is in use, QLog can offer to retry or cancel the import and start with the previous logbook. If the database has already been loaded but password recovery needs attention, you can retry, continue logging and decide at the next startup, or stop password recovery and enter missing credentials yourself.

### Cross-Platform Import

QLog warns if the `.dbe` file was created on a different platform, such as Windows or the Linux Flatpak.

<img src="https://foldynl.github.io/QLog/screens/platform_settings_dialog.png" width="40%" height="40%">

If the file contains platform-specific settings, QLog also offers to review them. For example, a Windows serial port such as `COM3` may need to change to a Linux path such as `/dev/ttyUSB0`. You can also adjust these settings after import under `File` → `Settings`.
