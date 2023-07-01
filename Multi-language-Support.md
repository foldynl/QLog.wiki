QLog has a multi-language support. The language is set based on the OS environment setting.

Currently, following languages are implemented:

* English
* Czech
* German

The language can also be set manually via OS's locales. An example below shows, how the language can be changed manually via Linux OS environment setting:

`LANG=cs_CZ.UTF-8 ./qlog` (for Czech Language)

`LANG=de_DE.UTF-8 ./qlog` (for German Language)

For Windows platform, set the `LANG` environment variable for application or use:

```
set LANG=cs_CZ.UTF8
qlog.exe
```

