<div align="center">

# ⌨️ Typing Trainer

**An adaptive Turkish & English typing trainer that finds your weak keys and makes you practise them.**

[**▶ Live demo**](https://basmez16-ops.github.io/klavye-antrenoru/) · [Features](#features) · [How it works](#how-it-works) · [Run locally](#run-locally)

![HTML](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Tauri](https://img.shields.io/badge/Tauri-24C8D8?logo=tauri&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-offline-5A0FC8?logo=pwa&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green)

<img src="screenshots/practice.png" alt="Typing test" width="800">

</div>

## About

Most typing tests only give you a WPM number. This one records **every keystroke** — which key you missed, what you typed instead, and how long each key took — then builds a heatmap of your weaknesses and generates practice words that target them.

It is a single, dependency-free web app: no framework, no build step, no server. Your data never leaves your browser.

## Features

- **Two languages** — Turkish and English word sets, with a fully bilingual interface
- **10FastFingers-style tests** — 30 s, 60 s or 2 min, with live per-letter feedback
- **Keyboard heatmap** — error rate, slowness and usage for every key on a Turkish Q layout
- **Deep analysis** — weakest letters, hard letter pairs (bigrams), confused keys and misspelled words
- **Adaptive practice**
  - *Weak spots* mode picks words weighted by your error-prone keys and slow transitions
  - *Missed words* mode drills words you got wrong until you type them correctly
- **Personal improvement plan** — level, next WPM goal, and finger-specific advice
- **Progress chart** — WPM history per language
- **Light / dark theme**
- **Installable PWA** — works offline on desktop and mobile
- **Backup & restore** — copy your stats as JSON and move them to another device

## Screenshots

| Heatmap | Analysis |
|:---:|:---:|
| <img src="screenshots/heatmap.png" alt="Keyboard heatmap" width="400"> | <img src="screenshots/analysis.png" alt="Analysis page" width="400"> |

| Results | Personal plan |
|:---:|:---:|
| <img src="screenshots/result.png" alt="Test results" width="400"> | <img src="screenshots/guide.png" alt="Improvement guide" width="400"> |

<div align="center">
<img src="screenshots/light.png" alt="Light theme" width="600">
<br><sub>Light theme</sub>
</div>

## Install

**As a web app (all platforms)**
Open the [live demo](https://basmez16-ops.github.io/klavye-antrenoru/) and press **⬇ Install app** in the top bar.
On iPhone, use Safari: **Share → Add to Home Screen**. It then works offline like a native app.

**Windows desktop app**
Download `Typing Trainer_x.x.x_x64-setup.exe` from the [latest release](https://github.com/basmez16-ops/klavye-antrenoru/releases/latest) and run it.
The installer is not code-signed, so Windows SmartScreen may warn you: click **More info → Run anyway**.

## How it works

1. **Keystroke tracking** — each key press is compared with the expected letter. Errors are only counted while the word is still correct up to that point, so one slip does not blame every following letter.
2. **Timing** — the interval between keystrokes is stored per key and per letter pair. Long pauses (over 2 s) are ignored.
3. **Weakness score** — every key and bigram gets a score that combines a smoothed error rate with how much slower it is than your average.
4. **Word selection** — in *Weak spots* mode, each word is weighted by the weakness scores of its letters and transitions, so harder words appear more often.
5. **Decay** — older data slowly loses weight after every test, so the heatmap reflects your current skill, not your first day.

## Run locally

No installation needed.

```bash
git clone https://github.com/basmez16-ops/klavye-antrenoru.git
cd klavye-antrenoru
python -m http.server 8000
```

Then open <http://localhost:8000>. You can also open `index.html` directly, but offline mode needs a local server.

## Project structure

```
├── index.html             # The whole app: markup, styles and logic
├── sw.js                  # Service worker for offline use
├── manifest.webmanifest   # PWA install settings
├── src-tauri/             # Windows desktop app (Tauri)
├── .github/workflows/     # Builds the .exe installer on every release
├── icon-192.png
├── icon-512.png
└── screenshots/
```

## Roadmap

- [ ] Turkish F keyboard layout
- [ ] Custom text mode
- [ ] Punctuation and numbers
- [ ] Daily streaks
- [ ] macOS and Linux builds

## License

[MIT](LICENSE) © Baturalp Yıldırım
