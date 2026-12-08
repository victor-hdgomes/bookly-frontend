# Bookly — appointment booking platform

A two-sided booking SaaS: businesses publish their services and staff, clients book
a slot. Scheduling, staff management, service catalogue, financials and subscription
billing in one panel.

> This repository is the frontend. The NestJS API that backs it is a private
> repository, so running this locally needs `NEXT_PUBLIC_API_URL` pointed at an
> instance of that API. The hosted demo is currently offline.

## Stack

| Layer | Tech |
| --- | --- |
| Framework | Next.js (App Router, route groups) |
| Language | TypeScript |
| Server state | TanStack React Query |
| UI | Radix UI primitives + Tailwind CSS, class-variance-authority |
| Forms | React Hook Form + Zod resolvers |
| HTTP | Axios with a shared error interceptor |
| i18n | i18next |
| Auth | Google OAuth, session via an httpOnly cookie |

## Running it

```bash
npm install
cp .env.example .env
npm run dev
```

| Variable | Purpose |
| --- | --- |
| `NEXT_PUBLIC_API_URL` | Base URL of the Bookly API |
| `NEXT_PUBLIC_GOOGLE_AUTH_URL` | OAuth entry point on the API |

## How it is organised

Routing splits on **who is looking**, using App Router route groups:

```
src/app/
  (public)/            landing, subscription success/cancel
  (logged-panel)/
    client/            browse companies, book, appointments, profile
    company/           appointments, employees, services, transactions, settings
```

`SelectedCompanyContext` carries the active business across the company panel, so a
user who owns more than one business switches context without a reload.
`AuthContext` wraps session state; `src/app/api/me/route.ts` is a route handler that
reads the httpOnly cookie server-side, keeping the token out of client JavaScript.

### The booking flow

The client-facing booking screen (`client/companies/[id]`) is a four-step wizard —
**service → professional → date & time → confirm**. Rather than one large component,
each concern is its own hook:

| Hook | Responsibility |
| --- | --- |
| `useBookingState` | the wizard's selections |
| `useBookingNavigation` | step transitions and guards |
| `useCalendarDates` / `useCalendarScroll` | the horizontal date strip |
| `useAvailableSlots` | slots from the API for the chosen professional and day |
| `useFilteredTimeSlots` | drops slots already in the past |
| `useBookingConfirmation` / `useCreateBooking` | summary and submission |

The "any professional" path resolves to a concrete employee at confirmation time
(`_utils/employeeUtils.ts`), so the client never has to care who is free.

### Company panel

Appointments, employee activation/deactivation, services grouped into service
groups, a transactions view with financial stats (`useFinancialStats`), and a
subscription gate that locks the dashboard when billing lapses.

Every route ships a `loading.tsx`, so navigation streams a skeleton instead of
blocking on the API.
