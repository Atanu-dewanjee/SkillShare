# SkillSphere

**A multi-university skill exchange and mentorship platform.** Learn from peers. Share what you know. Grow together.

> 🚧 Work in progress — CSE 464 Mobile App Development project, East Delta University, Fall 2026.

<!-- Banner screenshot / GIF of the running app goes here before final submission. -->

## Download

Release APK: _coming soon (GitHub Releases)_

## Tech stack

| Layer | Technology |
|---|---|
| Mobile app | Flutter + Dart, Riverpod, go_router, Dio |
| Backend API | NestJS (Node.js) |
| Database | PostgreSQL + Prisma ORM |
| Real-time chat | Socket.IO |
| Background jobs | Redis + BullMQ |
| Admin portal | Next.js |
| Authentication | JWT + Argon2 password hashing |
| Push notifications | Firebase Cloud Messaging |
| File storage | Firebase Cloud Storage (backend-controlled) |

Scaffolded with Flutter 3.50.1 / Dart 3.14.0, NestJS 12 (Node.js 26 LTS), Next.js 16 / React 19.

## Repository structure

| Folder | Contents |
|---|---|
| `mobile/` | Flutter app (Android + iOS) |
| `backend/` | NestJS REST API, Socket.IO gateway, BullMQ workers |
| `admin/` | Next.js admin / moderation portal |
| `docs/` | Report, diagrams, testing report, design notes |

## Getting started

### Prerequisites

- Flutter 3.50.x (stable) with the Android SDK; Xcode on macOS for iOS builds
- Node.js 26 LTS and npm
- Git

### Run locally

```bash
git clone https://github.com/Atanu-dewanjee/SkillShare.git
cd SkillShare

# Mobile app
cd mobile && flutter pub get && flutter run

# Backend API (http://localhost:3000)
cd backend && npm install && npm run start:dev

# Admin portal (http://localhost:3000 — use another port if the backend is running, e.g. npm run dev -- -p 3001)
cd admin && npm install && npm run dev
```

Environment variables, database and Firebase setup will be documented as those parts are added.

### Run tests

```bash
cd mobile && flutter test        # mobile unit + widget tests
cd backend && npm test           # backend unit tests
cd backend && npm run test:e2e   # backend end-to-end tests
cd admin && npm run lint         # admin lint
```

CI runs all of these on every pull request to `dev` and `main`.

## Features

_Feature list with screenshots will be added as features are completed._

## Architecture

_Folder structure and state-management overview will be added with the mobile scaffold._

## Git workflow

- `main` — production-ready code only; updated from `dev` via pull request.
- `dev` — integration branch; all features merge here via reviewed pull requests.
- `feature/<name>` — one branch per feature or screen.
- `fix/<name>` — bug fixes.
- Commit messages follow Conventional Commits: `feat:`, `fix:`, `docs:`, `style:`, `test:`, `refactor:`, `chore:`.

## Team

| Member | Role | GitHub |
|---|---|---|
| _TBD_ | Team lead · Bookings & credits | |
| _TBD_ | Accounts, storage & moderation | |
| _TBD_ | Marketplace, requests & UI/UX | |
| _TBD_ | Real-time, notifications & QA | |

## Known issues and future work

_To be documented before final submission._
