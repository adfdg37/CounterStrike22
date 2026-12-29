# Project memory

## Product intent & audience

- Single-page promotional landing site for Counter-Strike 2, aimed at CS2 fans/gamers.
- Sections: hero, game modes, maps, weapons.
- User expects a fully self-contained deliverable that works standalone and when deployed via GitHub Pages.

## Brand personality & voice

- Tactical, energetic, gamer-oriented tone; promotional/hype style fitting CS2 branding.

## Visual design & UX direction

- Dark tactical theme with orange accent (favicon is an inline orange crosshair SVG data URI).
- Smooth animations (framer-motion); responsive layout.
- Icons via lucide-react.

## Decisions, constraints & rationale

- Stack: Vite + React 18, TypeScript, Tailwind CSS; `@/` path alias for imports.
- framer-motion pinned to a React 18–compatible version (v15+ targets React 19).
- Build inlines all JS/CSS/fonts/images into a **single self-contained HTML file** — avoids blank screens when HTML is opened directly and makes paths safe on GitHub Pages (relative paths work in any subdirectory).
- CI deploy via GitHub Actions workflow: on push to `main`, runs `npm ci`, type-check, lint, build on Node 20, publishes to GitHub Pages.
- No external asset URLs; favicon is inline to prevent 404s.
- Avoid installing extra UI/icon packages (see `.bolt/prompt` for global instructions).

## Open questions & assumptions

- User must set Pages source to "GitHub Actions" in repo settings; first publish takes a few minutes. Await confirmation the site is live at `username.github.io/repo-name`.
- Assume single-file inline build remains the desired format for both standalone use and GitHub Pages; confirm if a normal multi-asset hosted deployment is preferred later.
- Earlier "import" blank screen was diagnosed as the standalone-file issue, not a code bug; verified via type-check, lint, build, and a Node-side render test.
- No authentication or secure storage involved in this project.