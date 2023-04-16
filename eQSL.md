eQSL reports can be sent/received to/from eQSL service via `Service` → `eQSL`.

<img src="https://foldynl.github.io/QLog/screens/eqsl.png" width="40%" height="40%">

It is also possible to send QSOs that are currently marked as "do not send" or "ignore". By selecting "Included QSO with Sent Status" = No/Ignore, these QSOs will be sent. Under normal circumstances, there is no need to use this option, but some log applications, including earlier versions of QLog (up to v0.19), may have mistakenly marked the Sent status.

eQSL image can be downloaded via `Main Window` by double-clicking on a field `eQSL Rcvd` as show following figure. The image is shown only in case when `eQSL Rcvd` has a value `Y` (Yes).

<img src="https://raw.githubusercontent.com/foldynl/foldynl.github.io/master/QLog/screens/eqsl_image.gif" width="40%" height="40%">

QLog stores the QSL images in a folder which is defined by `File` → `Settings`  → `Sync Tab`  → `eQSL`  → `Save QSLs to`. By default the images are stored in `$HOME/.local/share/hamradio/QLog` (Linux) or `C:/Users/<USER>/AppData/Roaming/hamradio/QLog` (Windows). If the image is already downloaded then eQSL server is not contacted.