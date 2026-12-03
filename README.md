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

0