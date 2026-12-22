<div align="center">

# Study Buddy

A cozy focus timer with a collectible pet companion that grows alongside your study sessions.

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Vercel-000000?logo=vercel&logoColor=white)](https://studybuddy-gita-7ff1.vercel.app/)
![React](https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)

[Live Demo](https://studybuddy-gita-7ff1.vercel.app/) · [Features](#features) · [Run Locally](#run-locally)

</div>

---

## About

**Study Buddy** is a minimalist web app that makes studying feel a little lighter. Set one small goal, start a focus session, and earn coins that you can spend on new pets, calming sounds, and decor for your study space.

Everything is stored in your browser, so there is no account and no setup.

## Features

- **Focus timer**: Focus, short break, and long break modes with adjustable durations, plus a study goal for every session
- **Pet companion**: Your active pet stays beside you and levels up as you study
- **Pet collection**: 50 pets across six rarities (Common, Uncommon, Rare, Epic, Legendary, Secret), unlocked by hatching mystery eggs
- **Reward shop**: Earn coins from completed sessions and spend them on eggs, decor, and a Lavender theme
- **Calming sounds**: Soundscapes generated directly in the browser, with no ads or external audio files
- **Your journey**: Total focus time, sessions completed, streak, and a log of recent sessions
- **Achievements**: Milestones that unlock as you keep studying
- **Persistent progress**: Saved automatically in `localStorage`

> Activity and tab signals are gentle reminders, not proof that you are studying.

## Tech Stack

| Layer | Tools |
| :--- | :--- |
| Framework | React |
| Build tool | Vite |
| Icons | lucide-react |
| Audio | Web Audio API |
| Storage | `localStorage` |
| Hosting | Vercel |

## Run Locally

Prerequisite: Node.js 18 or newer.

```bash
git clone https://github.com/<your-username>/study-buddy.git
cd study-buddy
npm install
npm run dev
```

Then open the local address shown in the terminal (usually `http://localhost:5173`).

Build for production:

```bash
npm run build
npm run preview
```

## Project Structure

```text
study-buddy/
├── index.html
├── package.json
└── src/
    ├── main.jsx      # App logic, pages, timer, shop, state
    ├── PetArt.jsx    # Pet illustrations
    ├── style.css     # Layout and component styles
    └── theme.css     # Theme variations
```

## Deploy

Import the repository into [Vercel](https://vercel.com). It detects Vite automatically, so no extra configuration is needed.
