By default, QLog prints only a limited set of messages to the terminal's standard error stream.

QLog implements debug logging via [QLoggingCategory](https://doc.qt.io/qt-5/qloggingcategory.html). If a user encounters an issue and requires more verbose output, the verbosity can be set via OS's environment variable `QT_LOGGING_RULES`. 

For example, to enable very verbose output:

## **Linux**

`QT_LOGGING_RULES=*.debug=true ./qlog`

To debug only the ADIF formatter, use:

`QT_LOGGING_RULES=qlog.logformat.adiformat.*.debug=true ./qlog`

## **MacOS**

To set the environment flag, use the `export` command in a terminal window, for example:

`export QT_LOGGING_RULES=*.debug=true`

The QLog application must then be launched from the terminal. If QLog is located in the Applications folder, a command such as the following can be used:

`/Applications/qlog.app/Contents/MacOS/qlog`

## **Windows**

1. run `cmd`
2. `cd c:\Program Files\QLog`
3. `set QT_LOGGING_RULES=qlog.*=true`
4. run QLog in debug mode; call `qlog.exe -d`
5. exit QLog
6. Find `qlog_debug_yyyyMMddhhmmss.log` in `C:\Users\<USER>\AppData\Local\hamradio\QLog`.

`QT_LOGGING_RULES` controls which modules produce debug output.  If `qlog.*` is used, the debug log will include messages from all QLog modules, which can result in a very large file. It is therefore recommended to enable only a specific subset of modules (e.g., `qlog.rig.*=true`).

## Output Format

`14:35:17.363 [DEBUG   ] [0x7f05083d2440] [qlog.logformat.adiformat.function.entered]	=> OUTPUT [void AdiFormat::writeField(QString, QString, QString):../QLog/logformat/AdiFormat.cpp:201]`

where 
* `14:35:17.363` - a timestamp
* `[DEBUG   ]` - a severity
* `[0x7f05083d2440]` - Thread ID
* `[qlog.logformat.adiformat.function.entered]` - logging category
* `OUTPUT` - debug message
* `[void AdiFormat::writeField(QString, QString, QString):../QLog/logformat/AdiFormat.cpp:201]` - source code entry

The **Severity levels** can be :
* `Critical`
* `Debug`
* `Info`
* `Warning`

The **Logging Category** specifies which part of the program the debug report was called from.

Start QLog with `-d` to save the messages enabled by your logging rules to `qlog_debug_yyyyMMddhhmmss.log`. You can also turn on file logging in **Developer Tools** while QLog is running. The default folder depends on your system.

* **Linux** - `$HOME/.local/share/hamradio/QLog`
* **Linux - flatpak** - `$HOME/.var/app/io.github.foldynl.QLog/data/hamradio/QLog`
* **Windows** - `C:/Users/<USER>/AppData/Local/hamradio/QLog`
* **macOS** - `$HOME/Library/Application Support/hamradio/QLog`

## Developer Tools

<img src="https://raw.githubusercontent.com/foldynl/foldynl.github.io/master/QLog/screens/devtools.png" width="40%" height="40%">

Open `Help` → `Developer Tools` for troubleshooting while QLog is running.

**Debug Log**

- Configure runtime QT logging rules using custom filter expressions (e.g. `qlog.ui.*.runtime=true`)
- Option to enable/disable logging to a file
- Export the generated debug log to a file

**SQL Console**

- Execute arbitrary SQL queries directly against the application database. The connection to DB is read-only therefore it is not possible the change Database values via SQL commands.
- Open and save SQL scripts
- Export query results to an external file

These tools are intended primarily for advanced users, debugging, and diagnostics.
