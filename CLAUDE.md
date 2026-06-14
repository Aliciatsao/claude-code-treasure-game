# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev      # Start dev server on port 3000 (auto-opens browser)
npm run build    # Production build (outputs to build/)
```

No test suite is configured.

## Architecture

This is a single-page React game built with Vite + TypeScript (transpiled via SWC).

**All game logic lives in `src/App.tsx`** — it's intentionally a self-contained component with no external state management. It manages:
- 3 treasure boxes (one randomly assigned treasure on init)
- Score tracking (+$100 treasure, -$50 skeleton)
- Game-over detection (treasure found or all boxes opened)

The `Box` interface (`{ id, isOpen, hasTreasure }`) is the core data shape.

## Key files and assets

- `src/components/ui/` — ~50 shadcn/ui primitives (Radix UI wrappers), mostly unused by the game. Prefer these over installing new libraries for UI additions.
- `src/components/figma/ImageWithFallback.tsx` — wraps `<img>` with an SVG fallback on load error; use it for any new game images.
- `src/assets/` — chest images: `treasure_closed.png`, `treasure_opened.png` (treasure), `treasure_opened_skeleton.png` (skeleton). Also `key.png` intended as a custom cursor on chest hover.
- `src/audios/chest_open.mp3` — sound for opening a treasure chest. Not yet wired up.
- `src/audios/chest_open_with_evil_laugh.mp3` — sound for opening a skeleton chest. Not yet wired up.
- `src/results/key_hover.png` — key image for hover cursor effect (challenge feature, not yet implemented).
- `src/styles/globals.css` — CSS custom properties for the shadcn/ui design tokens (colors, radius, etc.).

## Import alias

`@` maps to `src/` (configured in `vite.config.ts`). Use `@/components/ui/button` instead of relative paths.

## Animation

Animation is done with `motion/react` (Framer Motion). The chest flip is a `rotateY: 180°` 3D transform with a 0.6s easeInOut transition.

## Guidelines

`src/guidelines/Guidelines.md` is a template for project-specific AI coding guidelines; edit it to shape Claude's behavior on this project.
