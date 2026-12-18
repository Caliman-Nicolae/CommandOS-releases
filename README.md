<p align="center">
  <img src="assets/icon.png" width="84" height="84" alt="">
</p>

<h1 align="center">CommandOS</h1>

<p align="center">
  Save the commands you use every day. Run them from your desktop.<br>
  Keep each script with its project folder, parameters and terminal output.
</p>

<p align="center">
  <a href="https://github.com/Caliman-Nicolae/CommandOS-releases/releases/latest"><strong>Download for macOS or Windows</strong></a>
  &nbsp; · &nbsp;
  <a href="#install">Install</a>
  &nbsp; · &nbsp;
  <a href="https://github.com/Caliman-Nicolae/CommandOS-releases/issues">Report an issue</a>
</p>

## Workflow preview

Run lint, tests and build in sequence. If the tests fail, CommandOS skips the build. Fix the issue and retry from step two without running lint again.

![CommandOS runs release checks. Lint passes, tests fail and the build is skipped. Retrying from Tests completes the build. Run history shows both attempts.](assets/commandos-demo.gif)

*This 16-second demo uses a sample project and previews the upcoming workflow interface. Workflows and run history are not included in v1.0.13.*

## What you can do today

- **Launch a project.** Save a command like `pnpm dev`, choose its working folder and start it with one click. Open the local server from its address in the output.
- **Reuse a script.** Save defaults for parameters like `PORT` or `URL`, or have CommandOS ask for a value each time.
- **Work in a live terminal.** Follow output, answer prompts and search the log. Choose whether to receive notifications for failures or all completed runs.
- **Keep favourites close.** Organise scripts in folders, then start, stop or restart favourites from the macOS menu bar or Windows system tray.

## Install

Choose an installer under **Assets** on the [latest release](https://github.com/Caliman-Nicolae/CommandOS-releases/releases/latest).

| Platform | Installer | Getting started |
| --- | --- | --- |
| macOS · Apple silicon and Intel | Universal `.dmg` | Open the disk image and drag CommandOS into Applications. |
| Windows 10 or 11 · x64 | `.msi` or `-setup.exe` | Choose one installer and follow the prompts. |

CommandOS checks for updates automatically and waits for running scripts to finish before installing. You can change this in **Settings**.

## Keyboard shortcuts

| Action | macOS | Windows |
| --- | --- | --- |
| Run or restart the selected script | <kbd>⌘R</kbd> | <kbd>Ctrl+R</kbd> |
| Stop | <kbd>⌘.</kbd> | <kbd>Ctrl+.</kbd> |
| Clear output | <kbd>⌘K</kbd> | <kbd>Ctrl+K</kbd> |
| Search output | <kbd>⌘F</kbd> | <kbd>Ctrl+F</kbd> |

## Local data

Your saved scripts and parameters stay on your computer. To back them up or move them to another computer, copy the configuration file.

- **macOS** — `~/Library/Application Support/com.commandos.app/config.json`
- **Windows** — `%APPDATA%\com.commandos.app\config.json`

Keep this file private. It can contain saved parameter values. Commands run with your user permissions, so review unfamiliar scripts before running them.

CommandOS contacts GitHub to check for updates. In the upcoming Pro edition, Creem handles checkout and verifies licenses. Your scripts can also make their own network requests.

## Feedback

[Open an issue](https://github.com/Caliman-Nicolae/CommandOS-releases/issues) with your operating system, CommandOS version and what you expected to happen. Remove secrets and private paths from screenshots or logs before sharing.
