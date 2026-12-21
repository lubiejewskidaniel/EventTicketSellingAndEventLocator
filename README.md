# EventEase

**Event discovery & ticketing | Full-stack engineering case study**

React 19 · Vite 6 · Express 4 · SQLite · Leaflet

EventEase is an academic full-stack application exploring how local event discovery, interactive maps, account management and ticket booking can coexist in a single experience. It demonstrates the progression from a client-side interface to a modular server-side API with persistent data and session-based authentication.

## Product capabilities

| Capability | Implementation focus |
| --- | --- |
| Event discovery | Browse and filter available events |
| Interactive maps | Explore event locations through Leaflet |
| Account access | Registration and session-based login |
| Ticket booking | Ticket and booking workflows backed by SQLite |
| User roles | Distinction between regular users and administrators |

## System architecture

The Express application separates server startup from application configuration. Routes, controllers, middleware and data access objects (DAOs) provide distinct responsibilities between the HTTP interface and persistence layer.

```mermaid
flowchart LR
    U[User] --> F[React and Vite frontend]
    F --> M[Leaflet map]
    F --> A[Express API]
    A --> R[Routes and middleware]
    R --> C[Controllers]
    C --> D[Data access objects]
    D --> DB[(Application SQLite)]
    R --> S[(Session SQLite)]
```

### API boundaries

| Route prefix | Responsibility |
| --- | --- |
| `/api/events` | Event-related operations |
| `/api/tickets` | Ticket-related operations |
| `/api/bookings` | Booking-related operations |
| `/api/users` | User-related operations |

## Repository structure

```text
eventease/
├── backend/
│   ├── controllers/
│   ├── daos/
│   ├── middlewares/
│   ├── routes/
│   ├── app.mjs
│   └── server.mjs
├── frontend/
└── database/
```

## Technology decisions

- **React and Vite:** component-based client interface and development tooling.
- **Leaflet:** interactive geographic context for event discovery.
- **Express and ES modules:** a modular HTTP API with centralised middleware configuration.
- **SQLite:** lightweight persistence, including a separate session store.
- **bcrypt and express-session:** dependencies supporting password hashing and session-based authentication.

## Local development

Use a supported Node.js version and npm. Review configuration and replace the checked-in database contents with sanitised development data before running the application. Do not use real user information or production credentials.

In one terminal, from the repository root:

```bash
cd eventease/backend
npm ci
node server.mjs
```

The server is configured to listen on port 3000.

In a separate terminal, from the repository root:

```bash
cd eventease/frontend
npm ci
npm run dev
```

Open the local URL displayed by Vite. Register a fresh test account if required. The frontend also provides build and lint scripts.

## Engineering reflection

This repository preserves an academic prototype, not an audited production ticketing platform. Its primary strengths are the separation of API responsibilities, database-backed workflows and integration of map-based discovery with a React interface.

Areas for further development include:

- Refining frontend component boundaries and state management.
- Completing the direct ticket-booking interaction from map marker popups.
- Expanding automated tests, accessibility evaluation and error handling.
- Reviewing authentication, role enforcement, session lifetime and data hygiene before deployment.
- Introducing transaction-safe inventory management and payment integration if commercial ticketing is required.

No live payment processing, production scalability or security certification is claimed. The backend currently has a placeholder test script; runtime verification is not part of this documentation update.

## Author

**Daniel Lubiejewski** — Software engineering portfolio

[GitHub profile](https://github.com/lubiejewskidaniel) · [Code Consulting Studio](https://codeconsultingstudio.com/)
