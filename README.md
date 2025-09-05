# 🧠 Quiz App (React + Vite + Tailwind)

A clean, responsive Quiz App that shows one question at a time, tracks score, and displays a detailed results page. Includes optional Open Trivia DB integration, progress indicator, per-question timer, difficulty levels, local fallback data, accessibility, and persistent high scores.

## ✨ Features (meets requirements)

- Clean, responsive UI with prominent actions.
- One question at a time with 4 options.
- Next/Previous navigation (can't advance without choosing; auto-locks on timeout).
- Score tracking and final results: “You scored X/Y”.
- Results page shows your answer vs. correct answer.
- Restart Quiz action.
- React functional components + hooks (useState, useEffect).
- React Router routes: `/quiz`, `/results`.
- Styled with TailwindCSS.
- State transitions: Question → Answer → Next → Results.
- Data source:
  - Open Trivia DB (toggle on UI).
  - Local JSON fallback (`src/data/questions.json`).
- Robustness: handles offline/empty data, quick clicks, and refreshes (URL sync).
- Bonus:
  - 30s timer per question.
  - Progress indicator + bar.
  - Difficulty levels (easy/medium/hard/any).
  - Persistent high scores via localStorage.
  - Subtle fade-in animations and keyboard-friendly design.
  - Accessibility: ARIA labels, focus states.

## 🚀 Getting Started

```bash
# 1) Install deps
npm install

# 2) Run dev server
npm run dev

# 3) Build for production
npm run build && npm run preview
```

Open http://localhost:5173 (or shown URL).

## 🔧 Project Structure

```
quiz-app/
  ├─ index.html
  ├─ package.json
  ├─ postcss.config.js
  ├─ tailwind.config.js
  ├─ vite.config.js
  └─ src/
     ├─ styles.css
     ├─ main.jsx
     ├─ App.jsx
     ├─ data/
     │  └─ questions.json
     ├─ components/
     │  ├─ Layout.jsx
     │  ├─ ProgressBar.jsx
     │  └─ Timer.jsx
     └─ pages/
        ├─ Quiz.jsx
        └─ Results.jsx
```

## 🧪 Notes & Testing

- Toggle **Use Open Trivia DB** to fetch questions from API. If network fails or the API returns no data, the app falls back to local JSON.
- Prevents progressing without a selection; if the **timer** expires with no selection, it auto-locks “Not answered” and moves on.
- Handles rapid clicks and page refreshes (query params keep settings).
- Mobile responsive layout.

## 📝 Design & Architecture

- **State**: local component state drives quiz flow. `answers` array stores per-question records.
- **Routing**: React Router manages `/quiz` and `/results`. We pass final results via `navigate(..., { state })`.
- **A11y**: buttons are keyboard-focusable; first option auto-focuses per question; ARIA labels announce option content.
- **Persistence**: localStorage keeps a rolling list of high scores (latest 20).

## 📚 Attribution

- Questions from [Open Trivia DB](https://opentdb.com/) when API is enabled.
- Local question set provided for offline robustness.

---

Happy quizzing! 🎉
