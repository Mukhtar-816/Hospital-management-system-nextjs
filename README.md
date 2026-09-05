<div align="center">

<img src="public/medcloud-mark.svg" alt="MedCloud Hospital Management" width="760" />

# MedCloud Hospital Management System

A role-based hospital portal built with Next.js, TypeScript, PostgreSQL, and Tailwind CSS.

</div>

## Demo Video

<!-- Replace the source below with the final project demonstration video when available. -->

<video src="https://github.com/user-attachments/assets/86d105ab-91e1-4147-9d03-f8075714209d" controls autoplay loop muted width="100%"></video>

> **Video placeholder:** This section is reserved for the project walkthrough and feature demonstration.

The README header uses the custom SVG mark at [`public/medcloud-mark.svg`](public/medcloud-mark.svg).

## What It Does

MedCloud gives each hospital role a focused workspace:

| Role | Main capabilities |
| --- | --- |
| **Patient** | Dashboard, profile, appointments, appointment requests, medical records, notifications |
| **Doctor** | Dashboard, appointments, patient interactions, profile, notifications |
| **Receptionist** | Dashboard, patient management, appointments, requests, profile |
| **Admin** | User management, dashboards, appointment statistics, system oversight |

The app includes authentication, role-based route protection, appointment workflows, patient records, doctor search, notifications, and dashboard reporting.

## Stack

- Next.js `16.2.4` with the App Router
- React `19.2.4` and TypeScript
- PostgreSQL through the `pg` package
- JWT-based authentication with secure cookies
- Tailwind CSS 4
- Leaflet and React Leaflet for map input
- Recharts for dashboard charts
- Framer Motion for UI animation
- Biome for formatting and linting

## Database Design

This project is centered around a PostgreSQL relational database. The ERD below shows the main entities and their relationships:

<p align="center">
	<img src="ERD/diagram-export-5-11-2026-10_26_46-AM.png" alt="MedCloud hospital management system entity relationship diagram" width="100%" />
</p>

The schema connects:

- Users to roles and permissions through `UserRole` and `RolePermission`
- Patients, doctors, and receptionists to user accounts
- Appointment requests to patients and receptionists
- Appointments to patients, doctors, receptionists, and requests
- Clinical interactions to appointments
- Prescriptions and diagnoses to clinical interactions
- Notifications to user accounts

SQL schema files are kept in `src/scripts/` and are applied in the setup steps below.

## Run Locally

### Requirements

- Node.js with npm
- PostgreSQL
- A database created for the application

### Install

```bash
git clone https://github.com/mukhtar-x/Hospital-Management-System-Nextjs-2026.git
cd Hospital-Management-System-Nextjs-2026
npm install
```

### Configure environment variables

Create `.env.local` in the project root:

```env
DATABASE_URL=postgresql://username:password@localhost:5432/medcloud
JWT_SECRET=replace_with_a_long_random_secret
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

Do not commit `.env.local` or real credentials.

### Initialize PostgreSQL

Run the SQL scripts in this order:

```bash
psql "$DATABASE_URL" -f src/scripts/tables.sql
psql "$DATABASE_URL" -f src/scripts/keysandconstraints.sql
psql "$DATABASE_URL" -f src/scripts/definedValues.sql
psql "$DATABASE_URL" -f src/scripts/triggers.sql
```

### Start the app

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Available Scripts

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Create a production build |
| `npm run start` | Start the production server |
| `npm run lint` | Check the project with Biome |
| `npm run format` | Format files with Biome |

## Main Routes

```text
/                         Landing page
/login                    Login
/register                 Patient registration
/patient/dashboard        Patient dashboard
/doctor/dashboard         Doctor dashboard
/receptionist/dashboard   Receptionist dashboard
/admin/dashboard          Admin dashboard
/notifications            Notifications
/unauthorized             Access-denied page
```

API endpoints are organized under `src/app/api/` by authentication, users, patients, doctors, receptionists, appointments, requests, and notifications.

## Project Structure

```text
Hospital-Management-System-Nextjs-2026/
├── public/
│   └── medcloud-mark.svg       # Project mark used by this README
├── ERD/
│   └── diagram-export-5-11-2026-10_26_46-AM.png # Database ERD
├── src/
│   ├── app/                    # Pages, layouts, and API routes
│   │   ├── admin/
│   │   ├── doctor/
│   │   ├── patient/
│   │   ├── receptionist/
│   │   └── api/
│   ├── components/             # Shared UI and dashboard components
│   ├── lib/                    # Auth, database, services, logging, utilities
│   ├── scripts/                # PostgreSQL schema and seed SQL
│   └── proxy.ts                # Request protection and role checks
├── next.config.ts
├── package.json
├── tsconfig.json
└── biome.json
```

## Database and Security Notes

- PostgreSQL access is managed through a shared connection pool in `src/lib/db.ts`.
- Multi-step writes use a transaction helper with commit and rollback handling.
- Passwords are intended to be hashed before storage.
- JWT authentication uses the `JWT_SECRET` environment variable.
- Keep database credentials and secrets outside source control.
- This project is for development and educational use; review authorization and deployment settings before production use.

## Troubleshooting

**Database connection errors**

Check `DATABASE_URL`, confirm PostgreSQL is running, and verify the schema scripts were applied.

**Authentication errors**

Set a stable `JWT_SECRET` in `.env.local` and restart the development server after changing environment variables.

**Map or image issues**

Confirm the browser can load assets from `public/` and that the application is running through the Next.js dev server.

**Build or lint failures**

Run:

```bash
npm run lint
npm run build
```

Then fix the first reported error before investigating later messages.

## Project Context

This is my **Semester 4 project from 2026**: a full-stack Hospital Management System rebuilt with Next.js. It extends the earlier console-oriented hospital management work into a browser-based, role-aware system.

## License

No license file is currently included. Add an appropriate license before distributing the project.
