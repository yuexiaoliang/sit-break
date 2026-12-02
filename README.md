<p align="center">
  <img src="docs/design/logo/mark.svg" alt="Sit Break logo" width="72" height="72" />
</p>

# Sit Break · Break Reminders

[![macOS](https://img.shields.io/badge/macOS-12%2B-000000)](https://github.com/yuexiaoliang/sit-break/releases/latest)
[![Windows](https://img.shields.io/badge/Windows-10%2F11-0078d4)](https://github.com/yuexiaoliang/sit-break/releases/latest)
[![Release](https://img.shields.io/github/v/release/yuexiaoliang/sit-break)](https://github.com/yuexiaoliang/sit-break/releases/latest)
[![CI](https://github.com/yuexiaoliang/sit-break/actions/workflows/ci.yml/badge.svg)](https://github.com/yuexiaoliang/sit-break/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

**Work at your own pace, with reminders to get up and move.** Sit Break runs locally in the macOS menu bar or Windows system tray. Use a fixed work/break rhythm or schedules organized by date and time period. During breaks, show your own text and imported local videos.

**English** | [简体中文](README.zh-CN.md)

[Download the latest release](https://github.com/yuexiaoliang/sit-break/releases/latest) · [v0.8.0 release notes](docs/releases/v0.8.0.en.md) · [Try your first break](#try-your-first-break) · [Take short movement breaks](#take-short-movement-breaks) · [Workday break example](docs/schedules.en.md#workday-break-example)

## What's New in v0.8.0

- On macOS, the menu bar shows an icon and a short status over a rounded background that shows the remaining time. Click the item to see the exact countdown.
- Pausing the simple timer freezes the progress. Pausing scheduled reminders changes the icon to a muted bell while the progress continues.

## What's New in v0.7.0

- Move a reminder or break window by dragging its blank space. Move Settings by dragging the title bar.
- Follow a [workday schedule example](docs/schedules.en.md#workday-break-example) with a lunch gap, text reminders, and a round with your own video.

## Scheduled Timer in v0.6.1

- Work and reminders follow the local clock. Select Take a break to start a countdown for the full configured duration. When the break ends, the timer rejoins the schedule at the current time.
- Reopening the app or waking the computer resumes a break that is still in progress or joins the round scheduled for that time. Current progress shows the active break countdown and saved upcoming rounds.

## What's New in v0.5.0

- **A consistent interface:** Settings, the tray panel, break reminders, and the Windows floating timer share controls and a soft plum palette, with light, dark, and system themes.
- **Clear timer modes:** Choose Simple timer or Scheduled timer at the top. Only the selected mode's settings appear. Switching preserves drafts; changes take effect when saved.
- **Local video guidance:** Import a local video for a reminder entry or an individual scheduled round. Use text, video, or both.
- **Compact break windows:** Single-line text uses a smaller window, while long text scrolls independently. Video, the countdown, and the end-break button remain visible.
- **More comfortable settings:** Sidebar navigation, schedule summaries, empty-state guidance, rounded windows, and subtle transitions that respect reduced-motion preferences.

## Interface Preview

These screenshots use sample data and the Chinese interface: light Simple timer on the left, dark Scheduled timer on the right. The app also supports an English interface.

<table>
  <tr>
    <td align="center"><img src="docs/ui-design/app-refresh/timer-mode-simple-light.png" alt="Light Simple timer: 45 minutes of work and a 5-minute break" width="360" /></td>
    <td align="center"><img src="docs/ui-design/app-refresh/timer-mode-scheduled-dark.png" alt="Dark Scheduled timer: enabled schedules and their time periods" width="360" /></td>
  </tr>
</table>

<p align="center">
  <img src="docs/ui-design/app-refresh/reminder-video.png" alt="Break window with a local video, countdown, and instructions" width="624" />
</p>

## Download and Install

Visit the [latest release](https://github.com/yuexiaoliang/sit-break/releases/latest) and choose a file:

| Platform | File | Usage |
| --- | --- | --- |
| macOS | `Sit.Break_<version>_universal.dmg` | Supports Apple Silicon and Intel; open it and drag the app into Applications |
| Windows x64 | `Sit.Break_<version>_x64-setup.exe` | Recommended installer; can install WebView2 when needed |
| Windows x64 | `Sit.Break_<version>_x64_en-US.msi` | MSI installer |
| Windows x64 | `sit-break.exe` | Portable executable; requires WebView2 Runtime to be installed already |

**Compatibility:** macOS 12+ with a system WKWebView supporting WebKit 15.4+; install available system and browser-component updates. Windows 10/11 x64 requires a WebView2 Runtime based on Chromium 108+; keep it updated. Settings, timers, and imported videos work locally without an account. The Windows installer may need an Internet connection to install a missing WebView2 Runtime.

macOS builds use local ad-hoc signing and are not notarized by Apple. Windows installers are not code-signed.

Quit the old version before upgrading. Replacing a regular installation preserves its settings and schedules. `Sit Break Preview` stores its settings and schedules separately from the regular release.

## Getting Started

After launching the app:

- **macOS:** The menu bar shows an icon and a short status. During a countdown, the rounded background fill shrinks from right to left. Click the item to see the exact countdown or open Settings. The app has no Dock icon or desktop floating timer.
- **Windows:** Click the system tray icon or desktop floating timer, then open Settings. The tray icon may be inside the hidden-icons menu.

### Simple Timer

Open Work & breaks, choose Simple timer, set the work and break lengths, and save. The initial defaults are 45 minutes of work and a 5-minute break. Preset buttons provide quick choices. Work lengths must be whole minutes from 1–240; break lengths from 1–60.

When work ends, a reminder appears first. The break countdown starts only after you select Take a break. Choose Snooze if you are not ready. After the break, the next round begins.

### Try your first break

1. Open Settings and choose **Simple timer** under **Work & breaks**.
2. Enter **1 minute** for both work and break. Turn off **Auto-reset when away** for this trial, then select **Save settings**.
3. After about a minute, select **Take a break (1 min)** in the reminder. Stand up and walk a few steps or refill your water bottle while the break window shows the remaining time.
4. The next round starts when the timer reaches zero. Select **End break** to return sooner. After trying it, set the durations and **Auto-reset when away** to your usual preferences.

The screenshot shows the Chinese interface on Windows v0.8.0.

![Sit Break on Windows showing the start of a one-minute break with two activity prompts](docs/screenshots/first-break/windows-countdown.png)

### Take short movement breaks

When your start time varies, use Simple timer to repeat the same work and break lengths.

1. Open Settings and select **Simple timer** under **Work & breaks**. Enter **25 minutes** for work and **2 minutes** for the break.
2. Open **Reminders** and select **Add reminder**. Put both lines below in the same **Reminder tips** field, then select **Save settings**.

   ```text
   Stand up and walk a few steps
   Move your shoulders and upper back
   ```

3. When the reminder appears, select **Take a break (2 min)**. Both activities share the full two minutes from that moment. The next work period starts when the countdown ends.

To begin a fresh work period now, select **Reset** in the menu bar or tray panel. If you keep several reminders, Sit Break picks one entry each time and shows its lines together.

The screenshot shows the Chinese interface of Sit Break v0.8.0 on Windows.

![Sit Break on Windows with a 2:00 countdown and two activities in the same break](docs/screenshots/short-break/windows-countdown.png)

### Scheduled Timer

Choose Scheduled timer on the same page. Use Add schedule or Edit schedules to open the editor, or select Schedules in the sidebar.

1. Name the schedule and choose a one-time date or repeating weekdays.
2. Add time periods with start/end times and default work/break lengths. End times support `24:00`; split overnight periods across two days.
3. Expand Round adjustments (optional) and add only the rounds that need different lengths, break content, or local videos. An empty length inherits the period's default. Each period must fit at least one complete work and break round. If the period is full when you select Add round adjustment, a message appears beside the button.
4. Select Preview schedule to see the full draft from each period's start. Switch to Current progress to see the active round and saved upcoming rounds. Save settings to apply the draft.

| Timer mode | Timing rules | Without an active scheduled period |
| --- | --- | --- |
| Simple timer | Repeat one set of global work/break lengths | Keep using the simple timer |
| Scheduled timer | Schedule work and reminders by local time. Start each confirmed break with its full duration. | Stay idle after any break already in progress ends |

The overview shows enabled schedules and their configuration. Each mode retains its own settings. Edit schedules and the sidebar only navigate; they do not select a timer mode. Sound and reminder content are shared. Auto-reset when away applies to Simple timer.

For example, schedule `09:00–12:00` and `13:30–18:00` on weekdays, leaving lunch unscheduled. Gaps stay quiet. With 55 minutes of work and a five-minute break, opening at 10:20 puts you in round 2. If you start a break at 10:57, it runs until 11:02, then the timer joins round 3. See the [schedule guide](docs/schedules.en.md) for round progression, conflicts, recovery, and sleep behavior.

### Text and Local Videos

Configure reminder tips and guidance in Reminders, or assign content to a specific round in its schedule adjustments.

- Each reminder entry needs text, a video, or both.
- Import local MP4/M4V files through the system file picker. H.264-encoded MP4 is recommended. The app checks playback support; convert incompatible videos and import them again.
- The app stores a copy. Moving or deleting the original does not affect imported guidance. Reimport after editing the source. Canceling or failing an import preserves the previous choice.
- Guidance supports local video files only, without URLs, online content, HTML files, or pasted HTML source.

A round with text or video uses its complete content combination. If neither is configured, it selects a complete global reminder entry at random. Text is displayed as written and can describe multiple activities, while the entire break shares one countdown.

After you start the break, videos loop muted by default. Play/pause, seeking, and sound controls do not change the break countdown. Theme changes and countdown updates preserve playback state. Ending the break stops playback.

## Appearance and Everyday Controls

Choose Light, Dark, or System from the sidebar footer or General settings. Saving applies the appearance across windows. Changing the theme preserves drafts and video playback. System reduced-motion preferences reduce nonessential transitions.

- **Move a window.** Drag the top title bar in Settings. In a reminder or break window, drag the blank space along the edge or between content. The pointer shows a grab cursor in these areas. The next pop-up opens at the bottom right of its screen.
- **Pause and reset:** Simple timer can pause or reset its countdown. Scheduled timer can hide and mute reminders while a break countdown keeps running.
- **Auto-reset when away:** In Simple timer, being away for the break length resets work or dismisses the reminder.
- **Resume after quitting:** Scheduled timer remembers your pause preference on reopening. A break still in progress continues and then rejoins the schedule.
- **Local preferences:** Configure launch at login, sound, and a Chinese or English interface. Windows also supports showing, hiding, and resizing the floating timer.
- **Drafts and shortcuts:** Switching sidebar pages or timer modes preserves drafts. Save with `⌘S` or `Ctrl+S`. `Esc` closes an open dropdown or dialog first.

## Development

Source setup, checks, and release procedures are documented in the [development guide](docs/development.md), maintained in Simplified Chinese.

## License

[MIT](LICENSE)
