Double tap on the html page and have unlimited fun

# truth-or-dare
🍾 A party-ready Truth or Dare game in one HTML file. Spin the champagne-bottle fortune wheel, play Truth or Dare, Never Have I Ever, or Team Battle across Kids, Adults and Dark 18+ modes. Includes 60 characters, timers, scoring and streaks, custom prompts, AI prompt generation, and auto-save. Pure HTML, CSS and JS.

# 🍾 Truth or Dare — Champagne Bottle Edition

A colorful, party-ready **Truth or Dare** game that runs entirely in your browser. No installs, no backend, no dependencies — just one HTML file. Spin the fortune wheel with the champagne bottle, pick your fate, and suffer together.

## ✨ Features

### Game Modes
- 🎭 **Truth or Dare** — the classic
- 🙈 **Never Have I Ever** — confess or keep quiet
- 🏆 **Team Battle** — two teams, points, glory

### Audiences
- 🧒 **Kids** — silly and clean
- 😈 **Adults** — spicy and risky
- 🌑 **Dark 18+** — deep, psychological, mind-game themed

### Gameplay
- 🎡 Fortune wheel with real friction-based spin physics and spin sound
- 🍾 Cork-pop, fizz effects, and a dramatic 3-2-1 countdown
- 👥 2–10 players, each with a custom character (60 to choose from across 6 categories)
- ⏱️ Optional round timer (30s / 45s / 60s) with a circular countdown ring
- 🏁 Configurable rounds (5 / 10 / 15 / ∞) with an end-of-game podium and awards (Most Brave, Biggest Chicken, Truth Teller)
- 🔥 Scoring: Truth +1, Dare +2, streak bonus +1; chickening out gives a penalty task and 0 points

### Customization
- 🎲 Vibe packs: Mix, Funny, Bold, Flirty, Deep, Dark
- 🌟 Categories: Party, Friends, Couples, Family-safe, Extreme
- 🌶️ Spice slider (0–100)
- ✏️ Add your own custom truths and dares (saved locally, JSON import/export)
- 🤖 Optional AI prompt generation using your own OpenAI-compatible endpoint
- 🌙 Light/Dark theme and 🔊 sound toggle

### Quality of Life
- 💾 Auto-saves to `localStorage` — resume your last game after a refresh
- 📜 Live game history with export as text or image
- 📱 Responsive layout with a split-screen Game Hub (scorecard, history, legend, tips)
- 🎨 Interactive cursor-reactive particle background

## 🚀 Getting Started

1. Clone the repo:
   ```bash
   git clone https://github.com/<your-username>/<repo-name>.git
   ```
2. Open `truth-or-dare.html` in any modern browser (or rename it to `index.html`).
3. Add your friends, choose an audience and game style, and spin the bottle!

### Optional: Custom party background
Place an image named `image.png` next to the HTML file. The game detects it automatically and uses it as the party backdrop.

## 🌐 Deploy with GitHub Pages

1. Rename `truth-or-dare.html` to `index.html`.
2. Go to **Settings → Pages**.
3. Under **Source**, choose your `main` branch and `/ (root)`, then save.
4. Your game will be live at `https://<your-username>.github.io/<repo-name>/`.

## 🛠️ Tech Stack

- Pure **HTML5 + CSS3 + vanilla JavaScript**
- Canvas for particles and confetti
- Web Audio API for sound effects
- `localStorage` for saves, themes, and custom prompts

## 🔒 Privacy Note

Everything runs locally in your browser. The only network call is the optional **AI Generate** button, which sends requests to the endpoint you provide. Your API key is never stored.

## ⚠️ Disclaimer

The Adults and Dark 18+ modes contain mature themes. Play responsibly, respect everyone's boundaries, and skip anything that makes someone uncomfortable.

## 📄 License

Released under the MIT License — feel free to fork, remix, and party.
