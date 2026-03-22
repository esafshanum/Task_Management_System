# TaskFlow ✅

A production-ready React task management app built with Vite, React Router, and CSS Modules.

![TaskFlow](https://img.shields.io/badge/React-18-61DAFB?logo=react) ![Vite](https://img.shields.io/badge/Vite-5-646CFF?logo=vite) ![License](https://img.shields.io/badge/License-MIT-green)

---

## Features

- **Full CRUD** — Create, read, update, and delete tasks
- **Filtering & Search** — Filter by status, priority, or free-text search
- **Sorting** — Sort by newest, priority, or due date
- **Persistent storage** — Tasks saved to `localStorage` automatically
- **Progress tracking** — Stats bar with completion percentage
- **Overdue detection** — Visual warnings for past-due tasks
- **Responsive layout** — Works on mobile, tablet, and desktop
- **CSS Modules** — Scoped styles, zero class name collisions
- **React Router v6** — Client-side routing with nested layouts
- **ESLint + Prettier** — Consistent, linted code out of the box

---

## Project Structure

```
taskflow/
├── public/
│   └── favicon.svg
├── src/
│   ├── components/       # Reusable UI components
│   │   ├── Layout.jsx    # App shell with sidebar nav
│   │   ├── TaskCard.jsx  # Task list item card
│   │   ├── TaskForm.jsx  # Create / edit form with validation
│   │   └── StatsBar.jsx  # Stats overview + progress bar
│   ├── context/
│   │   └── TaskContext.jsx  # Global state via useReducer + localStorage
│   ├── hooks/
│   │   └── useFilter.js     # Search, filter, sort logic
│   ├── pages/
│   │   ├── Dashboard.jsx    # Main task list view
│   │   ├── NewTask.jsx      # New task creation page
│   │   ├── TaskDetail.jsx   # View / edit single task
│   │   └── NotFound.jsx     # 404 fallback
│   ├── utils/
│   │   └── helpers.js       # Constants, formatters, utilities
│   ├── App.jsx              # Route definitions
│   ├── main.jsx             # App entry point
│   └── index.css            # Global styles & CSS variables
├── .env.example
├── .eslintrc.cjs
├── .gitignore
├── .prettierrc
├── index.html
├── package.json
└── vite.config.js
```

---

## Getting Started

### Prerequisites

- Node.js 18+
- npm 9+ or pnpm / yarn

### Installation

```bash
# Clone the repo
git clone https://github.com/your-username/taskflow.git
cd taskflow

# Install dependencies
npm install

# Copy environment variables
cp .env.example .env

# Start the dev server
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser.

---

## Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start Vite dev server with HMR |
| `npm run build` | Production build to `dist/` |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run ESLint |
| `npm run lint:fix` | Auto-fix lint issues |
| `npm run format` | Format with Prettier |

---

## Architecture Decisions

| Decision | Rationale |
|---|---|
| **Vite** | Fastest dev server, native ESM, minimal config |
| **React Context + useReducer** | Sufficient for this scale; avoids Redux overhead |
| **CSS Modules** | Scoped styles without a runtime CSS-in-JS cost |
| **React Router v6** | Nested layouts via `<Outlet>`, declarative routes |
| **localStorage** | Zero-dependency persistence; swap for an API later |
| **No external UI library** | Full design control, smaller bundle |

---

## Extending the App

Ideas for next steps:

- [ ] Add a Kanban board view (drag-and-drop columns)
- [ ] Connect to a REST API (replace `localStorage`)
- [ ] Add authentication (JWT or OAuth)
- [ ] Write unit tests with Vitest + React Testing Library
- [ ] Add dark/light theme toggle
- [ ] Subtasks and task dependencies

---

## License

MIT © Your Name
