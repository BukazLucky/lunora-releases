# Lunora

A desktop helper for Windows. It keeps your Downloads and Desktop in order, holds your tasks, notes and habits, and gathers everyday tools in one window. Everything runs on your own computer.

Lunora is in open beta. It is free while the beta lasts.

![Today screen](docs/today.jpg)

## What it does

- **Cleanup.** Lunora looks through Downloads and the Desktop, shows a list of what it wants to move or remove, and waits for you to press Apply. Files only go to the Windows Recycle Bin, and any cleanup can be undone, all at once or file by file.
- **Today.** One screen with your tasks, habits, weather and the apps you use most.
- **Tasks and notes.** Type a task the way you would say it, for example "call the client tomorrow 15:00", and Lunora picks up the date and time.
- **Studies and habits.** Exam countdowns, flashcards with spaced repetition, a habit tracker and a journal.
- **Freelance.** Clients, orders and payments on one board.
- **For games.** An FPS overlay, a game mode that closes chosen apps before you play, save backups, and a finder for leftovers of games you already uninstalled.
- **Computer tools.** A file converter, disk space map, installed programs, hardware info and a task manager.
- **Lumi.** A small assistant in the corner of the window. Ask it in plain words, or press Ctrl+K to search everything.

| | |
|---|---|
| ![Tasks](docs/tasks.jpg) | ![Cleanup](docs/cleanup.jpg) |
| ![Freelance](docs/freelance.jpg) | ![For games](docs/games.jpg) |

The window is available in English and Russian, with Kazakh, Ukrainian, Uzbek, Turkish and Spanish translations in progress. Dark and light themes follow your Windows setting.

## Download

1. Open [the latest release](../../releases/latest) and download `Lunora-Setup-….exe`.
2. Run it. Installation takes about a minute and does not need administrator rights.
3. Lunora updates itself: when a new version is out, it shows a card with what's new and an "Update now" button.

Requires Windows 10 or 11 (64-bit).

### About the Windows warning

Lunora does not have a paid code signing certificate yet, so Windows SmartScreen may say "Windows protected your PC" the first time you run the installer. Click **More info**, then **Run anyway**. Each release lists the SHA-256 of the installer in `latest.json` if you want to check the file.

## Privacy

Lunora reads file names, sizes and dates to suggest a cleanup. It does not open the contents of your files unless you turn that on yourself. Your data stays in `%APPDATA%\Lunora`. An account for moving data between computers is optional, and data is encrypted on your computer before it is sent.

This repository holds installers and release notes only. The source code is not published here.

---

## По-русски

Lunora — помощник для Windows: порядок в Загрузках и на Рабочем столе с отменой, задачи, заметки, привычки, учёба, фриланс, режим для игр и полезные инструменты в одном окне. Всё работает на вашем компьютере, во время беты бесплатно.

**Скачать:** [последний выпуск](../../releases/latest) → `Lunora-Setup-….exe`. Нужна Windows 10 или 11.

У программы пока нет платной подписи, поэтому Windows может показать «Система Windows защитила ваш компьютер». Нажмите «Подробнее» → «Выполнить в любом случае».
