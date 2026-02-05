# Playground

Play with productivity: a focused, offline-first dashboard for tasks, habits, notes, and timers.

**Tags**: `productivity`, `dashboard`, `habit-tracker`, `pomodoro`, `localstorage`, `vanilla-js`, `offline-first`

A private, offline-first productivity dashboard with tasks, todos, habits, notes, events, and focus timers. Built as a single-page web app with persistent local storage and profile switching.

## Highlights
- Multi-pane dashboard with quick metrics and calendar
- Tasks + todos with lightweight status tracking
- Habit tracker with weekly streak toggles and 8-week heatmap
- Notes, events, and upcoming event preview
- Focus timer + Zen Mode overlay
- Multiple profiles with per-profile data and themes
- Import/export for a single profile or all profiles
- Fully client-side (no backend required)

## Tech
- HTML + CSS + vanilla JavaScript
- Local storage for persistence
- Custom UI theme system

## Project Structure
- `index.html`
- `productivity.css`
- `productivity.js`

## Run It Locally
1. Open `index.html` in a browser.

That’s it. Everything runs in the browser and data is stored in `localStorage`.

## Usage Notes
- Data is stored per profile under `localStorage` keys prefixed with `prod:<profile>:`. The active profile is stored at `prod:profile`.
- Export creates a JSON file you can import later.
- The “Reset Today” action clears data for the active profile only.

## Customize
- Update theme colors in `productivity.css` under `:root` and the profile theme blocks.
- Tweak default timer values in `productivity.js` (`focusMinutes`, `breakMinutes`).
- Add or remove dashboard cards in `index.html`.

## Screenshots
![Menu](assets/play-navigation.png)
![Dashboard](assets/Widgets.png)
![Zen Mode](assets/zen-mode.png)
