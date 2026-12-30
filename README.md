# CodeQor Coding Agent

A coding AI agent by **Sreejith**. Say what project you want; the agent plans it, writes the complete code, reviews it, and lets you download the whole project as a ZIP.

Live: https://sreejithsureshkumar7-sketch.github.io/codeqor-coding-agent/

## Features

- Modes: Build, Debug, Explain, Review, Project Plan
- Stacks (grouped, stack-locked — the agent builds only in the stack you select): Web (HTML/CSS/JS, TypeScript, React, Next.js, Vue, Angular), Backend (Node/Express, Python, Java, PHP, C, C++), Mobile (Flutter, React Native), Database (SQL, MySQL, MongoDB), Full Stack (HTML + Node + SQL, MERN, Python Full Stack). If an answer comes back in the wrong stack, the app warns you and offers a retry
- Build mode returns a complete runnable project: design plan first (user flow, screens, layout, theme colours with reasons, font, button/form style, mobile view), then every file, then how to run it
- Generated projects follow a senior UI/UX standard: 60-30-10 theme colours, WCAG AA contrast, flat developer-made design (no gradients, glow, glassmorphism or emoji icons), mobile-first 360px, 44px tap targets, real loading/empty/error/success states, every button works, complete project never a prototype, self-contained code with no external CDN
- Visible agent workflow: Understand, Plan, Code, Review, with a Stop button
- Paste existing code and error messages, or upload a code file (read on your device only, nothing is uploaded)
- Copy code per file, Download code, Download Project ZIP (all files with folders plus README), Download answer (.md) — with a tap-here fallback link if a phone browser blocks the first download
- Projects are built with a proper engineering folder structure for the stack (for example src/css, src/js/modules for web; src/routes, src/controllers, src/models for Node), shown as a file tree in the app
- Faster: compact prompt, live elapsed timer, and instant cache when you run the same task again
- Live Preview: after a web Build, the generated app opens running inside the agent (Mobile/Desktop toggle, reload, close) so you can see and tap it before downloading
- History saved on your device only
- English-only interface, Style 7 terminal design (dark, orange, monospace)

## How to use

1. Pick a mode and a stack.
2. Write your task, for example: "Tea shop billing website ready pannu".
3. Press **Run Agent**.
4. Copy the code, or download the full project ZIP and run it.

## v2.0 notes

Download fix for phones, all stacks grouped with stack lock, engineering project structure, live app preview, faster runs with cache.

## Notes

- Created by Sreejith.
- The agent brain runs through a server route; no API key is in this code.
- Your tasks, code and history stay on your device.
