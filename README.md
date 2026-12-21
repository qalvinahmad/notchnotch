<p align="center"><img src="media/icon.png" width="128" alt="NotchNotch icon"></p>

<h1 align="center">NotchNotch</h1>

<p align="center">A macOS menu bar app that turns the MacBook notch into a small command center.<br>
<a href="https://notch-notch.vercel.app">Website</a></p>

<p align="center"><img src="media/promo.gif" width="720" alt="NotchNotch landing page tour"></p>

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
- **File shelf, clipboard manager, media player** and volume, brightness and battery HUDs.

## Screenshots

These come from the product landing page.

| | |
|---|---|
| ![Landing page hero](media/previews/01-landing-hero.png) | ![Feature section](media/previews/02-landing-features.png) |
| ![Mobile layout](media/previews/03-landing-mobile.png) | ![Tablet layout](media/previews/04-landing-tablet.png) |
| ![Feature cards](media/previews/05-feature-cards.png) | ![Download call to action](media/previews/06-download-cta.png) |

A short video is also available: [media/promo.mp4](media/promo.mp4).

## Tech stack

| Part | Stack |
|---|---|
| App | Swift, SwiftUI and AppKit, Vision (OCR), Keychain, macOS 14+ |
| Native core | Rust, linked as a static library (process and port scanning, markdown parsing, keep-awake) |
| Backend | Blueprin API (accounts, agents, chat sessions) |
| Landing page | Next.js, React, TypeScript, hosted on Vercel |

## Credits

NotchNotch builds on the open-source NotchNotch macOS app by Jordy Spruit (MIT license). The shelf, basket, clipboard manager, media player and system HUDs come from that base. The agent, system, ports, Today, AI-on-copy, ambient light and Rust core features were added in this project.

## License

The original NotchNotch base is MIT-licensed, © Jordy Spruit. This showcase holds only images and documentation.
