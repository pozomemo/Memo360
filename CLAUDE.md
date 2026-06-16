# Memo360 – Personal Life 360 Tracker

## Project Overview
Memo360 is a personal life operating system — a full-stack web application that tracks finances, health, habits, and tasks in one place. It runs locally on a laptop and is designed to eventually be hosted on a home server or cloud provider for mobile access.

The app is for personal use only (single user). No authentication system needed initially.

---

## Tech Stack

| Layer      | Technology                        |
|------------|-----------------------------------|
| Backend    | Node.js + TypeScript / Hono       |
| Database   | SQLite (via Drizzle ORM)          |
| Frontend   | React 18 + Vite + TypeScript      |
| Styling    | Tailwind CSS                      |
| API comms  | REST (JSON)                       |
| Voice input| Planned for later                 |

**Why this stack:**
- One language (TypeScript) across frontend and backend
- Hono is a lightweight, fast, modern alternative to Express — great for learning
- Drizzle ORM is TypeScript-native, schema is defined in code, migrations are simple
- SQLite keeps the database as a single local file — zero setup, easy to migrate later

---

## Project Structure

```
Memo360/
├── backend/
│   ├── src/
│   │   ├── index.ts             # Hono app entry point
│   │   ├── db/
│   │   │   ├── index.ts         # Drizzle client setup
│   │   │   └── schema/          # Database schema definitions
│   │   │       ├── finance.ts
│   │   │       ├── health.ts
│   │   │       ├── habits.ts
│   │   │       └── tasks.ts
│   │   └── routes/              # API route handlers (one file per section)
│   │       ├── finance.ts
│   │       ├── health.ts
│   │       ├── habits.ts
│   │       └── tasks.ts
│   ├── drizzle/                 # Auto-generated migration files
│   ├── drizzle.config.ts        # Drizzle migration config
│   ├── tsconfig.json
│   └── package.json
├── frontend/
│   ├── src/
│   │   ├── components/          # Reusable UI components
│   │   ├── pages/               # One page per section
│   │   │   ├── Finance.tsx
│   │   │   ├── Health.tsx
│   │   │   ├── Habits.tsx
│   │   │   └── Tasks.tsx
│   │   ├── api/                 # Functions to call the backend API
│   │   └── App.tsx
│   ├── index.html
│   ├── tsconfig.json
│   └── package.json
├── CLAUDE.md
└── README.md
```

---

## Running the App Locally

### Backend
```bash
cd backend
npm install
npm run dev
# Runs at http://localhost:3000
```

### Frontend
```bash
cd frontend
npm install
npm run dev
# Runs at http://localhost:5173
```

### Database migrations
```bash
cd backend
npm run db:generate   # generate migration from schema changes
npm run db:migrate    # apply migrations to SQLite
npm run db:studio     # open Drizzle Studio to browse the database visually
```

---

## App Sections

### 1. Finance
- **Wallets:** Bank accounts, credit cards, retirement accounts, stock investments, debt tracking
- **Transactions:** Income and expenses with Groups and Subgroups categorization
- **Analytics:** Trends, forecasts, balance over time
- **Debt tracker:** Loan progress, remaining balance, payment history

### 2. Health
- **Sleep:** Daily sleep tracking (hours, quality)
- **Nutrition:** Meal logging with calorie calculation
- **Exercise:** Create routines, log sets/reps/weight during gym sessions (similar to HEVY app)
- **Hydration:** Daily water intake with target goal
- **Alcohol:** Intake tracking
- **InBody:** Periodic body composition analysis uploads
- **Scores:** Daily, weekly, monthly habit quality scores
- **Insights:** Cross-parameter analysis linking habits to physical results

### 3. Habits
- **Activity Tracking:** Social media time, reading, language learning, programming
- **Extensible:** New habits can be added without restructuring
- **Social Presence:** Track important people (friends, family, colleagues), log key life info, track last contact (call, visit, text)

### 4. Task Manager
- **Categories:** Google/Work, Home, Doble T (brewery), Family, Miscellaneous
- **Tasks:** Title, description, due date, priority, status
- **Ideas log:** Capture new ideas with tags and category

---

## Coding Conventions

- **TypeScript:** Use strict mode. Always define types/interfaces — avoid `any`. Keep route handlers thin; business logic goes in a `services/` layer if it grows complex.
- **React:** Functional components only. One component per file. Use `camelCase` for variables and functions, `PascalCase` for components and types.
- **Database:** Never manually edit migration files in `drizzle/`. Always modify the schema in `src/db/schema/` and regenerate. Never delete columns — add new ones or create migrations.
- **API routes:** Follow REST conventions. Example: `GET /finance/transactions`, `POST /finance/transactions`, `DELETE /finance/transactions/:id`
- **Commits:** Write clear commit messages. Example: `add sleep tracking endpoint` not `update stuff`

---

## Important Rules for Claude

- **Do not change the database schema** (models/) without explicitly asking me first.
- **Do not delete or overwrite seed/test data** in the SQLite file.
- **Do not install new dependencies** without listing them and confirming with me.
- **Always keep frontend and backend decoupled** — the frontend only talks to the backend via the API, never directly to the database.
- **Mobile-friendly UI from the start** — use responsive Tailwind classes so the app works on phone screens later.
- When adding a new feature, **add the backend route first**, then the frontend component.
- **Comment non-obvious logic** in TypeScript (both backend and frontend).

---

## Future Roadmap (don't build yet, just be aware)
- Voice input in Spanish using Whisper API or Web Speech API
- Mobile access via home server (nginx reverse proxy) or cloud hosting
- Push notifications for habit reminders
- Export data to CSV/Excel
- Dark mode
