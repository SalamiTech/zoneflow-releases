<p align="center">
  <img src="screenshots/app-icon.webp" width="112" alt="ZoneFlow app icon">
</p>

<h1 align="center">ZoneFlow</h1>

<p align="center">
  <strong>Your focus, protected.</strong><br>
  A free, native focus app for macOS — not just a timer, a complete focus system.
</p>

<p align="center">
  <a href="https://github.com/SalamiTech/zoneflow-releases/releases/latest/download/ZoneFlow-macOS.dmg"><strong>Download for macOS</strong></a>
  &nbsp;·&nbsp;
  <a href="https://zoneflow.co">Website</a>
  &nbsp;·&nbsp;
  <a href="https://zoneflow.co/changelog">Changelog</a>
  &nbsp;·&nbsp;
  <a href="USER_GUIDE.md">User guide</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/SalamiTech/zoneflow-releases/issues">Report a bug</a>
</p>

<p align="center">
  <img alt="Latest release" src="https://img.shields.io/github/v/release/SalamiTech/zoneflow-releases?label=latest&color=4F8CFF">
  <img alt="macOS 14+" src="https://img.shields.io/badge/macOS-14%2B-4F8CFF">
  <img alt="Apple Silicon and Intel" src="https://img.shields.io/badge/Apple%20Silicon%20%26%20Intel-universal-4F8CFF">
  <img alt="Free" src="https://img.shields.io/badge/price-free-4F8CFF">
</p>

<p align="center">
  <img src="screenshots/timer.webp" width="820" alt="ZoneFlow timer with Focus Shield active">
</p>

---

## Why ZoneFlow

Most focus timers count down a clock. ZoneFlow changes your environment: when a session starts,
distractions are silenced, your tools stay within reach, and everything that came in while you were
focused waits for your break. Over time it learns what breaks your flow — and helps you protect it.

- **Native.** Built in SwiftUI with Apple's own frameworks — no Electron, no web views. Lives in your menu bar.
- **Private by default.** Works fully offline with no account. Sign in only if you want sync or Focus Rooms.
- **Free.** No ads, no subscriptions, no paywalls.

## Features

### Focus Shield
Do Not Disturb turns on automatically when a session starts. Only the apps you allow get through, and
every silenced notification is queued for your break. Each workspace can have its own allowlist.

### Know what breaks your flow
ZoneFlow notices app switches during a session and turns them into patterns: which apps derail you,
when you focus best, and suggestions to stay in the zone.

### Focus together — Focus Rooms
Create a room, share the code, and focus alongside friends or teammates with a synced timer, live
presence and group stats. Discord Rich Presence lets your server see you're locked in.

### Focus Score, streaks and badges
A Focus Score from 0–100 tracks consistency, completion rate and break habits. Earn badges, complete
daily and weekly challenges, and keep your streak going.

### Smart Breaks
Guided breathing, desk stretches, hydration and eye-rest prompts, plus ambient soundscapes — or let
Spotify play your focus playlist.

### And the essentials
- **Menu bar timer** — always-visible countdown with quick controls
- **Tasks and workspaces** — colour-coded workspaces, per-workspace timer durations
- **Quick Capture** — save an idea mid-session with <kbd>⌘</kbd><kbd>⇧</kbd><kbd>N</kbd>
- **Focus Gate** — a full-screen summary with your score when a session ends
- **Calendar blocking** — optional "Focus Time" events in your calendar
- **Account sync** — tasks, workspaces, ideas, alerts and timer settings across devices
- **Keyboard shortcuts**, **CSV export**, **light and dark mode**

### Integrations
Spotify · Apple Music · Discord · Notion · GitHub · Linear · Apple Calendar · Apple Notes · Apple Reminders

## Screenshots

| Tasks | Stats | Focus Score |
|:---:|:---:|:---:|
| <img src="screenshots/tasks.webp" alt="Tasks and workspaces"> | <img src="screenshots/stats.webp" alt="Statistics with 7-day chart"> | <img src="screenshots/focusscores.webp" alt="Focus Score breakdown"> |
| **Focus Rooms** | **Badges** | **Smart Breaks** |
| <img src="screenshots/rooms.webp" alt="Focus Rooms group session"> | <img src="screenshots/badges.webp" alt="Badges and challenges"> | <img src="screenshots/breaks.webp" alt="Smart Breaks and soundscapes"> |
| **Menu bar** | **Settings** | |
| <img src="screenshots/menubar.webp" alt="Menu bar popover"> | <img src="screenshots/settings.webp" alt="Settings and integrations"> | |

## Install

### Download (recommended)

1. Download **[ZoneFlow-macOS.dmg](https://github.com/SalamiTech/zoneflow-releases/releases/latest/download/ZoneFlow-macOS.dmg)**.
2. Open it and drag **ZoneFlow** into **Applications**.
3. ZoneFlow isn't notarized by Apple yet, so the first launch needs one extra step: open ZoneFlow,
   click **Cancel** on the warning, then go to **System Settings → Privacy & Security** and click
   **Open Anyway**. You only do this once.

### One-line install

Prefer Terminal? This downloads the latest release, verifies its checksum against this repository,
installs it to Applications and opens it — no warning prompt
([read the script](https://zoneflow.co/install.sh)):

```bash
curl -fsSL https://zoneflow.co/install.sh | bash
```

### Verify a download

Every release lists the DMG's SHA-256 checksum in its notes:

```bash
shasum -a 256 ~/Downloads/ZoneFlow-macOS.dmg
```

### Coming from FocusFlow?

ZoneFlow is the new name for FocusFlow. Your tasks, stats and settings move over automatically the
first time you open ZoneFlow.

## Platforms

| Platform | Status |
|---|---|
| macOS 14+ (Apple Silicon & Intel) | ✅ Available |
| Windows 10/11 | 🧪 Beta |
| iOS / iPadOS | Coming soon |
| Apple Watch | Coming soon |

Want to know when a platform launches? Join the waitlist at [zoneflow.co](https://zoneflow.co).

## Privacy

- No account needed — everything works locally.
- With an account, your focus data (tasks, sessions, stats, rooms) is stored in Supabase so it can sync.
- Integration tokens (Spotify, Notion, GitHub, Linear) stay on your device in the Keychain.
- Calendar and Reminders are read on your device only.
- Delete your account and all synced data any time from **Settings → Account** or [zoneflow.co/profile](https://zoneflow.co/profile).

Full policy: [zoneflow.co/privacy](https://zoneflow.co/privacy).

## Feedback & support

- Found a bug or have an idea? [Open an issue](https://github.com/SalamiTech/zoneflow-releases/issues).
- New to ZoneFlow? Start with the [user guide](USER_GUIDE.md).
- ZoneFlow is free and built by one developer. If it helps you focus, you can
  [buy me a coffee](https://buymeacoffee.com/CodeSal) ☕

---

<p align="center"><sub>This repository hosts ZoneFlow's official releases, release notes and user documentation.</sub></p>
