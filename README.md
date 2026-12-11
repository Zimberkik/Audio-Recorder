<p align="center"><img src="banner.png" alt="ZimRec" width="100%"></p>

# ZimRec — Audio Recorder

[![Release](https://img.shields.io/github/v/release/Zimberkik/Audio-Recorder?label=download&color=2ea44f)](https://github.com/Zimberkik/Audio-Recorder/releases/latest)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![Windows](https://img.shields.io/badge/Windows-10%2F11-0078D6?style=flat-square&logo=windows&logoColor=white)
![ffmpeg](https://img.shields.io/badge/ffmpeg-bundled-2ea44f?style=flat-square)
![Java](https://img.shields.io/badge/Java-17%2B-ED8B00?style=flat-square&logo=openjdk&logoColor=white)

A tiny Windows audio recorder: system sound, microphone, or both. Global hotkeys, mp3/ogg/wav, auto-numbered files. **ffmpeg is bundled — nothing to install.**

## Features

- **System sound and/or microphone** — toggle each source independently
- **Global hotkeys** — `F8` start/stop, `F9` system on/off, `F10` microphone on/off (rebindable)
- **Formats** — mp3, ogg, wav
- **Auto-numbered files** — `record 1.mp3`, `record 2.mp3`, … in `%USERPROFILE%\Music\ZimRec`
- **Device picker** — the **Devices** button
- **2× gain** — makes quiet sources audible
- No Java needed, no admin rights, installs per-user

## Install

1. Download `ZimRec-1.3.exe` from the [Releases](https://github.com/Zimberkik/Audio-Recorder/releases/latest) page.
2. Run it and follow the wizard.

## First launch

To record system sound, enable **Stereo Mix**:

`Settings → System → Sound → More sound settings → Recording tab → right-click → Show Disabled Devices → Stereo Mix → Enable`

Then press **Devices** in the app and choose your devices.

## Usage

1. `F9` toggles system sound, `F10` toggles the microphone.
2. `F8` starts recording, `F8` again stops it.
3. The file lands in `Music\ZimRec` and the app shows the path.

## Build from source

```
javac -encoding UTF-8 -cp "jnativehook-2.2.2.jar" -d out src\main\java\ZimRec.java
jar --create --file ZimRec.jar --main-class ZimRec -C out .
```

Sources: `ZimRec-source.zip` in this repository (core recorder; the 1.3 build adds the wizard and bundled ffmpeg).

## License

MIT — see [LICENSE](LICENSE).

---

## 🇷🇺 Русский

Крошечный рекордер для Windows: системный звук, микрофон или всё сразу. Глобальные хоткеи, mp3/ogg/wav, файлы нумеруются сами. **ffmpeg уже внутри — ставить ничего не надо.**

### Возможности

- **Системный звук и/или микрофон** — каждый источник включается отдельно
- **Глобальные хоткеи** — `F8` старт/стоп, `F9` системный звук, `F10` микрофон (переназначаются)
- **Форматы** — mp3, ogg, wav
- **Автонумерация** — `record 1.mp3`, `record 2.mp3`, … в `%USERPROFILE%\Music\ZimRec`
- **Выбор устройств** — кнопка **Devices**
- **Усиление 2×** — тихие источники слышно нормально
- Java не нужна, права администратора не нужны, ставится для текущего пользователя

### Установка

1. Скачай `ZimRec-1.3.exe` со страницы [Releases](https://github.com/Zimberkik/Audio-Recorder/releases/latest).
2. Запусти и пройди мастер.

### Первый запуск

Чтобы писать системный звук, включи **Стерео микшер**:

`Параметры → Система → Звук → Дополнительные параметры звука → вкладка «Запись» → ПКМ → Показать отключённые устройства → Стерео микшер → Включить`

Потом нажми **Devices** в приложении и выбери устройства.

### Использование

1. `F9` — включить/выключить системный звук, `F10` — микрофон.
2. `F8` — начать запись, ещё раз `F8` — остановить.
3. Файл сохраняется в `Музыка\ZimRec`, приложение показывает путь.

### Сборка из исходников

```
javac -encoding UTF-8 -cp "jnativehook-2.2.2.jar" -d out src\main\java\ZimRec.java
jar --create --file ZimRec.jar --main-class ZimRec -C out .
```

Исходники: `ZimRec-source.zip` в этом репозитории (ядро рекордера; в сборке 1.3 добавлены мастер и ffmpeg внутри).

### Лицензия

MIT — см. [LICENSE](LICENSE).
