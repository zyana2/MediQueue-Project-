# MediQueue — Hospital Appointment & Patient Flow Management System

Full-stack hospital operations platform: appointment booking with conflict-proof slots, walk-in registration with daily queue tokens, a staged realtime patient queue (Socket.IO), doctor consultations and prescriptions, follow-ups and referrals, feedback ratings, analytics and periodic reports, and an append-only audit trail.

**Stack:** React.js (Vite, `.jsx`, Redux Toolkit, Axios, Tailwind CSS, lucide-react, Recharts, socket.io-client) · Node.js + Express (plain JavaScript) · PostgreSQL via TypeORM `EntitySchema` repositories · JWT auth with role-based access control · Socket.IO realtime queue channel.

## Repository layout

```
backend/
  config/database.js        TypeORM AppDataSource + entity registration
  entities/                 21 EntitySchema modules (user, patient, doctor,
                            receptionist, department, clinic, appointment,
                            doctorSchedule, doctorLeave, scheduleBlock, queue,
                            queueEntry, consultation, prescription,
                            prescriptionMedicine, followUp, referral,
                            notification, feedback, auditLog, settings)
  repositories/             one data-access module per aggregate (QueryBuilder
                            for search/paging/aggregation reads)
  services/                 all business logic: auth, patient, doctor,
                            doctorSchedule, department, slot, appointment,
                            walkIn, queue, consultation, prescription,
                            followUp, referral, feedback, notification,
                            reminder, analytics, report, admin, audit, socket
  controllers/              thin HTTP wrappers over services
  routes/                   one router per resource, mounted under /api/*
  middleware/               authMiddleware (protect + authorize),
                            validateMiddleware, errorMiddleware
  validators/               express-validator rule sets per module
  utils/                    jwt/date/pagination helpers + seed.js
  checks/                   integration harness + six assertion suites
  server.js                 Express + HTTP + Socket.IO entry point

frontend/
  index.html, vite.config.js, tailwind.config.js, postcss.config.js
  src/main.jsx, App.jsx, index.css
  src/services/             Axios modules + socketService (one per resource)
  src/store/                Redux Toolkit store
  src/features/             auth / notifications / queue slices + socket bridge
  src/hooks/                useAuth, useQueueLive
  src/components/           reusable Tailwind kit (ui, layout, charts)
  src/layouts/              PortalLayout (sidebar + navbar shell)
  src/pages/                auth, patient, doctor, reception, admin, shared
  src/routes/               ProtectedRoute + GuestRoute
  src/utils/                constants, date, format helpers
```

Every backend filename is single-dot camelCase (`patientController.js`,
`appointmentService.js`, `patientRepository.js`); React components are
PascalCase `.jsx`; the frontend entry is `src/main.jsx`.

## Getting started

1. **PostgreSQL** — create a database named `mediqueue`.
2. **Configure** `backend/.env`: DB credentials, `JWT_SECRET`, and optional
   `SMTP_*` values for reminder emails (in-app reminders run regardless).
3. **Backend**
   ```bash
   cd backend
   npm install
   npm run seed     # accounts + departments + schedules + legacy migrations
   npm run start     # http://localhost:5000 — schema auto-sync, Socket.IO live
   ```
4. **Frontend**
   ```bash
   cd frontend
   npm install
   npm run dev       # http://localhost:3000 (proxies /api and /socket.io)
   npm run build     # production bundle
   ```
5. **Verification** — with the backend running:
   ```bash
   cd backend
   npm run test:checks   # six suites, 88 assertions
   ```

### Seeded accounts

| Role | Login | Password |
|---|---|---|
| Admin | `admin@mediqueue.com` | `admin123` |
| Receptionist | `reception@mediqueue.com` | `reception123` |
| Doctors | `dr.sarah@mediqueue.com`, `dr.ahmed@mediqueue.com` | `doctor123` |
| Patients | self-register at `/register` | chosen |

The seeder is idempotent and migrates legacy rows forward: specialization
names become departments, `weekly_schedule` JSONB becomes `doctor_schedules`
rows, legacy `queue` rows become `queues`/`queue_entries`, `visit_summaries`
become consultations, `prescription_items` become prescription headers plus
medicine lines, and appointment `follow_up_of_id` links become `follow_ups`.

## Roles and portals

| Role | Home | Capabilities |
|---|---|---|
| Patient | `/patient/dashboard` | profile + emergency contact · doctor directory by department with ratings · 3-step booking against live availability · reschedule/cancel with reasons · My Queue token, stage, and estimated wait · prescriptions with printable summary · follow-up listing · feedback ratings |
| Doctor | `/doctor/dashboard` | profile, department, consultation duration · weekly schedule windows, leave, and blocks with affected-appointment worklists · staged queue board (Call → Start → Complete / No-show) · consultation workspace (symptoms, observations, diagnosis, summary, prescriptions, follow-ups) · referrals in/out · patient visit history and personal workload |
| Receptionist | `/reception/dashboard` | arrivals with check-in · walk-in registration issuing printable token receipts · booking on behalf of patients · patient search/edit · live per-doctor queues with stage controls · priority override with mandatory audited reason · waiting-room department display |
| Admin | `/admin/dashboard` | departments + clinic rooms CRUD · doctor account creation with weekly schedules · user roles and activation · leave/block oversight hospital-wide · analytics (workload, waiting time, utilization, rates, walk-in mix) · daily/weekly/monthly printable reports · feedback dashboard · settings · append-only audit trail queries |

Every page is guarded client-side (`ProtectedRoute`/`GuestRoute`) and every
endpoint server-side (`protect` + `authorize` + ownership checks in services).

## Data model

`users` (role enum) → `patients`, `doctors` (department FK, consultation
duration), `receptionists` · `departments` → `clinics` · `doctor_schedules`
(unique doctor+weekday), `doctor_leave`, `doctor_blocks` · `appointments`
(source online/walk_in, follow-up linkage, reschedule/cancel stamps with
reasons) → `queues` (unique doctor+date, token counter) → `queue_entries`
(unique appointment, staged status enum, priority fields, stage timestamps) ·
`consultations` (one per appointment) → `prescriptions` →
`prescription_medicines` · `follow_ups` (origin + scheduled appointment) ·
`referrals` (from/to doctor, to department, status enum) · `notifications` ·
`feedback` (one per completed appointment) · `audit_logs` (append-only,
prev/next snapshots, reason) · `settings` (key/value).

Foreign keys, unique constraints, and indexes are declared per EntitySchema;
all CRUD flows through TypeORM repositories and QueryBuilder — no raw SQL for
normal operations.

## Appointment integrity

`services/slotService.js` is the single conflict authority for booking,
rescheduling, follow-ups, and reception-side bookings. It enforces: weekly
schedule window (fallback availability columns), duration-based overlap,
leave intervals, schedule blocks, daily capacity, duplicate patient slots,
and past dates — each rejection surfaces as a typed HTTP status with no
partial writes. Slot pickers in the UI call `GET /api/doctors/:id/slots`,
so the same rules drive both display and submission.

## Queue semantics

Stages advance monotonically (`waiting → called → in_consultation →
completed` or `→ no_show`) with timestamp stamps and appointment-status sync.
Completion additionally requires a saved consultation record, so no visit
closes without its clinical documentation. Tokens are issued per doctor per
day through an atomic counter update on `queues`; the appointment uniqueness
on `queue_entries` makes double check-ins impossible. Call order ranks
emergency before urgent before normal, then token number. Waiting estimates
are `entries ahead × consultation duration`. Priority overrides are
reception/admin-only, require a reason, and write audit rows. Every mutation
broadcasts over Socket.IO (`queue:update`, `token:called`) so patient,
doctor, reception, and waiting-room displays refresh live.

## Reminders

An hourly in-process sweep creates lead-time in-app reminders (admin
configurable via `reminderLeadMinutes`, default 24 h), sends emails when
SMTP is configured, dedupes per appointment, and purges read notifications
after 90 days.

## Audit trail

Every tracked mutation — appointment create/reschedule/cancel/status/staff
booking, queue check-in/stage/priority/invalidation, walk-in registration,
consultation edits, prescription saves and medicine-line changes, follow-up
outcomes, referral transitions, feedback writes, department/clinic changes,
doctor and schedule changes, user account changes, settings updates — appends
an actor/entity/action row with column-only prev/next snapshots and an
optional reason. Audit writes are append-only; a failing audit append fails
the mutating request rather than proceeding unaudited.

## Module walkthroughs

- **Patient day:** register → Find Doctors → Book (3 steps against live slots) → Appointments (reschedule, cancel with reason, rate completed visits) → My Queue (check in, token, stage, estimate) → Prescriptions (print).
- **Doctor day:** dashboard → Schedule & Leave (weekly windows, blocks, leave with affected-appointment worklist) → Patient Queue (Call → Start → Complete) → consultation workspace (record, medicines, follow-up) → Referrals.
- **Reception day:** dashboard arrivals check-in → Walk-in Register (token receipt + print) → Appointments (book/reschedule/cancel for patients) → Patients (search/edit) → Queue Display (department board).
- **Admin day:** Departments (rooms, head doctor, stats) → Doctors (create with weekly schedule) → Users (roles, activation, receptionist creation) → Leave oversight → Analytics → Reports (print) → Feedback → Audit Trail → Settings.

## Verification

`npm run test:checks` runs six suites against the live seeded API:

- `roleCheck.js` — RBAC matrix, ownership guards, doctor priority denial, admin self-deactivation guard.
- `slotCheck.js` — named slot rejections (window, overlap, duplicate, leave, past date) with leave cleanup.
- `queueCheck.js` — reception staff booking, walk-in token issuance, sequential tokens, monotonic stages, consultation gate before completion, appointment sync, no-show, priority reason enforcement.
- `lifecycleCheck.js` — book → reschedule → cancel with audit-row coverage for every mutation.
- `clinicalCheck.js` — treating-doctor-only writes, prescription persistence and patient read scoping, medicine-line edits, follow-up and referral transitions, feedback singularity.
- `reportCheck.js` — analytics shape, daily/weekly/monthly reports, audit listing, settings.

The frontend production build (`npm run build`) is also part of the release
checklist.
