# SHADOW — Police Bharti 60-Day AI Training Tracker

![Status](https://img.shields.io/badge/Status-Active-22c55e?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Android%20PWA%20%7C%20Web-3b82f6?style=flat-square)
![Offline](https://img.shields.io/badge/Offline-100%25%20Capable-f59e0b?style=flat-square)
![License](https://img.shields.io/badge/License-Non--Commercial-purple?style=flat-square)
## 📄 License

This project is licensed under a **Personal & Non-Commercial License**. Free for personal, educational, and non-commercial use; commercial use or redistribution is prohibited without written permission. See [LICENSE](LICENSE) for full terms.

**SHADOW** is a mobile-first, offline-capable Progressive Web Application (PWA) built for **Maharashtra Police Bharti** physical test preparation. Designed specifically for athletes training on mud/dirt grounds with minimal equipment, it combines structured 60-day progressive conditioning, real-world event analytics, safety-first readiness monitoring, affordable Indian nutrition tracking, and an AI coach with a deterministic offline fallback.

🔗 **Live Demo:** [siddharthnb999.github.io/police-bharti-60d_ai](https://siddharthnb999.github.io/police-bharti-60d_ai/)

---

## ✨ Key Features

- **60-Day Sequential Training Programme** — Structured progression with warm-ups, sets/reps, rest intervals, technique cues, cool-downs, and safe modification options.
- **Safety-First Readiness Engine (Green / Yellow / Red)** — Monitors sleep, energy, soreness, fatigue, and hydration. **Safety rule:** Joint pain, fever, dizziness, chest pain, or significant injury symptoms automatically trigger **RED**, overriding numerical scores.
- **Dedicated Event Analytics**
  - **1600m Running:** Four 400m lap splits, average pace/km, fastest/slowest lap, and split consistency (never fabricates missing splits).
  - **100m Sprint:** Separates *hand-timed*, *electronic*, and *estimated* results for fair progress tracking.
  - **7.50 kg Shot Put:** Tracks legal attempts vs. fouls (fouls never count toward PRs), averages, and shoulder/elbow discomfort.
  - **Strength & Mobility:** Tracks `Completed`, `Modified`, `Partially Completed`, and `Skipped` workouts while preserving original prescriptions.
- **Affordable Indian Nutrition Planner** — Tracks calories, protein, carbs, fat, and water using practical everyday foods (eggs, soy chunks, dal, chana, peanuts, milk, curd, rice, chapati).
- **SHADOW AI Coach + Offline Fallback** — Uses Gemini AI when online (via secure user/proxy config) grounded strictly in verified local records. Automatically switches to a deterministic offline engine when disconnected.
- **Data Safety & Portability** — Local-first persistence (`localStorage` / IndexedDB), versioned schema migrations, and API-key-free JSON backup & restore with import preview.
- **Installable Android PWA** — Zero external runtime dependencies, dark/light themes, responsive down to `360px` width, and full offline functionality via Service Worker.

---

## 📁 Project Structure

```text
police-bharti-60d_ai/
├── index.html       # Core single-file application (HTML/CSS/JS)
├── manifest.json    # PWA manifest for Android home screen installation
├── sw.js            # Service worker for offline shell caching
├── icon.svg         # Scalable vector app icon
├── README.md        # Project documentation
├── CHANGELOG.md     # Version history & updates
├── SECURITY.md      # API key & client-side security guidelines
├── LICENSE          # MIT License
└── .gitignore       # Ignored files list
