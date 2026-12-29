# 🏎️ Pit Stop Arcade

**Pit Stop Arcade** is an interactive web-based arcade and multimedia portal featuring **6 mini-games**, artificial intelligence modules (**MobileNet Vision AI**), and a built-in retro radio/music player in a single platform. Created as a consolidated final project for the **Jaringan Cerdas Multimedia (Intelligent Multimedia Network) Course — Semester 7**.

🔗 **Live Demo:** [Play Pit Stop Arcade on Wasmer](https://pit-stop-arcade.wasmer.app/)

---

## ✨ Key Features & Modules

### 🎮 6 Interactive Mini-Games
* **Classic Tetris (`tetris.html`)** – Stack blocks to clear lines, complete with a ghost piece preview, increasing speed levels, and keyboard/touch controls.
* **Snake Neon (`snake_neon_arcade.html`)** – Classic snake game with retro neon visuals, audio effects, high-score tracking, and 4 speed levels.
* **Chess (`catur.html`)** – Classic strategy chess game supporting 3 AI difficulty levels against the computer or 2-player local mode on one screen.
* **Crossword Puzzle (`tts.html`)** – Dynamic 25×25 Indonesian crossword (*Teka-Teki Silang*) randomized on every new game, complete with clues and letter hints.
* **Random Quiz (`latihan2.html`)** – 10 randomized multiple-choice trivia questions across various categories (requires internet connection).
* **Vision AI (`vision-ai.html`)** – Interactive photo mission game powered by **MobileNet** in the browser to recognize uploaded objects in real time.

### 🎵 Built-in Multimedia Player
* **WebAmp Music & Radio Player (`WebAmp.html`)** – Classic Winamp-inspired web audio player allowing users to load and listen to their favorite music tracks while playing games.

## 🛠️ Tech Stack
* **HTML5 & Canvas** – Main portal structure (`index.html`) and game rendering areas.
* **CSS3** – Arcade-themed styling, light/dark mode toggle, and responsive carousel layout.
* **JavaScript (ES6+)** – Game mechanics, WebAmp audio processing, and browser-based AI integration (MobileNet).
* **Wasmer** – Web application hosting and deployment.

## 📁 Project Structure
```text
pit-stop-arcade/
├── index.html               # Main arcade portal & game selector
├── tetris.html              # Classic Tetris module
├── snake_neon_arcade.html   # Snake Neon module
├── catur.html               # Chess game module
├── tts.html                 # Crossword Puzzle (Teka-Teki Silang) module
├── latihan2.html            # Online Random Quiz module
├── vision-ai.html           # MobileNet Vision AI photo game module
└── WebAmp.html              # Winamp-style custom music & radio player
```

## 🚀 Running Locally
1. Clone this repository to your local machine:
   ```bash
   https://github.com/FaniaFalita/pit-stop-arcade.git
   ```
2. Open the `pit-stop-arcade` folder and double-click **`index.html`** to launch it directly in any modern web browser (Chrome, Edge, or Firefox).

---
*Designed and developed by [Efania Falita Miyarhadi](https://github.com/FaniaFalita) — Final Project for the Jaringan Cerdas Multimedia (Intelligent Multimedia Network) Course.*
