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

Exact versions will be listed here once the projects are scaffolded.

## Repository structure

| Folder | Contents |
|---|---|
| `mobile/` | Flutter app (Android + iOS) |
| `backend/` | NestJS REST API, Socket.IO gateway, BullMQ workers |
| `admin/` | Next.js admin / moderation portal |
| `docs/` | Report, diagrams, testing report, design notes |

## Getting started

_Setup instructions (prerequisites, environment variables, Firebase config, running locally, running tests) will be added as each project is created._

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
