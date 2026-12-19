# My Calendar

A cute, private desktop calendar for Windows.

**Download:** https://harsha-creator735.github.io/my-calendar-download/

<!-- Add your screenshots here, for example:
![Calendar](screenshots/calendar.png)
![Day pop-up with a doodle](screenshots/popup.png)
![Journal lock screen](screenshots/journal.png)
-->

## Features

- **Events** with times, shown on the date
- **20 animated doodles**: pick one for each day, and the date takes its colour
- **Private journal** with text, pictures and videos, locked with your own password
- **Music for each day**: your own uploaded songs, played when you open the date
- **Monthly themes** and a picture of your choice for every month and year
- **Search** by date, or jump to a day that has a journal
- **Backup and restore** in one file
- **Mini timer**, "thought of the day" and an optional start with Windows
- **Updates** from the menu (☰ → Update)

## Privacy

There are no accounts and no servers. Everything is stored on your own computer.
The journal is encrypted on the device (PBKDF2 key derivation + AES-GCM).
**The journal password cannot be reset.** If you forget it, nobody can open your journal, so use Backup and remember your password.

## Install (Windows)

1. Download `MyCalendar-Setup-<version>.exe` from the [latest release](https://github.com/harsha-creator735/my-calendar-download/releases/latest).
2. Run it. If Windows shows "Windows protected your PC", click **More info → Run anyway**. The app is not code-signed yet.
3. Open **My Calendar** from the Start menu.

## Built with

Electron, React 19, TypeScript, Vite (electron-vite), electron-builder, electron-updater, IndexedDB and the Web Crypto API.

## Run from source

```bash
npm install
npx install-electron   # downloads the Electron binary, if needed
npm run dev            # start the app while developing
npm run dist           # build the Windows installer into dist/
```

## Releasing a new version

1. Raise `"version"` in `package.json` (for example `1.0.1`).
2. Run `npm run dist`.
3. Create a GitHub release with the tag `v1.0.1` and upload the `.exe`, the `.blockmap` and `latest.yml`.

## Data location

Your data lives in `C:\Users\<name>\AppData\Roaming\My Calendar`. Uninstalling the app keeps it, so use Backup if you want a copy.
