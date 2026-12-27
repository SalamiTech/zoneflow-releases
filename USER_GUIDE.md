# ZoneFlow User Guide

A quick guide to getting the most out of ZoneFlow.

---

## Getting Started

When you first open ZoneFlow, you'll go through a short onboarding:

1. **Enter your name** — this personalizes your experience
2. **Create workspaces** — add one for each project or role (e.g. "Work", "Side Project", "Study"). Pick a colour for each
3. **Alerts** (macOS) — optional recurring reminders
4. **Permissions** — every item is optional and can be skipped:
   - **Notifications** — session, break and alert reminders
   - **Calendar** — import events as alerts and block focus time
   - **Accessibility** (macOS) — lets the AI-limit hotkeys (`⌥⇧L` / `⌥⇧M`) work while another app is in front. "Open Settings" jumps to System Settings > Privacy & Security > Accessibility; turn ZoneFlow on there
   - **Do Not Disturb** — see [Setting Up Do Not Disturb Shortcuts](#setting-up-do-not-disturb-shortcuts)
5. **You're ready** — hit "Get Started" and you'll land on the Timer

### Coming from FocusFlow

ZoneFlow is the new name for FocusFlow. On first launch on a Mac, ZoneFlow copies your data from
`~/Library/Application Support/FocusFlow` and your preferences from the old app automatically (the old
copy is left untouched). A few things can't move over because they're tied to the old app identity:

- **Integration tokens** (Notion, GitHub, Linear, Spotify) — usually still readable; if macOS asks, allow access, otherwise reconnect once
- **iCloud sync** starts fresh under the new app
- **Widgets** need to be re-added
- **iPhone** — ZoneFlow is a new app on iOS, so set it up again

### Setting Up Do Not Disturb Shortcuts

macOS doesn't let apps toggle Do Not Disturb directly, so Focus Shield runs two Shortcuts that you
create once. The names must match exactly.

1. Open the **Shortcuts** app
2. Choose **File > New Shortcut** (`⌘N`)
3. Click the title at the top and rename it to **`ZoneFlow DND On`**
4. In the action search on the right, type **Set Focus** and drag the **Set Focus** action into the shortcut
5. Set it to **Turn Do Not Disturb On** (leave "until" as **Turned Off**)
6. Close the window (it saves automatically)
7. Repeat steps 2–6 for a shortcut named **`ZoneFlow DND Off`**, setting the action to **Turn Do Not Disturb Off**
8. Quit and reopen ZoneFlow (it looks for the shortcuts at launch), then enable
   **Settings > Focus Shield > Auto-activate Do Not Disturb**

To check them from Terminal: `shortcuts run "ZoneFlow DND On"` and `shortcuts run "ZoneFlow DND Off"`.

**iPhone:** open **Settings > Focus**, pick a Focus (e.g. Work), tap **Add Filter**, choose
**ZoneFlow**, and keep **Activate Focus Shield** on. Turning that Focus on then starts Focus Shield.

---

## Timer

The timer is the heart of ZoneFlow. It uses the **Pomodoro technique** — focused work sessions separated by short breaks.

### How It Works

1. **Focus** (default: 15 min) — deep work time. No distractions
2. **Break** (default: 5 min) — step away, stretch, hydrate
3. **Long Break** (default: 15 min) — after 4 focus sessions, take a longer rest

The timer auto-cycles: Focus → Break → Focus → Break → ... → Long Break → repeat.

### Controls

| Button | What it does |
|--------|-------------|
| **Start** | Begin the current session |
| **Pause** | Pause the countdown |
| **Reset** | Stop and reset to the beginning |
| **Skip** | Skip to the next session type |

### Menu Bar (macOS)

ZoneFlow lives in your menu bar. You'll see:
- A brain icon when idle
- A countdown timer when running (e.g. `12:34`)
- Click it to open the quick-access popover with controls and today's stats

### Keyboard Shortcuts (macOS)

| Shortcut | Action |
|----------|--------|
| `Space` | Start or pause the timer |
| `Cmd+S` | Skip to next session |
| `Escape` | Reset the timer |

---

## Tasks

Manage your to-do list organized by workspace.

### Adding Tasks

1. Select a workspace from the dropdown
2. Type your task in the text field
3. Press Enter — the task is added to the selected workspace

**Shortcut:** `Cmd+N` jumps straight to the new task field.

### Managing Tasks

- **Complete** — click the checkbox to mark a task as done
- **Delete** — hover over a task and click the delete button (macOS) or swipe left (iOS)
- **Filter** — use the All / Active / Done pills to filter your view

### Workspaces

Workspaces are colour-coded containers for your tasks. Use them to separate different projects or areas of your life:

- **Work** — meetings, deadlines, deliverables
- **Personal** — errands, health, finance
- **Study** — courses, reading, practice

Switch between workspaces using the pills at the top of the Tasks view. Tasks are always scoped to the selected workspace.

---

## Stats

Track your productivity over time.

### Daily Stats

- **Sessions** — how many focus sessions you completed today
- **Focus Time** — total minutes spent in focus mode
- **Tasks Done** — tasks you checked off today
- **Streak** — consecutive days with 4+ focus sessions

### Weekly Chart

The 7-day bar chart shows your daily focus sessions at a glance. The dotted line is your daily goal (4 sessions by default).

### Tips

- Aim for consistency over intensity — a 5-day streak of 4 sessions beats one day of 12
- Check your stats at the end of each week to spot patterns
- Your best productivity hours will become obvious over time

---

## Alerts

Set up recurring reminders for things outside your focus sessions.

### Creating an Alert

1. Go to the Alerts tab
2. Click "Add Alert"
3. Set a name (e.g. "Daily Standup")
4. Pick an icon
5. Set the start and end time
6. Toggle it on

Alerts fire as notifications at the scheduled time, with a warning 15 minutes before.

### Calendar Sync

ZoneFlow can import today's events from your Apple Calendar (which includes Google Calendar and Outlook if synced to your Mac). Imported events appear as alerts with a calendar icon.

### Snooze

When an alert notification appears, you can snooze it for 5 minutes.

---

## Settings

### Timer Durations

Customise your session lengths:

| Setting | Default | Range |
|---------|---------|-------|
| Focus Duration | 15 min | 5–60 min |
| Break Duration | 5 min | 1–30 min |
| Long Break Duration | 15 min | 5–60 min |
| Sessions Before Long Break | 4 | 2–10 |

### Appearance

- **Theme** — choose System (follows macOS/iOS), Light, or Dark
- The app defaults to dark mode

### Sound

Toggle sound effects on/off for timer transitions.

### Daily Reset

When enabled, completed tasks are cleared at the start of each new day, giving you a fresh list.

### Export

Export your data as CSV files:
- **Export Stats** — daily session data
- **Export Tasks** — all tasks with status and timestamps
- **Export All** — everything in one file

### Updates (macOS)

- **Check for Updates** — manually check for a new version
- **Automatically check** — the app checks periodically and notifies you when an update is available

---

## iCloud Sync

ZoneFlow syncs your data across your Mac and iPhone automatically via iCloud.

### What Syncs

- Tasks and workspaces
- Stats and streaks
- Timer configuration
- Timer state (start a session on Mac, see it counting down on iPhone)
- Settings and alerts

### Requirements

- Both devices signed into the same iCloud account
- iCloud Drive enabled in System Settings

### How It Works

Changes sync within a few seconds. If you start a focus session on your Mac and walk away, your iPhone will show the active timer. When the session completes on your Mac, your iPhone gets a notification.

---

## iOS App

The iOS companion app has the same core features in a touch-friendly layout:

- **Timer tab** — full-screen timer with large ring and touch controls
- **Tasks tab** — workspace pills, swipe-to-delete
- **Stats tab** — stat cards + weekly chart
- **Settings tab** — same options as macOS

The first time you open the iOS app, you'll go through the same onboarding flow. If you've already set up on Mac and iCloud sync is working, your workspaces and settings will appear automatically.

---

## Tips for Better Focus

1. **Start small** — begin with 15-minute focus sessions. Increase as you build the habit
2. **Actually take breaks** — breaks aren't optional. Walk away from the screen
3. **One task per session** — pick a single task before you hit Start
4. **Close distractions** — quit Slack, close social media tabs, put your phone face-down
5. **Use workspaces** — separating work from personal reduces mental clutter
6. **Track your streak** — the streak counter is surprisingly motivating
7. **Review weekly** — check your stats every Sunday. Patterns will emerge

---

## Troubleshooting

**Timer notifications not showing (macOS)**
Go to System Settings > Notifications > ZoneFlow and enable "Allow Notifications" with Banners.

**App not in menu bar**
ZoneFlow runs as a menu bar app. Look for the brain icon in the top-right of your screen. If it's not there, open ZoneFlow from /Applications.

**iCloud sync delayed**
Give it a few seconds. If data isn't syncing, check that both devices are online and signed into the same iCloud account.

**Tasks appearing in wrong workspace**
Make sure you've selected the correct workspace from the dropdown before adding a task.
