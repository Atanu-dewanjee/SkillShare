# SkillSphere — Decision Record

Approved business rules and technical decisions. Changing any of these requires team agreement and an update to this file.

## Business rules

### D1 — Starting credits
Every newly registered user receives **10 learning credits**, recorded once as a ledger entry (`SIGNUP_GRANT`).

### D2 — Cancellation and refunds
Cancellation is only possible **before the scheduled start**. "More than 24 hours" is measured strictly by the server clock against the scheduled start.

| Who cancels | When | Learner refund | Remainder |
|---|---|---|---|
| Learner | more than 24h before start | 100% | — |
| Learner | 24h or less before start | 50% | Goes to the mentor, held in escrow until scheduled end + 24h and disputable |
| Mentor | any time | 100% | — |
| Both (mutual) | any time | 100% | — |
| Admin (e.g. suspension) | any time | 100% | — |

- Minimum booking lead time: **2 hours**.
- Grace period: cancelling within **15 minutes** of creating a booking gives a full refund.

### D3 — Credit release
- Credits are released to the mentor when **both** parties confirm completion, or **automatically at scheduled end + 24h** if nobody disputes.
- "Confirm completed" and "Dispute" are available only **after the scheduled end** and until auto-release.
- Confirmation by both parties is final.
- A dispute **freezes** the escrow until an admin resolves it: full release, full refund, or a split (reason required, audited).
- Admins may view only the chat between the two parties of the disputed booking; each view is audit-logged.

### D4 — Credit calculation
- Sessions are booked in **30-minute blocks**, from 30 minutes to 3 hours.
- Mentors set a **whole-number hourly rate from 1 to 20** credits. No free sessions.
- Negotiation covers the agreed hourly rate and duration; the total is always computed.
- Amounts are stored as **integer hundredths of a credit**, so no rounding is ever needed.

### D5 — My Teaching
Contains only: my published skill offers, my availability, and incoming learning requests. **No teaching or learning history anywhere in the app.**

### D6 — File storage
- Firebase Cloud Storage, profile photos only in the MVP.
- Uploads go **through the NestJS backend**: authorization, 2 MB limit, JPEG/PNG/WebP, file-signature check, EXIF removal.
- Storage Security Rules deny all direct client access; reads use short-lived signed URLs.

### Other approved rules
- Email verification is required before a user's first booking.
- Overlapping confirmed bookings are prevented for both mentors and learners (PostgreSQL exclusion constraints).

## Scope exclusions (first release)
AI recommendations or tutoring · cash payments or cash-out · built-in video conferencing · academic accreditation / SIS integration · post-session learning/teaching history.

## Technical decisions
| Area | Decision |
|---|---|
| Mobile | Flutter + Dart, Riverpod (only state-management pattern), go_router, Dio |
| Backend | NestJS (ESM), Vitest for tests, oxlint |
| Database | PostgreSQL + Prisma |
| Real-time | Socket.IO |
| Jobs | Redis + BullMQ |
| Admin | Next.js (App Router, TypeScript, Tailwind) |
| Auth | JWT access token + rotating refresh token, Argon2id hashing |
| Push | Firebase Cloud Messaging |
| Native device features | FCM push, camera/gallery image picker, local storage / offline cache |
| Telemetry | No third-party telemetry services (the NestJS CLI's bundled Observe integration was removed) |
