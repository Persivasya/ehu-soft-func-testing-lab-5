Bugs description: [bugs.md](bugs.md)

OS - Arch Linux
Base state (BS) - application is launched
## Test data (ТД)

| Group  | Files                                                                                                                                      | Contents                              |
| ------ | ------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------- |
| Audio  | `audio.mp3`, `audio.ogg`, `audio.wav`, `AUDIO_UPPER.MP3`, `AUDIO_UPPER.OGG`, `AUDIO_UPPER.WAV`                                             | empty audio files                     |
| Video  | `video.avi`, `video.mpg`, `video.mpeg`, `VIDEO_UPPER.AVI`, `VIDEO_UPPER.MPG`, `VIDEO_UPPER.MPEG`                                           | video 640×360, 3 s, solid green frame |
| Video  | `deep/level01/…/level40/deep_video.avi` (41 nesting levels)                                                                                | copy of `video.avi`                   |
| Office | `office.doc`, `office.docx`, `office.xls`, `office.xlsx`, `OFFICE_UPPER.DOC`, `OFFICE_UPPER.DOCX`, `OFFICE_UPPER.XLS`, `OFFICE_UPPER.XLSX` | Empty office files                    |
| Other  | `decoy.txt`, `decoy.pdf`, `decoy.mp4`, `decoy.mp3.txt`                                                                                     | must not be in the results            |

## Bugs

## BUG-01

| **Field**         | Value                                                                                  |
| ----------------- | -------------------------------------------------------------------------------------- |
| Identifier        | BUG-01                                                                                 |
| Short description | Application closes after pressing "Search" with non-existing path in "Where to search" |
| Symptom           | Crash                                                                                  |
| Prerequisits      | BS. Directory `/home/persivasya/no_such_dir` does not exist                            |

**Detailed description.** If in the field "Where to search" the path to non-existing directory is entered, after pressing "Search" window "Error" appears with the only text "Error!". After pressing "OK" application window closes, the reason of the error is not stated

**Expected result:** application shows message that the entered directory does not exist, and continues working.

**Actual result:** after closing window "Error!" application ends work.

| №   | Steps                                                                   | Result                                                 |
| --- | ----------------------------------------------------------------------- | ------------------------------------------------------ |
| 1   | Enter into "Where to search" value `/home/persivasya/no_such_dir`       | "Where to search" shows `/home/persivasya/no_such_dir` |
| 2   | Select in the list "What to search" point "Audio (*.mp3, *.ogg, *.wav)" | In list chosen point is shown                          |
| 3   | Press "Search"                                                          | Window with header "Error" and text "Error!" opens     |
| 4   | Press "OK" in window "Error"                                            | **Application window closes, process ends**            |

---

## BUG-02

| **Field**         | Value                                                                                           |
| ----------------- | ----------------------------------------------------------------------------------------------- |
| Identifier        | BUG-02                                                                                          |
| Short description | Search of type Office does not find `.xlsx` files and `.DOC` files with extension in upper case |
| Symptom           | Wrong search result                                                                             |
| Prerequisits      | BS. Directory ТД                                                                                |

**Detailed description.** Extension `xlsx` is listed in point "Office (*.doc, *.docx, *.xls, *.xlsx)", but files `office.xlsx` and `OFFICE_UPPER.XLSX` are not in the search results. Also file `OFFICE_UPPER.DOC` is not found, although other extensions are compared case-insensitive.

**Expected result:** table contains lines `office.xlsx`, `OFFICE_UPPER.XLSX` and `OFFICE_UPPER.DOC`, "Items found" - 8.

**Actual result:** lines `office.xlsx`, `OFFICE_UPPER.XLSX` and `OFFICE_UPPER.DOC` are missing, "Items found" - 5.

| №   | Steps                                                                             | Result                                       |
| --- | --------------------------------------------------------------------------------- | -------------------------------------------- |
| 1   | Enter into "Where to search" path to directory ТД                                 | "Where to search" shows path to directory ТД |
| 2   | Select in the list "What to search" point "Office (*.doc, *.docx, *.xls, *.xlsx)" | In list chosen point is shown                |
| 3   | Press "Search"                                                                    | Table shows 5 files                          |

**Attachments:** [bug-02.png](bug-02.png)

---

## BUG-03

| **Field**         | Value                                                                         |
| ----------------- | ----------------------------------------------------------------------------- |
| Identifier        | BUG-03                                                                        |
| Short description | Menu point "Языки - Английский" does not switch interface to English language |
| Symptom           | Function does not work                                                        |
| Prerequisits      | BS                                                                            |

**Detailed description.** In Russian interface point "Английский" in menu "Языки" does not do any actions: menu closes, interface inscriptions stay on Russian language.

**Expected result:** after choosing point "Английский" in menu "Языки" all interface inscriptions are shown on English language, menu is called "Language".

**Actual result:** after choosing point "Английский" menu closes, interface stays on Russian language.

| №   | Steps                                    | Result                                                                           |
| --- | ---------------------------------------- | -------------------------------------------------------------------------------- |
| 1   | Click on menu "Language" in the menu bar | Drop-down menu opens with points "English", "Russian", "Others..."               |
| 2   | Choose point "Russian"                   | Menu closes, inscriptions are translated to Russian                              |
| 3   | Click on menu "Языки" in the menu bar    | Drop-down menu opens with points "Английский", "Русский", "Другие"               |
| 4   | Choose point "Английский"                | **Menu closes, inscriptions do not change, interface stays on Russian language** |

---

## BUG-04

| **Field**         | Value                                                                              |
| ----------------- | ---------------------------------------------------------------------------------- |
| Identifier        | BUG-04                                                                             |
| Short description | On hover over the name of video file the thumbnail of the first frame is not shown |
| Symptom           | Function is missing                                                                |
| Prerequisits      | BS. Directory ТД                                                                   |

**Detailed description.** For found video files on hover over the cell of column "Name" no interface elements appear. Thumbnail of the first frame is not shown.

**Expected result:** near the cursor thumbnail of the first frame (green rectangle) with size no more than 100×100 pixels is shown.

**Actual result:** thumbnail is not shown, interface does not change.

| №   | Steps                                                                    | Result                                       |
| --- | ------------------------------------------------------------------------ | -------------------------------------------- |
| 1   | Enter into "Where to search" path to directory ТД                        | "Where to search" shows path to directory ТД |
| 2   | Select in the list "What to search" point "Video (*.avi, *.mpg, *.mpeg)" | In list chosen point is shown                |
| 3   | Press "Search"                                                           | Table has 7 lines with video files           |
| 4   | Hover cursor over "Name" cell of line `video.avi` and hold for 3 s       | **Thumbnail is not shown**                   |
| 5   | Repeat step 4 for lines `video.mpg` and `video.mpeg`                     | **Thumbnail is not shown**                   |

**Attachments:** [bug-04.png](bug-04.png), [bug-04-05.png](bug-04-05.png)

---

## BUG-05

| **Field**         | Value                                                                  |
| ----------------- | ---------------------------------------------------------------------- |
| Identifier        | BUG-05                                                                 |
| Short description | File size in column "Size" is shown in bytes without measurement units |
| Symptom           | Wrong data display                                                     |
| Prerequisits      | BS. Directory ТД                                                       |

**Detailed description.** In column "Size" an integer number of bytes is shown without measurement units, for example `40024`. Units are not selected automatically: file with size 40 024 B must be shown in kilobytes.

**Expected result:** for `video.avi` size is shown with measurement unit, for example `39.1 KB`.

**Actual result:** for `video.avi` `40024` is shown.

| №   | Steps                                                                    | Result                                         |
| --- | ------------------------------------------------------------------------ | ---------------------------------------------- |
| 1   | Enter into "Where to search" path to directory ТД                        | "Where to search" shows path to directory ТД   |
| 2   | Select in the list "What to search" point "Video (*.avi, *.mpg, *.mpeg)" | In list chosen point is shown                  |
| 3   | Press "Search"                                                           | Table has 7 lines with video files             |
| 4   | Find line `video.avi` and check value in column "Size"                   | **`40024` is shown without measurement units** |

**Attachments:** [bug-04-05.png](bug-04-05.png)

---

## BUG-06

| **Field**         | Value                                           |
| ----------------- | ----------------------------------------------- |
| Identifier        | BUG-06                                          |
| Short description | Field "What to search" allows entering any text |
| Symptom           | Input validation is missing                     |
| Prerequisits      | BS. Directory ТД                                |

**Detailed description.** The set of file types in the field "What to search" must be strictly fixed, but the field can be edited from the keyboard. Application accepts any text. For text without any mask search returns 0 files without error message. If the text of chosen point is edited, application searches only by masks that are left in the text: after deleting `*.mpeg` from point Video files `.mpeg` are not found anymore.

**Expected result:** field does not allow entering text, only choosing one of the points Audio, Video, Office is available.

**Actual result:** field accepts any text, search result depends on the entered text.

| №   | Steps                                                                                                | Result                                                                                   |
| --- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| 1   | Enter into "Where to search" path to directory ТД                                                    | "Where to search" shows path to directory ТД                                             |
| 2   | Click the text part of the field "What to search", delete text and enter `Хихи`                      | **Field shows `Хихи`**                                                                   |
| 3   | Press "Search"                                                                                       | Table is empty, "No content in table", "Items found" equals 0, there is no error message |
| 4   | Select in the list "What to search" point "Video (*.avi, *.mpg, *.mpeg)"                             | Field shows chosen point                                                                 |
| 5   | Click the text part of the field, delete fragment `, *.mpeg)` at the end of the text and press Enter | **Field shows `Video (*.avi, *.mpg`**                                                    |
| 6   | Press "Search"                                                                                       | **Table has 5 lines, files `video.mpeg` and `VIDEO_UPPER.MPEG` are missing**             |

**Attachments:** [bug-06.png](bug-06.png) (search with text `Хихи`), [bug-06-2.png](bug-06-2.png) (search with edited point Video, 5 files found without `.mpeg`).

---

## BUG-07

| **Field**         | Value                                                                          |
| ----------------- | ------------------------------------------------------------------------------ |
| Identifier        | BUG-07                                                                         |
| Short description | In Russian interface window "Language management" is shown on English language |
| Symptom           | Incomplete localization                                                        |
| Prerequisits      | BS                                                                             |

**Detailed description.** After switching interface to Russian language menu point "Языки - Другие - Управление" opens language management window, all inscriptions of which stay on English language. (also actual for "О программе - Об этой программе")

**Expected result:** header, window text and button caption are shown on Russian language.

**Actual result:** all inscriptions inside the window are shown on English language

| №   | Steps                                                               | Result                                                                     |
| --- | ------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| 1   | Click on menu "Language" in the menu bar and choose point "Russian" | Interface inscriptions on Russian language, menu is called "Языки"         |
| 2   | Click on menu "Языки" and hover cursor over point "Другие"          | Submenu with point "Управление" opens                                      |
| 3   | Choose point "Управление"                                           | **Window opens, inside of which all inscriptions are on English language** |

**Attachments:** [bug-07.png](bug-07.png)

