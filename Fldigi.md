QLog can save contacts sent by [fldigi](http://www.w1hkj.com/). For fldigi's logbook server connection, use `Logbook` → `Connect to server` and point it at the computer running QLog on TCP port `8421`.

Fldigi 4.2.6 and later can also send ADIF records directly to QLog over UDP. Use the address of the computer running QLog and match the port to `Settings` → `Network` → `FLDigi` → `ADIF UDP Port` in QLog (default `9876`). The fldigi test message opens a confirmation in QLog.

<img src="https://foldynl.github.io/QLog/screens/fldigiudpsetting.png" width="50%" height="50%">

QLog also supports using fldigi as a CW keyer. More information is available in [Initial Setup](https://github.com/foldynl/QLog/wiki/Initial-Setup#cw-keyers).
