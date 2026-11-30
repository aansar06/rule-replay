# Next Play — Learn Football Rules by Playing

> A friendly, interactive rule library that helps young fans understand football penalties through clear explanations, animated examples, and quick knowledge checks.

[![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white)](https://vite.dev/)

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Screenshots and Demo](#screenshots-and-demo)
- [How It Works](#how-it-works)
- [Technology](#technology)
- [Run Locally](#run-locally)
- [Project Structure](#project-structure)
- [Add a Rule](#add-a-rule)
- [Current Scope and Reflections](#current-scope-and-reflections)
- [Contributing and Next Steps](#contributing-and-next-steps)
- [Credits and License](#credits-and-license)

## Overview

**Next Play** makes a few common football penalties easier for kids to recognize and remember. Visitors choose a rule, read a short plain-language explanation, watch a purpose-built animation, and finish with a two-question quiz. The app shows the result and keeps each rule’s best score in that browser, so learners can revisit lessons and track their own progress without creating an account.

The current library covers **holding**, **offside**, and **false start**. It is a small, focused browser experience—not a full football simulator or a native mobile app.

## Features

- Three short, approachable American football rule lessons.
- Custom animated illustrations for each included rule, built into the app rather than embedded video.
- Two multiple-choice questions per lesson, with answers revealed after submission.
- A best-score indicator and completion status on the rule cards.
- Local progress saved in the current browser using `localStorage`; no account or backend is needed.
- Responsive, kid-friendly interface with simple lesson, quiz, and home navigation.
- Rule content organized in one data file to make extending the library straightforward.

## Screenshots and Demo

Screenshots are not included yet. Add clear captures of the running app to `screenshots/`, then replace or update the image paths below. Capture the app itself at a readable size, and avoid browser or desktop details that reveal private information.

<!-- Replace these paths with your screenshots, or update them if you choose a different folder. -->

| Screen | What to capture |
| --- | --- |
| Rule Library | `screenshots/rule-library.png` — the home screen with all three rules and progress indicators. |
| Animated Lesson | `screenshots/animated-lesson.png` — a rule lesson with its animation and explanation visible. |
| Quick Quiz | `screenshots/quick-quiz.png` — quiz questions and, ideally, a submitted answer/result state. |

When the images are in place, embed them so visitors can see the experience without cloning the project:

```md
![The Rule Library home screen showing the available football lessons](screenshots/rule-library.png)

![An animated lesson explaining a football rule](screenshots/animated-lesson.png)

![The quick quiz and its result](screenshots/quick-quiz.png)
```

A short walkthrough video or a live demo link can also be added here when one is available.

## How It Works

The learner journey is deliberately short:

1. **Choose a rule** from the Rule Library.
2. **See it in action** through a custom animation and read the plain-language explanation.
3. **Check understanding** by answering two questions.
4. **Review the result** and return to the library; the best score is saved in that browser.

```mermaid
flowchart LR
    A[Rule Library] --> B[Animated lesson]
    B --> C[Two-question quiz]
    C --> D[Score and feedback]
    D --> A
    D -. best score saved in browser .-> E[localStorage]
```

The app uses client-side routes for the library (`/`), a lesson (`/rules/:ruleId`), and a quiz (`/rules/:ruleId/quiz`). Unknown rule IDs show a not-found screen. Quiz scores are out of two; completion is shown when a learner has earned a best score of 2/2. Retaking a quiz can improve a best score but will not lower it.

## Technology

- **React 18** for the interface and reusable components.
- **TypeScript 5** for typed rule and quiz data.
- **Vite 6** for local development and production builds.
- **React Router 6** for lesson and quiz navigation.
- **Plain CSS** for layout, styling, and animation presentation.
- **Browser `localStorage`** for per-browser progress; there is no server or account system.

## Run Locally

### Requirements

Install a current [Node.js](https://nodejs.org/) release that includes npm. No API keys, database, or external service configuration is required.

### Setup

```bash
git clone https://github.com/aansar06/rule-replay.git
cd rule-replay
npm install
npm run dev
```

Vite prints a local URL in the terminal (normally [http://localhost:5173](http://localhost:5173)). Open that URL in a browser. Keep the development server running while using the app; stop it with `Ctrl+C`.

### Production build

```bash
npm run build
npm run preview
```

The build command type-checks and bundles the app. Vite prints a local preview URL after `npm run preview` starts.

### Progress and troubleshooting

Progress is stored locally in the browser under `nextplay_progress_v1`. It does not sync across browsers or devices. Clearing the site’s local storage resets progress. If dependencies or the dev server fail to start, check that Node.js and npm are installed, run `npm install` from the repository directory, and review the terminal output for the reported error.

## Project Structure

```text
src/
├── components/
│   ├── animations/       # Rule-specific animated illustrations
│   ├── AppHeader.tsx     # App header and home navigation
│   ├── RuleCard.tsx      # Rule Library card
│   └── VideoPlaceholder.tsx # Selects an animation for a rule
├── data/
│   └── rules.ts          # Lesson copy and quiz questions
├── hooks/
│   └── useProgress.ts    # Browser-based best-score persistence
├── pages/
│   ├── HomePage.tsx      # Rule Library
│   ├── RuleLessonPage.tsx# Rule explanation and animation
│   ├── QuizPage.tsx      # Quiz, grading, and results
│   └── NotFoundPage.tsx  # Invalid route handling
├── styles/
│   └── global.css        # Shared app styling
├── types/
│   └── rule.ts           # Rule and quiz TypeScript types
├── App.tsx               # Routes
└── main.tsx              # React entry point
```

## Add a Rule

Rule content and quiz questions are defined in `src/data/rules.ts`. To add a lesson, add a uniquely identified rule entry with a title, summary, explanation, and quiz questions. The lesson and quiz pages read from this data. To show a dedicated animation, implement a component under `src/components/animations/` and register it in the animation map in `src/components/VideoPlaceholder.tsx`; otherwise the app displays its generic animation placeholder. Keep quiz answer indexes aligned with their corresponding options.

## Current Scope and Reflections

This version focuses on a compact learning loop rather than accounts, analytics, or a backend. Keeping lessons in typed local data makes the experience easy to run and the content easy to inspect or extend. Saving best scores in the browser keeps setup simple and avoids collecting learner data, with the tradeoff that progress is limited to that browser and can be cleared with browser storage.

The included lessons use custom SVG/CSS animations, not recorded video. There is no automated test script configured in `package.json`; use the app manually to check navigation, quiz feedback, score persistence after refresh, and invalid rule routes when making changes.

## Contributing and Next Steps

Ideas for future improvements include adding more sports or rules, expanding the lesson library, adding accessible controls and reduced-motion considerations, and publishing a hosted demo. These are possibilities, not features currently available.

Contributions and feedback are welcome. Open an issue to describe a bug or suggest an improvement, or submit a pull request with a focused change and a brief explanation of how you verified it. Please keep explanations suitable for young learners and avoid adding personal data collection without a clear need and appropriate safeguards. Be respectful and constructive in discussions; a formal code of conduct has not yet been added.

## Credits and License

Maintained by [aansar06](https://github.com/aansar06). No license file is currently included in this repository. Unless a license is added, do not assume the code is available for reuse, modification, or redistribution; contact the maintainer for permission.
