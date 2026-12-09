<p align="center">
  <img src="assets/icon.png" width="96" height="96" alt="CommandOS icon">
</p>

<h1 align="center">CommandOS</h1>

<p align="center">
  Save the terminal commands you run every day and launch them with one click.<br>
  Free desktop app for macOS and Windows.
</p>

<p align="center">
  <a href="https://github.com/Caliman-Nicolae/CommandOS-releases/releases/latest"><b>Download the latest release</b></a>
</p>

<!-- Screenshot: add assets/screenshot.png, then uncomment this block.
<p align="center">
  <img src="assets/screenshot.png" width="860" alt="CommandOS main window: scripts in folders on the left, the selected script with its parameters and live output on the right">
</p>
-->

---

## Why

Every project has a handful of commands you type over and over: start the dev
server, run the migrations, download a video, deploy a build. CommandOS keeps
them in one place, organised in folders, ready to run. No more digging through
shell history or sticky notes.

## Features

- **One click to run.** Save any shell command or multi-line script and run it
  with a button or <kbd>⌘R</kbd> / <kbd>Ctrl+R</kbd>.
- **A real terminal.** Output streams live with colours, and you can type into
  scripts that ask questions. CommandOS notices when a script is waiting for input.
- **Parameters.** Define values like `URL=` or `PORT=` once, edit them right next to the
  script, or have CommandOS ask for them on every run.
- **Folders and favourites.** Group scripts in nested folders, drag to reorder,
  search by name or command, and star the ones you use most.
- **Menu bar and system tray.** Starred scripts can be started, stopped,
  restarted, and checked from the macOS menu bar or the Windows tray, even with
  the window closed.
- **Notifications.** Get notified when a script finishes or fails, or only when
  it fails.
- **Working folders.** Run a script inside a project folder. CommandOS spots
  `package.json` scripts and suggests them.
- **Local servers.** When a script prints a `localhost` address, an *Open* button
  appears so you can jump to it in your browser.
- **Starts with your computer** (optional) and **updates itself** in the
  background, waiting until no scripts are running.

## Install

Go to the [latest release](https://github.com/Caliman-Nicolae/CommandOS-releases/releases/latest)
and download the file for your system.

| System | File | Notes |
| --- | --- | --- |
| **macOS**, Apple Silicon and Intel | `.dmg` | Signed and notarized by Apple. Open the `.dmg` and drag CommandOS into Applications. |
| **Windows** 10 / 11 | `.msi` | The installer is not code-signed yet. If Windows SmartScreen warns you, choose **More info → Run anyway**. |

After the first install, new versions arrive automatically. You can turn this off
in **Settings**, then check for updates and install them by hand.

## Keyboard shortcuts

| Action | macOS | Windows |
| --- | --- | --- |
| Run the selected script (restart if it is running) | <kbd>⌘R</kbd> | <kbd>Ctrl+R</kbd> |
| Stop | <kbd>⌘.</kbd> | <kbd>Ctrl+.</kbd> |
| Clear the output | <kbd>⌘K</kbd> | <kbd>Ctrl+K</kbd> |
| Search the output | <kbd>⌘F</kbd> | <kbd>Ctrl+F</kbd> |

## Your data

CommandOS has no account and no cloud. Your scripts stay on your computer in one
JSON file:

- **macOS:** `~/Library/Application Support/com.commandos.app/config.json`
- **Windows:** `%APPDATA%\com.commandos.app\config.json`

Back this file up, or copy it to another computer to take your scripts with you.
The only time the app goes online by itself is to check this repository for updates.

## Feedback

Found a bug or have an idea? [Open an issue](https://github.com/Caliman-Nicolae/CommandOS-releases/issues).
Say which system you use and, for a bug, what you expected to happen.

---

CommandOS is free. I built it for my own daily work and hope it saves you some
typing too.
