# FitStreak — Interactive Fitness & Activity Tracker (IAIB 2026)

**FitStreak** is a browser-based, mobile-responsive fitness and activity tracker designed for students who spend long hours at school, in tuition, and on screens. It makes daily movement visible, tracks a rolling 7-day active-minutes goal, and encourages consistency with smart alerts, interactive sprint timers, and gamified XP challenges—all with **no login or backend required**.

---

## Live Demo & Submission Links
- **Live App:** `https://<your-username>.github.io/<repo-name>/`
- **GitHub Repository:** `https://github.com/<your-username>/<repo-name>`
- **Explanation Video (2–3 mins):** *(Add your Unlisted YouTube or Google Drive link here)*

---

## Six Mandatory Features (F1–F6)

- **F1 — Add an Entry & Validation:** Log Date, Activity (`Walking`, `Cycling`, `Sports`, `Running / Jogging`, `Stretching / Yoga`, `Other`), Active Minutes, and Energy After (`1–5`). Validates all inputs and rejects blank fields, zero/negative/excessive minutes (`> 1440`), and future or invalid dates.
- **F2 — Saved History (`localStorage`):** Displays all saved records newest-first. All data persists across browser refreshes and restarts using browser `localStorage` with zero account or server required.
- **F3 — Edit & Delete:** Update or remove any record with immediate recalculation of KPI totals, Chart.js visualizations, weekly progress bar, streak badges, XP, and smart alerts.
- **F4 — Filter & Search:** Filter activity history by category, date range (`From Date` / `To Date`), and live keyword search.
- **F5 — Goal & Dashboard:** Configurable weekly active-minutes target, rolling 7-day total (today + prior 6 days), active days count, average energy rating, progress bar, and a toggleable **Bar / Doughnut** Chart.js breakdown.
- **F6 — Smart Alerts:** Dynamic alerts that update instantly when data changes:
  1. **Date-based inactivity alert:** *"No activity logged for 3 days. Time to move!"*
  2. **Weekly target alert:** *"You’re X minutes short of this week’s goal."* (switches to a celebration message when met).

---

## Optional Bonus Features
- **Dark Mode Default & Theme Toggle:** Sticky app-shell UI with a light/dark mode switch saved in `localStorage`.
- **Interactive Workout Sprint Timer:** Stopwatch and countdown modes (`10m Break`, `20m Cardio`, `30m Sprint`) that send logged minutes directly to the entry form.
- **Weekly Fitness Challenges & XP System:** Earn XP from workouts and complete 4 auto-tracked challenges (*30+ Min Power Session*, *3-Sport Explorer*, *5-Day Streak*, *Weekly Target*).
- **One-Tap Quick-Log Presets:** Pre-fill common activities (`+15m Walk`, `+30m Cycle`, `+45m Sports`, `+15m Yoga`) in one click.

---

## Tools, Libraries & AI Used
- **HTML5, CSS3 & Vanilla JavaScript** (single-file responsive architecture: `index.html`)
- **[Chart.js v4.4.1](https://www.chartjs.org/)** (via CDN) for interactive bar and doughnut charts
- **Google Fonts (`Inter`)** for typography
- **Browser `localStorage`** for client-side offline persistence
- **GitHub Pages** for free static web hosting
- **Gemini** (AI assistant) used for drafting code, UI refinement, and documentation

---

## Screenshots
- **Desktop View:** *(Add screenshot `screenshots/desktop.png` here)*
- **Mobile View (375px):** *(Add screenshot `screenshots/mobile.png` here)*

---

## Privacy & Sample Data Notice
This app runs 100% in the browser. It contains **no API keys, passwords, or secrets**, and all demo/preloaded entries use **fictional sample data only**.