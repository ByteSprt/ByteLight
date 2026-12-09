# ByteLight

**A lightweight productivity workspace for Byte Studio.**

ByteLight brings ideas, projects, tasks and team collaboration into one minimal Windows desktop application.

## Tech Stack

| Area | Technology |
|---|---|
| Desktop | Tauri 2 · Rust |
| Frontend | Svelte 5 · TypeScript |
| Styling | Tailwind CSS |
| Backend | Supabase |
| Database | PostgreSQL · SQLite |
| Sync | Supabase Realtime |

## Core Features

- **Idea Journal** — Capture, organize and share ideas.
- **Projects** — Manage projects, goals and progress.
- **Tasks & Deadlines** — Track work and schedule reminders.
- **Calendar** — Agenda and calendar integration.
- **Team Workspace** — Accounts, members and shared content.
- **Desktop Widgets** — Quick capture and upcoming deadlines.
- **Windows Integration** — Autostart, system tray and notifications.

## Project Structure

```text
ByteLight/
├── apps/
│   └── desktop/
│       ├── src/              # Svelte frontend
│       └── src-tauri/        # Rust desktop core
├── packages/
│   └── shared/               # Shared types and utilities
├── supabase/
│   ├── migrations/           # Database migrations
│   └── functions/            # Edge functions
├── docs/                     # Documentation
└── README.md
```

## Planned Integrations

- Microsoft Outlook / Calendar
- Gmail
- Google Calendar
- External APIs

## Development

```bash
npm install
npm run dev
```

---

**Byte Studio · Built for ideas, designed for productivity.**
