The `DX Cluster` window displays spots reported by the DXC server. The user can use the predefined DXC server (hamqth.com) or define  a new one simply by clicking on the current server and typing the new server in the form ``hostname:port``. If QLog can connect to the new server, its hostname is saved for later use. By clicking on the current server and pressing ``DEL``, the server will be deleted. 

<img src="https://foldynl.github.io/QLog/screens/dxc.png" width="25%" height="25%">

The DX Cluster views that are supported are:

* **Spot** - shows DX Spots
* **WCY**  - shows received WCY Messages
* **WWV** - shows received WWV messages
* **To ALL** - shows received messages that were sent to DX Cluster via ALL group.
* **Console** - shows a raw data from DX Cluster

The supported pre-defined commands that can be sent to DX Cluster servers are:

* **Spot Last QSO** - sends last saved spot to DX Cluster (remark can be added)
* **Show HF Stats** - shows HF statistics collected by server
* **Show VHF Stats** - shows VHF statistics collected by server
* **Show WCY** - shows WCY messages collected by server
* **Show WWV** - shows WWV messages collected by server

All mentioned commands are available only if the connected DX Cluster is DXSpider.

Each column can be moved by the operator to the order based on preferences. This column layout is saved for future use so the operator only needs to drag the column and move it to the desired position.

Color meaning is the same as it is described in [Main Window](https://github.com/foldynl/QLog/wiki/Main-Window#callsign-colors).

| Context Menu Field | Description                                                  |
| ------------------ | ------------------------------------------------------------ |
| Filter             | Spot Filtering - Modes, Bands, Continent, Membership, Spotter etc. |
| Column Visibility  | Column visibility setting                                    |

