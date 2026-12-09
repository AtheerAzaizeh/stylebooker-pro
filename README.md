# StyleBooker Pro — Barbershop Booking App

Online appointment booking for a barbershop, built as a demo project. Customers pick a day and a free time slot, confirm with a one-time SMS code, get a reminder the day before, and can cancel by replying to the SMS. The barber manages the calendar from an admin page.

It runs as a web app, as an installable PWA, and as Android and iOS apps through Capacitor. The interface is in Hebrew, right to left.

## Features

**Customers**
- Choose a day and a 40-minute slot within working hours. Booked and closed slots are not offered.
- Confirm the booking with a 6-digit code sent by SMS. The booking is created only after the code is verified.
- An SMS reminder 24 hours before the appointment. Replying `0` cancels it.

**Barber (admin)**
- Log in with an admin account (Supabase Auth plus an `admin` role).
- See all bookings in a calendar, add bookings for walk-in or phone customers, edit or delete them.
- Close and reopen individual slots.

**Security**
- Row Level Security on every table, with role checks through a `has_role` function.
- Rate limits on sending codes and on verification attempts, stored in Postgres.
- Codes are consumed atomically with `UPDATE ... RETURNING`, so one code makes one booking. A partial unique index prevents two active bookings in the same slot.
- The booking functions accept requests only from the site's own origin (CORS), normalize phone numbers, mask them in logs and return generic error messages.

## Tech stack

| Part | Technologies |
| --- | --- |
| Front end | React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui, TanStack Query, React Hook Form, Zod |
| Back end | Supabase: Postgres, Auth, Row Level Security, Edge Functions (Deno) |
| SMS | [SMS Gateway for Android](https://sms-gate.app) API, with a webhook for replies |
| Apps | PWA (vite-plugin-pwa, Workbox), Capacitor for Android and iOS |
| Hosting | Vercel |

## Edge Functions

| Function | What it does |
| --- | --- |
| `send-sms` | Sends a verification code (rate limited) |
| `verify-code` | Checks a code (rate limited) |
| `create-booking` | Consumes the code and creates the booking if the slot is free and open |
| `admin-create-booking` | Lets an admin add a booking without a code |
| `send-reminders` | Sends the next day's reminders; meant to run hourly from `pg_cron` |
| `sms-webhook` | Receives SMS replies and cancels the booking when the reply is `0` |
| `register-webhook` | Registers `sms-webhook` with the SMS gateway |
| `create-admin` | Lets an existing admin create another admin |

Database tables: `bookings`, `closed_slots`, `verification_codes`, `profiles`, `user_roles`, `rate_limits` (see `supabase/migrations`).

## Running locally

```bash
npm install
cp .env.example .env    # fill in your Supabase project values
npm run dev
```

Edge Function secrets (set with `supabase secrets set`): `SMS_GATEWAY_LOGIN`, `SMS_GATEWAY_PASSWORD`. Supabase provides `SUPABASE_URL` and `SUPABASE_SERVICE_ROLE_KEY`.

### Mobile apps

```bash
npm run build
npx cap sync android    # or ios
npx cap open android
```

Release builds read `android/app/keystore.properties`, which you create locally. It is not in the repository.

## Project structure

```text
src/pages/                 Booking page, admin page, privacy policy
src/components/booking/    Day and time selectors, booking form, SMS verification
src/components/admin/      Admin login and calendar
src/hooks/                 Bookings, closed slots, auth
src/lib/constants.ts       Working hours, slot length and business details
supabase/functions/        Edge Functions and shared security helpers
supabase/migrations/       Tables, Row Level Security policies, security fixes
```

The project started from a [Lovable](https://lovable.dev) scaffold (Vite, React, shadcn/ui).
