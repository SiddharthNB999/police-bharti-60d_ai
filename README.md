<div align="center">

<img src="icons/icon.svg" width="96" alt="App icon" />

# Police Bharti 60-Day Training Tracker

**A day-by-day physical training companion for Maharashtra Police Bharti: 1600 m, 100 m and 7.50 kg shot put.**

[![Check](https://github.com/SiddharthNB999/police-bharti-60d_ai/actions/workflows/check.yml/badge.svg)](https://github.com/SiddharthNB999/police-bharti-60d_ai/actions/workflows/check.yml)
![HTML](https://img.shields.io/badge/stack-HTML%20%7C%20CSS%20%7C%20JavaScript-10b981)
![No build step](https://img.shields.io/badge/build-none%20required-0f1623)

[Features](#features) · [Screenshots](#screenshots) · [Quick start](#quick-start) · [Privacy](#data-and-privacy) · [Contributing](CONTRIBUTING.md)

</div>

---

## Features

| Area | What you get |
| --- | --- |
| **60-day plan** | Sequential days that unlock one at a time, grouped into training phases |
| **Daily workout** | Mark exercises done, modified or skipped, with actual results and notes |
| **Exercise library** | 24 core and 8 recovery exercises, each with a detailed guide |
| **Nutrition** | Indian 7-meal checklist with calorie and macro totals |
| **Readiness** | Sleep, energy, soreness and pain check with a traffic-light status |
| **AI coach** | Offline answers from your data; optional Gemini API for online coaching |
| **Backup** | Export and import your progress as JSON |

## Screenshots

| Dashboard | 60-day plan | Workout |
| :---: | :---: | :---: |
| <img src="docs/screenshots/dashboard.png" width="240" alt="Dashboard" /> | <img src="docs/screenshots/plan.png" width="240" alt="60-day plan" /> | <img src="docs/screenshots/workout.png" width="240" alt="Workout" /> |
| **Exercise library** | **Nutrition** | |
| <img src="docs/screenshots/exercises.png" width="240" alt="Exercise library" /> | <img src="docs/screenshots/nutrition.png" width="240" alt="Nutrition" /> | |

## Quick start

No installation or build step is needed.

```bash
git clone https://github.com/SiddharthNB999/police-bharti-60d_ai.git
cd police-bharti-60d_ai
python3 -m http.server 8000
```

Open <http://localhost:8000>.

### AI coach (optional)

Open the **AI / Settings** tab and add your own Gemini API key. Without a key, the coach works in offline mode.

### Deploy with GitHub Pages

**Settings → Pages → Deploy from a branch → `main` / root**

## Project structure

```
.
├── index.html            Page layout
├── manifest.json         Install metadata
├── css/styles.css        Styles
├── js/
│   ├── app.js            Plan, tracking, rendering and AI coach
│   └── exercises.js      Exercise library data
├── icons/icon.svg        App icon
├── docs/screenshots/     README images
└── .github/              Checks and templates
```

## Data and privacy

- Progress is saved in your browser's `localStorage`. Export a backup before clearing browser data.
- A Gemini API key, if added, is stored in that browser. Never commit a key.
- When the coach is online, your question and training data are sent to Google.

See [SECURITY.md](SECURITY.md) for reporting security problems.

## Roadmap

- [ ] Offline support with a service worker
- [ ] PNG app icons for wider install support
- [ ] Validation of imported backup files

## Disclaimer

This is not medical advice or an official recruitment resource. Confirm test standards in the official recruitment notification. Stop if you feel pain, and practise shot put only in a clear landing area.
