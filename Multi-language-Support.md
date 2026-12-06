QLog has a multi-language support. The language is set based on the OS environment setting.

Currently, the following languages are supported:

- English
- Czech
- French
- German
- Spanish
- Italian
- Simplified Chinese

The language can also be set manually via OS's locales or input parameters. An example below shows, how the language can be changed manually via Linux OS environment setting:

`LANG=cs_CZ.UTF-8 ./qlog` (for Czech Language)

`LANG=de_DE.UTF-8 ./qlog` (for German Language)

For Windows platform, set the `LANG` environment variable for application or use:

```
set LANG=cs_CZ.UTF8
qlog.exe
```

The language can also be set via QLog's input parameters. QLog contains two input parameters to control the language:

```
-t, --translation <path/QM-filename>
```

`-t` is implemented mainly for translators who want to test their translations that are not part of QLog. Just enter the absolute or relative path and name of the QM file with the translation, and this translation file will then be used by QLog, e.g., `-t /home/qloguser/qlog_cs.qm`.

```
-l, --language <code>
```

The `-l` parameter can set a language. If the parameter is set, then the OS environment setting is ignored, e.g., `-l cs` or `-l cs_CZ`.

QLog looks for a translation in the `i18n` folder next to the executable and in the `i18n` folders under its application data locations. These locations depend on the operating system and package. If QLog finds no matching file there, it tries the translations included with the app.

Name an external file `qlog_<language>.qm`, for example `qlog_cs.qm` or `qlog_cs_CZ.qm`. Use `-t` to load a specific file from another folder.

## How to Create a Translation File

QLog is a community project. Sharing your translations with the  community helps us grow and improve together. Therefore, every GitHub pull request (PR) with translation files will be highly appreciated.

**Do you have no experience with application development but want to help to translate QLog?**

1. Send an email to the main developer (OK1MLG) requesting a translation file. Include the language you want to translate.
2. The translation file will be send as soon as possible.
3. Download and Install Qt Linguist  (if you don't already have it). It is available as a QT component or it is a part of your Linux distribution. For Windows users it is possible to install [standalone](https://download.qt.io/linguist_releases/) application.
4. Open the `.ts` file in it. Translate the strings to your language and save the file. 
5. Test your translation file. Generate `.qm` file via Qt Linguist (`File` → `Release As...`). Then start QLog with an input parameter `-t <path/QM-filename>`
6. Once you have completed the `.ts` file send back the `.ts` file via email.

**Do you already have some experience with development?**

1. Clone the QLog repository 
2. Modify the QLog.pro file and add the new language to the `TRANSLATIONS` section.

```
TRANSLATIONS = i18n/qlog_cs.ts \
               i18n/qlog_de.ts \
               i18n/qlog_es.ts \
               i18n/qlog_fr.ts \
               i18n/qlog_it.ts \
               i18n/qlog_zh_CN.ts \
               i18n/qlog_<<LANG CODE>>.ts
```

3. Generate the Translation Source File. Run `lupdate` to generate `.ts` file in the `i18n` directory.

```
lupdate -no-obsolete QLog.pro
```

4. Translate the newly created `ts.` in Qt Linguist
5. Test your translation file. Generate `.qm` file via Qt Linguist (`File` → `Release As...`). Then start QLog with an input parameter `-t <path/QM-filename>`
6. Once you have completed the `.ts` file, generate GitHub Pull Request or send back the `.ts` file via email to the main developer (OK1MLG).

