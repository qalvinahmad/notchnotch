<p align="center"><img src="media/icon.png" width="128" alt="NotchNotch icon"></p>

<h1 align="center">NotchNotch</h1>

<p align="center">A macOS menu bar app that turns the MacBook notch into a small command center.<br>
<a href="https://notch-notch.vercel.app">Website</a></p>

<p align="center"><img src="media/promo.gif" width="720" alt="NotchNotch tour"></p>

> This is a public showcase. The source code is kept in a private repository.

## What it does

NotchNotch is a native macOS 14+ app that lives around the camera notch, or as a floating island on Macs without one. Hover over it to open panels; while it is closed, it shows short notifications.

- **Agent tab:** sign in with a Blueprin account and chat with Blu AI agents, in sync with the web app. It also shows run, approval and deadline counters.
- **System tab:** live CPU, GPU, RAM and SSD trends, plus running apps and background processes.
- **Ports tab:** active, inactive and closed listening ports.
- **Today:** agenda, daily schedule, water tracker, timer, stopwatch and pomodoro.
- **AI on copy:** after you copy text, quick actions to summarize, fix, rewrite, translate or explain it.
- **Notch notifications** for copied text, ports, disk and network changes, and agent replies.
- **Ambient light:** album-art colors glow from the notch edges in time with the music.
- **Customization:** island size, radius and motion style, all with a live preview. Respects Reduce Motion. Available in English and Indonesian.
- **Tools grid:** work mode, schedule, clock, weather, dictation, devices, reminders, notes, expenses, app uninstaller, mirror and Find My.
- **Dictation** with a shortcut, shown live in the notch, using on-device Apple speech or other engines.
- **File shelf, clipboard manager, media player** and volume, brightness and battery HUDs.

## Screenshots

The notch panels, running on a MacBook. The interface is shown in Indonesian; English is also available. Private text is blurred.

| | |
|---|---|
| ![Agent tab](media/previews/01-agent.png) | ![Today tab](media/previews/02-today.png) |
| ![System tab](media/previews/03-system.png) | ![Ports tab](media/previews/04-ports.png) |
| ![Tools grid](media/previews/05-tools.png) | ![Clipboard manager](media/previews/06-clipboard.png) |
| ![File shelf](media/previews/07-shelf.png) | ![Dictation in the notch](media/previews/08-dictation.png) |

Settings window:

| | |
|---|---|
| ![Notch customization with live preview](media/previews/09-notch-customization.png) | ![Display mode](media/previews/10-settings-appearance.png) |
| ![Volume and battery HUDs](media/previews/11-settings-huds.png) | ![Dictation settings](media/previews/12-settings-dictation.png) |

Landing page:

![Landing page](media/landing-page.png)

A short video is also available: [media/promo.mp4](media/promo.mp4).

## Tech stack

| Part | Stack |
|---|---|
| App | Swift, SwiftUI and AppKit, Vision (OCR), Keychain, macOS 14+ |
| Native core | Rust, linked as a static library (process and port scanning, markdown parsing, keep-awake) |
| Backend | Blueprin API (accounts, agents, chat sessions) |
| Landing page | Next.js, React, TypeScript, hosted on Vercel |

## Documentation

- [Documentation](docs/README.md): features, platforms and how to try it
- [Changelog](CHANGELOG.md): what changed and when

## Source code

The source code is kept in a **private repository**. It is available on request for hiring and
client reviews.

<p align="center"><img src="assets/source/private-repo.png" width="760" alt="Private repository on GitHub" /><br><sub>The private repository on GitHub.</sub></p>

## Credits

NotchNotch builds on the open-source NotchNotch macOS app by Jordy Spruit (MIT license). The shelf, basket, clipboard manager, media player and system HUDs come from that base. The agent, system, ports, Today, AI-on-copy, ambient light and Rust core features were added in this project.

## License

The original NotchNotch base is MIT-licensed, © Jordy Spruit. This showcase holds only images and documentation.
