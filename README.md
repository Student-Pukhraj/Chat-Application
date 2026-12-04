# Google Chat — Frontend Foundation

A responsive, mock-first chat application frontend built with React, TypeScript, Vite, Tailwind CSS, React Router, TanStack Query, and Axios.

## Features

- Mock login and registration screens
- Responsive chat dashboard with conversation search
- Desktop, tablet, and mobile navigation
- Message history and local mock message sending
- Contacts, profile, notifications, and settings foundations
- Light, dark, and system themes with preset and custom accent colors
- Mock platform admin dashboard at `/admin` with tenant summaries, search, filters, and status controls
- Loading, error, and empty states
- Feature-oriented architecture with replaceable mock/API service boundaries

The admin dashboard uses sample data and local UI state only. It does not administer real tenants, subscriptions, or backend services and is not protected by an authorization system yet.

## Commands

```bash
npm install
npm run dev
npm run build
npm run lint
npm run test:run
```

## Environment

Copy `.env.example` to `.env.local` and adjust values as backend services become available. The application defaults to mock mode and does not make real backend calls.

## Architecture

- `src/app/` contains routing, providers, and application layout infrastructure.
- `src/components/` contains reusable UI and cross-feature components.
- `src/features/` contains independent feature modules for auth, chat, conversations, contacts, profile, notifications, settings, and admin.
- `src/services/api/` contains the centralized Axios client, API configuration, and typed error handling.
- `src/services/realtime/` contains only a future real-time interface; no connection is implemented.

UI components consume feature hooks and typed mock services rather than direct HTTP or WebSocket implementation details.

## Documentation

- [Application Overview](docs/APPLICATION_OVERVIEW.md)
- [Java Backend Integration Guide](docs/BACKEND_INTEGRATION.md)
- [Developer and Java Backend Handoff](docs/DEVELOPER_HANDOFF.md)

These documents describe the mock frontend boundaries and are intended for frontend developers and the Java microservices/backend team. They do not define or claim existing backend endpoints.

## Branch Workflow

This frontend repository currently uses `master` as its single working and stable branch. The frontend and Java backend are maintained in separate repositories.

Work directly on `master` for routine frontend changes. For an isolated or higher-risk change, a temporary feature branch is optional:

```bash
git switch master
git pull origin master
git switch -c feat/<feature-name>
```

After validation, merge the feature branch back into `master` and push. Coordinate backend-dependent work with the backend repository through agreed API contracts; do not create permanent `frontend` or `backend` branches.
