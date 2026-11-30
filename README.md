Описание багов: [bugs.md](bugs.md)

ОС - Arch Linux
Базовое состояние (БС) - приложение запущено
## Тестовые данные (ТД)

| Группа | Файлы                                                                                                                                      | Содержимое                                |
| ------ | ------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------- |
| Audio  | `audio.mp3`, `audio.ogg`, `audio.wav`, `AUDIO_UPPER.MP3`, `AUDIO_UPPER.OGG`, `AUDIO_UPPER.WAV`                                             | пустые аудио файлы                        |
| Video  | `video.avi`, `video.mpg`, `video.mpeg`, `VIDEO_UPPER.AVI`, `VIDEO_UPPER.MPG`, `VIDEO_UPPER.MPEG`                                           | видео 640×360, 3 с, сплошной зелёный кадр |
| Video  | `deep/level01/…/level40/deep_video.avi` (41 уровень вложенности)                                                                           | копия `video.avi`                         |
| Office | `office.doc`, `office.docx`, `office.xls`, `office.xlsx`, `OFFICE_UPPER.DOC`, `OFFICE_UPPER.DOCX`, `OFFICE_UPPER.XLS`, `OFFICE_UPPER.XLSX` | Пустые office файлы                       |
| Прочие | `decoy.txt`, `decoy.pdf`, `decoy.mp4`, `decoy.mp3.txt`                                                                                     | не должны попадать в результаты           |

