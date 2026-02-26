# CLAUDE.md

## Project Overview

A **Markdown Previewer** — a single-page React application that lets users type markdown in a textarea and see the rendered HTML output in real time. Built with Create React App (CRA).

## Tech Stack

- **Framework:** React 17 (functional components with hooks)
- **Build Tool:** Create React App (react-scripts 5.0.0) — not ejected
- **Markdown Parser:** marked v4.0.12 (configured with `breaks: true`)
- **Language:** JavaScript (no TypeScript)
- **Testing:** Jest + React Testing Library (via CRA defaults)
- **Linting:** ESLint with `react-app` and `react-app/jest` presets (configured in package.json)

## Project Structure

```
src/
├── App.js        # Main component — textarea input + rendered markdown output
├── App.css       # Component styles (flexbox layout, responsive)
├── index.js      # React entry point (ReactDOM.render with StrictMode)
└── index.css     # Global styles
public/
├── index.html    # HTML shell
└── ...           # Static assets (favicon, manifest, robots.txt)
```

This is a single-component app. All application logic lives in `src/App.js`.

## Commands

| Command | Description |
|---------|-------------|
| `npm start` | Start dev server (http://localhost:3000) |
| `npm test` | Run tests in watch mode (Jest) |
| `npm run build` | Production build to `build/` |

There is no separate lint command — ESLint runs automatically during `npm start` and `npm test`.

## Architecture

- **State management:** Single `useState` hook in `App.js` holds the markdown text
- **Rendering:** `marked()` converts markdown string to HTML; rendered via `dangerouslySetInnerHTML`
- **Styling:** Plain CSS files co-located with components; flexbox-based layout with a `@media` breakpoint at 600px

## Code Conventions

- Functional components with React hooks (no class components)
- camelCase for variables and functions
- CSS class names: lowercase/kebab-case (`.input`, `.output`, `.container`)
- No TypeScript, no Prettier, no additional formatting tools configured
- ESLint config extends `react-app` and `react-app/jest` (defined in `package.json`)

## Dependencies

Only essential runtime dependencies:
- `react`, `react-dom` — UI framework
- `marked` — markdown-to-HTML parser
- `react-scripts` — CRA build toolchain
- `@testing-library/*` — testing utilities
