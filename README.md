# CodeQor Coding Agent

A coding AI agent by **Sreejith**. Say what project you want; the agent plans it, writes the complete code, reviews it, and lets you download the whole project as a ZIP.

Live: https://sreejithsureshkumar7-sketch.github.io/codeqor-coding-agent/

## Features

- Modes: Build, Debug, Explain, Review, Project Plan
- Stacks: HTML/CSS/JS, Python, Java, SQL, React, Node/Express, TypeScript, Next.js, Flutter, PHP, C, C++, MySQL, MongoDB, Full Stack (HTML + Node + SQL)
- Build mode returns a complete runnable project: design plan first (user flow, screens, layout, theme colours with reasons, font, button/form style, mobile view), then every file, then how to run it
- Generated projects follow a senior UI/UX standard: 60-30-10 theme colours, WCAG AA contrast, flat developer-made design (no gradients, glow, glassmorphism or emoji icons), mobile-first 360px, 44px tap targets, real loading/empty/error/success states, every button works, complete project never a prototype, self-contained code with no external CDN
- Visible agent workflow: Understand, Plan, Code, Review, with a Stop button
- Paste existing code and error messages, or upload a code file (read on your device only, nothing is uploaded)
- Copy code per file, Download code, Download Project ZIP (all files with folders plus README), Download answer (.md) — with a tap-here fallback link if a phone browser blocks the first download
- Projects are built with a proper engineering folder structure for the stack (for example src/css, src/js/modules for web; src/routes, src/controllers, src/models for Node), shown as a file tree in the app
- Faster: compact prompt, live elapsed timer, and instant cache when you run the same task again
- History saved on your device only
- English-only interface, Style 7 terminal design (dark, orange, monospace)

## How to use

1. Pick a mode and a stack.
2. Write your task, for example: "Tea shop billing website ready pannu".
3. Press **Run Agent**.
4. Copy the code, or download the full project ZIP and run it.

## v2.0 notes

Download fix for phones, more stacks, engineering project structure, faster runs with cache.

## Notes

- Created by Sreejith.
- The agent brain runs through a server route; no API key is in this code.
- Your tasks, code and history stay on your device.
