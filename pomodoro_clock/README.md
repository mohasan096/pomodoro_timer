# PomoFlow Pomodoro Clock

PomoFlow is a simple, modern Pomodoro timer that helps you alternate between focused work sessions and breaks. It includes task tracking, customizable timer settings, productivity statistics, and browser-based persistence.

## Features

- **Pomodoro timer** with Focus, Short Break, and Long Break modes
- **Circular progress indicator** with a color theme for each timer mode
- **Start, pause, reset, and skip** controls
- **Task list** with:
  - Estimated Pomodoro count
  - Active task selection
  - Completed-task toggling
  - Completed-task cleanup
  - Automatic Pomodoro progress updates after completed focus sessions
- **Settings** for focus duration, break durations, and long-break interval
- Optional **automatic break and focus starts**
- Adjustable **completion chime volume** using the Web Audio API
- **Productivity analytics** showing today's completed sessions and total focus time
- Saves settings, tasks, active task, and session history in `localStorage`
- Responsive glassmorphism-style interface built with Tailwind CSS

## Run locally

No build step or package installation is required.

1. Open `pomodoro_clock_app.html` in a modern web browser.
2. Add a task and choose its estimated number of Pomodoros.
3. Select the task you want to work on.
4. Click **START** to begin the timer.

For a more reliable local experience, serve the folder with any static web server and open the displayed local URL.

## How to use

1. **Focus:** Work until the focus timer ends.
2. **Break:** The app switches to a short break, or to a long break after the configured number of focus sessions.
3. **Task progress:** The active task's completed Pomodoro count increases when a focus session finishes.
4. **Analytics:** Open **Analytics** to view completed focus sessions and total focus minutes for the current day.
5. **Customize:** Open **Settings**, update the durations or automation options, and click **Save & Apply**.

You can also switch modes manually, skip the current session, or reset the current timer at any time.

## Default settings

| Setting             |                Default |
| ------------------- | ---------------------: |
| Focus               |             25 minutes |
| Short break         |              5 minutes |
| Long break          |             15 minutes |
| Long-break interval | Every 4 focus sessions |
| Auto-start breaks   |                    Off |
| Auto-start focus    |                    Off |
| Alarm volume        |                    80% |

## Technologies

- HTML5, CSS, and vanilla JavaScript
- [Tailwind CSS](https://tailwindcss.com/) via CDN
- [Font Awesome](https://fontawesome.com/) via CDN
- Google Fonts: Inter and JetBrains Mono
- Browser `localStorage` for saved application data
- Web Audio API for the session-completion chime

## Project structure

```text
pomodoro_clock/
|-- pomodoro_clock_app.html
`-- README.md
```

## Notes

- An internet connection is needed when opening the page for the first time if the browser has not cached the CDN resources.
- Saved tasks, settings, and statistics are stored only in the current browser profile. Clearing site data removes them.
- Audio playback may require a user interaction before the browser allows the completion chime to play.
