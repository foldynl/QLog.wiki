QLog can send logbook changes, spots, alerts, and rig status to other applications as JSON over UDP. Configure destinations under `Settings` → `Network` → `Notifications`. Enter each destination as `IP:PORT` and separate multiple destinations with spaces.

Message Format
--------------
The notification message is sent via UDP packets in JSON format.
A basic message structure is shown below

```
{
   "appid":"QLog",
   "msgtype":"qso",
   "time":1647197319251,
   "data":{},
   "logid":"{2046e323-b340-4634-8d52-4e70a4231978}"
}
```

| Field Identifier |    Type     | Description                                                  |
| ---------------- | :---------: | ------------------------------------------------------------ |
| `appid`          |   String    | an application ID of the sender. Always "QLog"               |
| `msgtype`        |   String    | Message type. Values are `dxspot`, `qso`, `spotalert`, `rigstatus`, `toallspot`, `wcyspot`, `wsjtxcqspot`, and `wwvspot`. |
| `time`           |   Number    | time when the message was sent from QLog. The field contains a number of milliseconds from 1.1.1970. |
| `data`           | JSON Object | specific data depends on the Message Type.See chapter below for detailed description of                     the field structure. |
| `logid`          |   String    | UUID of the log database. The Unique number for the log file |

QSO Notification
-----------------
**Message Type**: `qso`
QLog sends this notification when a contact is logged directly or received from a logging integration, when a contact is edited or deleted in the logbook, and when changes are applied in `Check Logbook`.

**Destination IP Address**: `Settings` → `Network` → `Notifications` → `QSO Changes`

**"Data" Field Structure:**

| Field Identifier |  Type  | Description                                                  |
| ---------------- | :----: | ------------------------------------------------------------ |
| `operation`      | String | QSO operation description. <br>The following operations are emitted: <br>`insert` - when a new QSO is inserted to the log <br>`update` - when QSO is updated by the operator <br>`delete` - when QSO is deleted by the operator |
| `rowid`            | Number | a unique ID of the record in the log file                    |
| `type`             | String | the type of the "value" field.  Currently, only `adif` type is supported. |
| `value`            | String | The contact record in the format given by `type`. For `insert` and `update`, this is the record supplied with the change. For `delete`, it is the record before deletion. |

**An example:**

```
{
   "appid":"QLog",
   "data":{
      "operation":"insert",
      "rowid":355,
      "type":"adif",
      "value":"<call:7>OK1TEST<qso_date:8:D>20220320<time_on:6:T>183536<qso_date_off:8:D>20220320<time_off:6:T>183557<rst_rcvd:3>599<rst_sent:3>599<name:12>Testing Name<qth:6>Prague<gridsquare:6>JO70GB<cqz:2>15<ituz:2>28<freq:8:N>10.12649<band:3>30m<mode:2>CW<cont:2>EU<dxcc:3>503<country:14>Czech Republic<qsl_rcvd:1>N<qsl_sent:1>N<lotw_qsl_rcvd:1>N<lotw_qsl_sent:1>N<a_index:1>5<band_rx:3>30m<distance:17>9.266243887046823<eqsl_qsl_rcvd:1>N<eqsl_qsl_sent:1>N<freq_rx:8>10.12649<hrdlog_qso_upload_status:1>N<k_index:4>1.33<my_city:5>PRAHA<my_gridsquare:6>JO70GD<my_rig:9>moje_nove<operator:5>LADAS<sfi:2>94<station_callsign:6>OK1MLG<eor>"
   },
   "logid":"{2046e323-b340-4634-8d52-4e70a4231978}",
   "msgtype":"qso",
   "time":1647801358067
}
```

DX Spot Notification
--------------------
**Message Type** :"dxspot"
QLog sends this notification when it receives a DX spot from the connected cluster. The display filter does not affect these notifications.

**Destination IP Address**: `Settings` → `Network` → `Notifications` → `DX Spots`

**"Data" Field Structure:**

| Field Identifier |    Type     | Description                                                  |
| ---------------- | :---------: | ------------------------------------------------------------ |
| `band`           |   String    | Spot Band                                                    |
| `comment`        |   String    | The comment from the spot                                    |
| `dx`             | JSON Object | JSON object contains details about the reported DX. Details below. |
| `freq`           |   Number    | Spot frequency in MHz, rounded to 100 Hz. |
| `mode`           |   String    | Mode group (`PHONE`, `DIGITAL`, `CW`, or `FTx`). |
| `rcvtime`        |   String    | time when spot was received in format `YYYYMMDD HH:MI:SS` (in UTC) |
| `spotter`        | JSON Object | JSON object contains details about the spotter. Details below |
| `status`         |   String    | DXCC log status. Values are listed below. |

- `newentity` — The entity has yet to be worked.
- `newbandmode` — Both the band and the mode group are new for this entity.
- `newband` — The band is new for this entity.
- `newmode` — The mode group is new for this entity.
- `newslot` — Both have been worked for this entity in other combinations.
- `worked` — The combination has been worked.
- `confirmed` — The combination is confirmed by an enabled **Status Confirmed By** source.
- `unknown` — The status is unavailable.

**DX/Spotter Fields Structure:**

| Field Identifier |    Type    | Description                                                  |
| ---------------- | :--------: | ------------------------------------------------------------ |
| `call`           |   String   | the DX/Spotter callsign                                      |
| `cont`           |   String   | the DX/Spotter continent                                     |
| `country`        |   String   | the DX/Spotter country                                       |
| `cqz`            |   Number   | the DX/Spotter CQ Zone                                       |
| `dxcc`           |   Number   | the DX/Spotter DXCC Entity number                            |
| `ituz`           |   Number   | the DX/Spotter ITU Zone                                      |
| `member`         | JSON Array | JSON Array contains the names of club DX is a member of. (Only for DX Field) |
| `pfx`            |   String   | the DX/Spotter prefix                                        |
| `utcoffset`      |   Number   | the DX/Spotter Timezone (UTC offset)                         |

**An example:** 

```
{
    "appid": "QLog",
    "data": {
        "band": "40m",
        "comment": "tnx qso",
        "dx": {
            "call": "YB0AR",
            "cont": "OC",
            "country": "Indonesia",
            "cqz": 28,
            "dxcc": 327,
            "ituz": 54,
            "member": ["LoTW", "eQSLAG"],
            "pfx": "YB",
            "utcoffset": -7
        },
        "freq": 7.188,
        "mode": "PHONE",
        "rcvtime": "20220316 20:04:30",
        "spotter": {
            "call": "G0DEF",
            "cont": "EU",
            "country": "England",
            "cqz": 14,
            "dxcc": 223,
            "ituz": 27,
            "pfx": "G",
            "utcoffset": 0
        },
        "status": "newentity"
    },
    "logid":"{2046e323-b340-4634-8d52-4e70a4231978}",
    "msgtype": "dxspot",
    "time": 1647461070837
}
```

Spot Alert Notification
--------------------

**Message Type** :"spotalert"
QLog sends this notification when a WSJT-X or DX Cluster spot matches at least one alert rule.

**Destination IP Address**: `Settings` → `Network` → `Notifications` → `Spot Alerts`

**"Data" Field Structure:**

| Field Identifier |    Type     | Description                                                  |
| ---------------- | :---------: | ------------------------------------------------------------ |
| `band`           |   String    | Spot Band                                                    |
| `comment`        |   String    | The comment from the spot                                    |
| `dx`             | JSON Object | JSON object contains details about the reported DX. Details below. |
| `freq`           |   Number    | Spot frequency in MHz, rounded to 100 Hz. |
| `mode`           |   String    | Mode group (`PHONE`, `DIGITAL`, `CW`, or `FTx`). |
| `rcvtime`        |   String    | time when spot was received in format `YYYYMMDD HH:MI:SS` (in UTC) |
| `rules`          | JSON Array  | Names of the alert rules that matched the spot. |
| `spotter`        | JSON Object | JSON object contains details about the spotter. Details below.<br>In case of of spots from `WSJTX` source, the field contains information about your own station. |
| `status`         |   String    | DXCC log status. Uses the same values as `dxspot`. |

**DX/Spotter Fields Structure:**

| Field Identifier |    Type    | Description                                                  |
| ---------------- | :--------: | ------------------------------------------------------------ |
| `call`           |   String   | the DX/Spotter callsign                                      |
| `cont`           |   String   | the DX/Spotter continent                                     |
| `country`        |   String   | the DX/Spotter country                                       |
| `cqz`            |   Number   | the DX/Spotter CQ Zone                                       |
| `dxcc`           |   Number   | the DX/Spotter DXCC Entity number                            |
| `ituz`           |   Number   | the DX/Spotter ITU Zone                                      |
| `member`         | JSON Array | JSON Array contains the names of club DX is a member of. (Only for DX Field) |
| `pfx`            |   String   | the DX/Spotter prefix                                        |
| `utcoffset`      |   Number   | the DX/Spotter Timezone (UTC offset)                         |

**An example:** 

```
{
   "appid":"QLog",
   "data":{
      "band":"17m",
      "comment":"CW     7 dB  25 WPM  CQ     ",
      "dx":{
         "call":"ZL3CW",
         "cont":"OC",
         "country":"New Zealand",
         "cqz":32,
         "dxcc":170,
         "ituz":60,
         "member": ["LOTW", "eQSLAG"],
         "pfx":"ZL",
         "utcoffset":-12
      },
      "freq":18.073,
      "mode":"CW",
      "rcvtime":"20220510 08:42:34",
      "rules":[
         "rule1",
         "rule2"
      ],
      "spotter":{
         "call":"SM6FMB",
         "cont":"EU",
         "country":"Sweden",
         "cqz":14,
         "dxcc":284,
         "ituz":18,
         "pfx":"SM",
         "utcoffset":-1
      },
      "status":"newentity"
   },
   "logid":"{2046e323-b340-4634-8d52-4e70a4231978}",
   "msgtype":"spotalert",
   "time":1652172154472
}
```


--------------------

WSJTX CQ Spot Notification
--------------------

**Message Type** : "wsjtxcqspot"
QLog sends a JSON notification for received CQ spots. To forward raw WSJT-X UDP messages, use `Settings` → `Network` → `Wsjtx` → `Raw UDP Forward`.

**Destination IP Address**: `Settings` → `Network` → `Notifications` → `Wsjtx CQ Spots`

**"Data" Field Structure:**

| Field Identifier |    Type     | Description                                                  |
| ---------------- | :---------: | ------------------------------------------------------------ |
| `band`           |   String    | Spot Band                                                    |
| `comment`        |   String    | The comment from the spot                                    |
| `dx`             | JSON Object | JSON object contains details about the reported DX. Details below. |
| `freq`           |   Number    | WSJT-X dial frequency in MHz, rounded to 100 Hz. |
| `mode`           |   String    | Mode string from WSJTX                                       |
| `rcvtime`        |   String    | time when spot was received in format `YYYYMMDD HH:MI:SS` (in UTC) |
| `status`         |   String    | DXCC log status. Uses the same values as `dxspot`. |

**"dx" Fields Structure:**

| Field Identifier |    Type    | Description                                                  |
| ---------------- | :--------: | ------------------------------------------------------------ |
| `call`           |   String   | the DX callsign                                              |
| `cont`           |   String   | the DX continent                                             |
| `country`        |   String   | the DX country                                               |
| `cqz`            |   Number   | the DX CQ Zone                                               |
| `dxcc`           |   Number   | the DX DXCC Entity number                                    |
| `grid`           |   String   | The gridsquare from the CQ message, or an empty string.        |
| `ituz`           |   Number   | the DX ITU Zone                                              |
| `member`         | JSON Array | JSON Array contains the names of club DX is a member of. (Only for DX Field) |
| `pfx`            |   String   | the DX prefix                                                |
| `utcoffset`      |   Number   | the DX Timezone (UTC offset)                                 |

**An example:** 

```
{
   "appid":"QLog",
   "data":{
      "band":"80m",
      "comment":"CQ OK1MLG JO70",
      "dx":{
         "call":"OK1MLG",
         "cont":"EU",
         "country":"Czech Republic",
         "cqz":15,
         "dxcc":503,
         "grid":"JO70",
         "ituz":28,
         "member":["LOTW", "eQSLAG"],
         "pfx":"OK",
         "utcoffset":-2
      },
      "freq":3.573,
      "mode":"FT8",
      "rcvtime":"20220318 17:04:29",
      "status":"newband"
   },
   "logid":"{2046e323-b340-4634-8d52-4e70a4231978}",
   "msgtype":"wsjtxcqspot",
   "time":1647623069705
}
```

WCY Spot Notification
--------------------

**Message Type** : "wcyspot"
Description: WCY Spot Notification message is sent when QLog receives the WCY Spot from currently connected DX Cluster. 

**Destination IP Address**: `Settings` → `Network` → `Notifications` → `DX Spots`

**"Data" Field Structure:**

| Field Identifier |  Type  | Description                                                  |
| ---------------- | :----: | ------------------------------------------------------------ |
| `A`              | Number | A Index                                                      |
| `Au`             | String | Aurora Status (`no`, `aurora`, `strong`)                     |
| `GMF`            | String | Geomagnetic Field <br>`qui` - quiet<br>`act` - active<br>`min` - minor storm<br>`maj` - major storm <br>`sev` - severe storm<br>`mag` - magstorm in progress<br>`war` - warning conditions<br>`nil` - no info available |
| `K`              | Number | K Index                                                      |
| `R`              | Number | Sunspot Number                                               |
| `SA`             | String | Solar Activity<br>`qui` - quiet<br>`eru` - eruptive<br>`act` - active<br>`maj` - major flare<br>`pro` - proton flare<br>`war` - warning conditions<br>`nil` - no info available |
| `SFI`            | Number | Solar Flux Index                                             |
| `expK`           | Number | expected K Index for next hour                               |
| `rcvtime`        | String | time when spot was received in format `YYYYMMDD HH:MI:SS` (in UTC) |

**An example:** 

```
{
   "appid":"QLog",
   "data":{
      "A":13,
      "Au":"no",
      "GMF":"act",
      "K":3,
      "R":0,
      "SA":"qui",
      "SFI":68,
      "expK":3,
      "rcvtime":"20220923 11:29:16"
   },
   "logid":"{c804ab21-c1bf-4b7f-90a6-8927bdb10dd0}",
   "msgtype":"wcyspot",
   "time":1663932556260
}
```

WWV Spot Notification
--------------------

**Message Type** : "wwvspot"
Description: WWV Spot Notification message is sent when QLog receives the WWV Spot from currently connected DX Cluster. 

**Destination IP Address**: `Settings` → `Network` → `Notifications` → `DX Spots`

**"Data" Field Structure:**

| Field Identifier |  Type  | Description                                                  |
| ---------------- | :----: | ------------------------------------------------------------ |
| `A`              | Number | A Index                                                      |
| `Info1`          | String | Information 1                                                |
| `Info2`          | String | Information 2                                                |
| `K`              | Number | K Index                                                      |
| `SFI`            | Number | Solar Flux Index                                             |
| `rcvtime`        | String | time when spot was received in format `YYYYMMDD HH:MI:SS` (in UTC) |

**An example:** 

```
{
   "appid":"QLog",
   "data":{
      "A":12,
      "Info1":"No Storms",
      "Info2":"No Storms",
      "K":2,
      "SFI":68,
      "rcvtime":"20220923 11:29:16"
   },
   "logid":"{c804ab21-c1bf-4b7f-90a6-8927bdb10dd0}",
   "msgtype":"wwvspot",
   "time":1663932556294
}
```

To ALL Spot Notification
--------------------

**Message Type**: `toallspot`

QLog sends this notification when it receives a TO ALL announcement from the connected DX Cluster.

**Destination IP Address**: `Settings` → `Network` → `Notifications` → `DX Spots`

**"Data" Field Structure:**

| Field Identifier |    Type     | Description                                                  |
| ---------------- | :---------: | ------------------------------------------------------------ |
| `message`        |   String    | The announcement.                                            |
| `rcvtime`        |   String    | time when spot was received in format `YYYYMMDD HH:MI:SS` (in UTC) |
| `spotter`        | JSON Object | The station that posted the announcement.                     |

**Spotter Fields Structure:**

| Field Identifier |  Type  | Description                          |
| ---------------- | :----: | ------------------------------------ |
| `call`           | String | the DX/Spotter callsign              |
| `cont`           | String | the DX/Spotter continent             |
| `country`        | String | the DX/Spotter country               |
| `cqz`            | Number | the DX/Spotter CQ Zone               |
| `dxcc`           | Number | the DX/Spotter DXCC Entity number    |
| `ituz`           | Number | the DX/Spotter ITU Zone              |
| `pfx`            | String | the DX/Spotter prefix                |
| `utcoffset`      | Number | the DX/Spotter Timezone (UTC offset) |

**An example:** 

```
{
   "appid":"QLog",
   "data":{
      "message":"GB7RDX New Users Welcome. cluster.g3ldi.co.uk Port 7000",
      "rcvtime":"20220923 11:29:16",
      "spotter":{
         "call":"G3LDI",
         "cont":"EU",
         "country":"England",
         "cqz":14,
         "dxcc":223,
         "ituz":27,
         "pfx":"G",
         "utcoffset":0
      }
   },
   "logid":"{c804ab21-c1bf-4b7f-90a6-8927bdb10dd0}",
   "msgtype":"toallspot",
   "time":1663932556327
}
```

RIG Status Notification
--------------------

**Message Type** : "rigstatus"
QLog sends rig status when it changes and once per second while the rig is connected.

**Destination IP Address**: `Settings` → `Network` → `Notifications` → `Rig Status`

**"Data" Field Structure:**

| Field Identifier |    Type     | Description                            |
| ---------------- | :---------: | -------------------------------------- |
| `profile`        |   String    | Rig Profile Name                       |
| `connected`      |   Boolean   | Connection status between QLog and Rig |
| `txvfo`          |   String    | Same reported VFO name as `rxvfo`, when available. |
| `rxvfo`          |   String    | Reported VFO name, when available.     |
| `split`          |   Boolean   | Whether split operation is active.    |
| `txfreq`         |   Number    | Transmit frequency in MHz, when available in split operation. |
| `txpower`        |   Number    | Current TX power in W, when reported as a positive value. |
| `keyspeed`       |   Number    | Current Morse keyer speed in WPM, when reported as a positive value. |
| `vfostates`      | JSON Array  | One VFO record, included when VFO details are available. |

**VFOStates Fields Structure:**

The VFO record contains available values. Empty strings and zero frequency, offsets, or bandwidth are omitted. `ptt` is omitted when its state is unknown.

| Field Identifier |  Type   | Description                                           |
| ---------------- | :-----: | ----------------------------------------------------- |
| `vfo`            | String  | VFO Name                                              |
| `freq`           | String  | Frequency in [MHz] (always 5 decimals)                |
| `mode`           | String  | Mode                                                  |
| `submode`        | String  | Submode, when available.                              |
| `rawmode`        | String  | Raw Mode from a back-end library (TCI/Hamlib/Omnirig) |
| `ptt`            | Boolean | On/Off PTT Status                                     |
| `rit`            | Number  | VFO RIT in [MHz]                                      |
| `xit`            | Number  | VFO XIT in [MHz]                                      |
| `bandwidth`      | Number  | Current bandwidth in [Hz]                             |

**An example:** 

```
{
   "appid":"QLog",
   "msgtype":"rigstatus",
   "time":1647197319251,
   "data":{
             "profile" : "IC7300",
             "connected" : true,
             "txvfo" : "CURR",
             "rxvfo" : "CURR",
             "split" : true,
             "txfreq" : 7.190,
             "txpower" : 25,
             "keyspeed" : 23,
             "vfostates" : [
                 {
                     "vfo" : "CURR",
                     "freq" : "7.18800",
                     "mode" : "SSB",
                     "submode" : "LSB",
                     "rawmode" : "LSB",
                     "ptt" : false,
                     "bandwidth" : 2400
                 }
             ]
          },
   "logid":"{2046e323-b340-4634-8d52-4e70a4231978}"
}
```

