# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm install       # Install dependencies
npm run dev       # Start dev server at http://localhost:3000 (auto-opens browser)
npm run build     # Build for production (output to /build)
```

There is no test runner configured for this project.

## Architecture

Single-page React + TypeScript game built with Vite. All game logic lives in **`src/App.tsx`** — one monolithic component managing state, game logic, and UI.

**Game state (in App.tsx):**
- `boxes`: array of `{ id, isOpen, hasTreasure }` — treasure is randomly assigned to one box at init
- `score`: starts at 0, +100 for finding treasure, -50 for skeleton
- `gameEnded`: true when treasure found or all boxes opened

**Assets:**
- Images: `src/assets/` — `treasure_closed.png`, `treasure_opened.png`, `treasure_opened_skeleton.png`, `key.png`
- Audio: `src/audios/` — `chest_open.mp3`, `chest_open_with_evil_laugh.mp3`

**UI/Styling:**
- Tailwind CSS with design tokens defined as CSS variables in `src/styles/globals.css` (light/dark theme support)
- Component styles in `src/index.css`
- Shadcn UI components in `src/components/ui/` (pre-built, rarely need to be modified)
- Animations via the `motion` package (Framer Motion)

**Module aliases** are defined in `vite.config.ts` for all Radix UI and major dependencies — import by package name directly.
