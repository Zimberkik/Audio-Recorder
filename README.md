# ZimRec — Audio Recorder

[![Release](https://img.shields.io/github/v/release/Zimberkik/Audio-Recorder?label=download&color=2ea44f)](https://github.com/Zimberkik/Audio-Recorder/releases/latest)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

A tiny Windows audio recorder: system sound, microphone, or both. Global hotkeys, mp3/ogg/wav, auto-numbered files. Java + Swing, packaged as a single exe.

## Features

- **System sound and/or microphone** — toggle each source independently
- **Global hotkeys** — `F8` start/stop, `F9` system on/off, `F10` microphone on/off (rebindable in the app)
- **Formats** — mp3, ogg, wav
- **Auto-numbered files** — `record 1.mp3`, `record 2.mp3`, … in `%USERPROFILE%\Music\ZimRec`
- **2× gain** — makes quiet sources audible
- No Java needed: the exe is self-contained

## Requirements

- Windows 10/11
- **ffmpeg** at `C:\ffmpeg\bin\ffmpeg.exe` (the path is a constant in the source — see *Customizing*)

## Install

1. Download `ZimRec.exe` from the [Releases](https://github.com/Zimberkik/Audio-Recorder/releases/latest) page.
2. Run it. That's it — no installer, no registry writes.

## Usage

1. Press `F9` to enable/disable system sound, `F10` for the microphone.
2. Press `F8` to start recording, `F8` again to stop.
3. The file is saved to `Music\ZimRec` and the app shows the path.

## Customizing

This is a personal tool, so a few things are hard-coded at the top of `ZimRec.java`:

| Constant | What it does |
|---|---|
| `FFMPEG` | Path to `ffmpeg.exe` |
| `DEV_SYSTEM` | Device name for system sound (e.g. Stereo Mix) |
| `DEV_MIC` | Device name for the microphone |
| `GAIN` | Recording gain (2.0 = twice as loud) |

Change them, rebuild, and you're set. Device names must match exactly what Windows shows in the sound settings.

## Build from source

```
javac -encoding UTF-8 -cp "jnativehook-2.2.2.jar" -d out src\main\java\ZimRec.java
jar --create --file ZimRec.jar --main-class ZimRec -C out .
```

Sources: `ZimRec-source.zip` in this repository.

## License

MIT — see [LICENSE](LICENSE).

---

## 🇷🇺 Русский

Крошечный рекордер для Windows: системный звук, микрофон или всё сразу. Глобальные хоткеи, mp3/ogg/wav, файлы нумеруются сами. Java + Swing, собран в один exe.

### Возможности

- **Системный звук и/или микрофон** — каждый источник включается отдельно
- **Глобальные хоткеи** — `F8` старт/стоп, `F9` системный звук, `F10` микрофон (переназначаются в приложении)
- **Форматы** — mp3, ogg, wav
- **Автонумерация** — `record 1.mp3`, `record 2.mp3`, … в `%USERPROFILE%\Music\ZimRec`
- **Усиление 2×** — тихие источники слышно нормально
- Java не нужна: exe самодостаточный

### Требования

- Windows 10/11
- **ffmpeg** по пути `C:\ffmpeg\bin\ffmpeg.exe` (путь — константа в исходнике, см. «Настройка»)

### Установка

1. Скачай `ZimRec.exe` со страницы [Releases](https://github.com/Zimberkik/Audio-Recorder/releases/latest).
2. Запусти. Всё — без установщика и без записи в реестр.

### Использование

1. `F9` — включить/выключить системный звук, `F10` — микрофон.
2. `F8` — начать запись, ещё раз `F8` — остановить.
3. Файл сохраняется в `Музыка\ZimRec`, приложение показывает путь.

### Настройка

Инструмент личный, поэтому пара вещей зашита в начало `ZimRec.java`:

| Константа | Что делает |
|---|---|
| `FFMPEG` | Путь к `ffmpeg.exe` |
| `DEV_SYSTEM` | Имя устройства для системного звука (например, «Стерео микшер») |
| `DEV_MIC` | Имя микрофона |
| `GAIN` | Усиление записи (2.0 = вдвое громче) |

Меняешь, пересобираешь — готово. Имена устройств должны точно совпадать с тем, что показывает Windows.

### Сборка из исходников

```
javac -encoding UTF-8 -cp "jnativehook-2.2.2.jar" -d out src\main\java\ZimRec.java
jar --create --file ZimRec.jar --main-class ZimRec -C out .
```

Исходники: `ZimRec-source.zip` в этом репозитории.

### Лицензия

MIT — см. [LICENSE](LICENSE).
