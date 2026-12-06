<img src="https://foldynl.github.io/QLog/screens/qsoexport.png" width="40%" height="40%">

QLog can export QSOs in two ways.

1. Use `Export Selected` in the logbook's context menu to export the highlighted QSOs.
2. Use `Logbook` → `Export` to export QSOs by filter.
   - `Generic` exports QSOs that match the selected filters.
   - `QSLs` applies the selected filters and includes paper QSLs marked Requested (`R`) or Queued (`Q`). You can include No (`N`), Ignore (`I`) or Already Sent (`Y`), filter by `QSL Send Via`, and choose to mark exported QSOs as sent.

The following export formats are supported:

- ADI - `.adi` format as defined by ADIF format
- ADX - `.adx` format as defined by ADIF Format
- CSV - CSV file - header + data, using a fixed delimiter `,`
- JSON - QLog-specific format described below.
- POTA - POTA-Specific export described below.

It is possible to specify exported values (Exported Columns) from the log. QLog contains predefined sets of exported columns. However, these column sets are editable. Any edited options are automatically saved for future use. The available column sets are: 

- `All` - exports all columns from the log (cannot be edited)
- `Minimal` - a minimum set of columns defined by ADIF specification.
- `POTA` - a minimum set of column requested by POTA.
- `QSL-specific` - a minimal set of columns accepted ADIF specification, enriched with RST. This is a quick option for `QSLs` Export.
- `Custom 1`, `2`, `3` - user-defined groups are free for use.

## POTA Export Format

The POTA format includes contacts with POTA references and selects the `POTA` column set automatically. It writes two kinds of log files.

1. **Hunter Export**
   This includes QSOs that do not have the "My POTA" field filled in but were conducted with a POTA station.
2. **Activator Export**
   This export is necessary for reporting as a POTA activator. Each POTA location is exported to a separate file, as required by the [POTA ADIF specifications](https://docs.pota.app/docs/activator_reference/ADIF_for_POTA_reference.html).

#### File Export Details

The export process generates multiple files:

- The main file contains hunter QSOs. In Flatpak, choose a folder and QLog uses `pota.adi` as the default main file name.
- Activator files are saved in the same folder, with separate files for each station callsign and park. A QSO with several park references can appear in more than one file. [Submitting Logs to POTA](https://docs.pota.app/docs/activator_reference/submitting_logs.html)

The export process also involves modifying ADIF fields according to the specifications outlined in the [POTA ADIF documentation](https://docs.pota.app/docs/activator_reference/ADIF_for_POTA_reference.html). 

## JSON Export Format

QLog JSON Export format has following structure, as show example below

```
  {
     "header": {
        "adif_ver": "3.1.4",
        "created_timestamp": "20230624 182016",
        "programid": "QLog",
        "programversion": "0.25.0"
    },
    "records": [
        {
            "call": "EA6MR",
            "mode": "SSB",
            "qso_date": "20230617",
            "time_on": "164100"
        }
    ]
}
```

The JSON contains header and an array of records (QSOs). The header has the same structure as the ADI header. The Records contain QSOs with the same structure and field names as the ADI format.



