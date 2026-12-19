# FitStreak — Student Fitness & Activity Tracker (IAIB 2026)

**FitStreak** is a browser-based activity tracker built for students who spend long hours in school, tuition, and on screens. It makes daily movement visible, tracks a rolling 7-day active-minutes goal, and provides smart alerts—with **zero login or backend server required**.

- **Live App:** `https://<your-username>.github.io/<your-repo-name>/`
- **Demo Video (2–3 min):** `<your-unlisted-youtube-or-gdrive-link>`

## Mandatory Features (F1–F6)
- **F1 — Add an Entry:** Log Date, Activity, Minutes, and Energy After (1–5) with validation rejecting blank fields, zero/negative/excessive minutes (>1440), and future dates.
- **F2 — Saved History:** View all saved records newest-first, stored persistently in browser `localStorage` across refreshes and restarts.
- **F3 — Edit & Delete:** Update or remove any entry with immediate updates to totals, charts, progress bars, challenges, and alerts.
- **F4 — Filter & Search:** Filter by activity category and date range (`From` / `To`), or search by keyword.
- **F5 — Goal & Dashboard:** Adjustable weekly active-minutes target, rolling 7-day totals (today + previous 6 days), active days count, average energy rating, progress bar, and a toggleable Chart.js bar/doughnut breakdown.
- **F6 — Smart Alerts:** Dynamic alerts including:
  - *"No activity logged for 3 days. Time to move!"* (date-based inactivity detection)
  - *"You’re X minutes short of this week’s goal."*

## Bonus Features
- **Dark Mode by Default** with a Light/Dark toggle saved in `localStorage`.
- **Interactive Sprint Timer** (Stopwatch, 10m Break, 20m Cardio, 30m Sprint) that sends minutes straight to the log form.
- **Weekly Fitness Challenges & XP Leveling** (*30+ Min Power Session*, *3-Sport Explorer*, *5-Day Streak*, *Weekly Target*).
- **One-Tap Quick-Log Presets** for fast logging.

## Tools & Libraries Used
- HTML5, CSS3, and Vanilla JavaScript (single `index.html`)
- [Chart.js v4.4.1](https://www.chartjs.org/) (via CDN)
- Google Fonts (`Inter`)
- Browser `localStorage` (client-side storage; no API keys or secrets)
- AI assistance used during drafting and UI refinement (Gemini)

## How to Run
Open `index.html` in any modern browser, or visit the live GitHub Pages link above. All sample/demo data is fictional only.
