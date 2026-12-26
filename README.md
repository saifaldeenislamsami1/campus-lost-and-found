# Campus Lost & Found

A campus-focused web application for reporting lost and found belongings, browsing reports, and allowing an administrator to manage item status. Developed for **Web Design Concepts (CSE5531 / CSE362c)** at **MSA University**.

> This repository contains the source package supplied for the project. The project report and presentation describe a broader UI and feature set than some parts of the ZIP currently implement. See [Implementation status](#implementation-status) before treating this as a production-ready system.

## Project team

- Abdalla Taha Ibrahim — 237001
- Seif Islam — 230647
- Abdelrahman Salem — 231199

## Overview

The system is intended to centralize campus lost-item information. Students and visitors can submit Lost or Found reports and browse/search report records. An administrator can sign in and change report status.

## Technology stack

- **Frontend:** HTML, CSS, browser JavaScript
- **Backend:** Node.js and Express
- **Database:** SQLite using `better-sqlite3`
- **Authentication:** `express-session` and `bcryptjs`

## Features in the supplied source

- Submit Lost and Found reports with item name, description, location, and date.
- Browse all reports.
- Search reports by item name, description, or location.
- Filter reports by Lost or Found.
- Administrator login and logout.
- Administrator-only status updates (Active / Returned).
- SQLite tables for item reports and administrator users.
- Server-side validation of required fields and allowed report/status values.
- Parameterized SQLite queries for item search and writes.

## Repository structure

```text
.
├── public/
│   ├── index.html
│   ├── browse.html
│   ├── report.html
│   ├── login.html
│   ├── admin.html
│   ├── css/                # Shared stylesheet directory (currently empty)
│   └── js/                 # Shared script directory (currently empty)
├── src/
│   ├── database/
│   │   ├── db.js
│   │   └── create-admin.js
│   ├── middleware/
│   │   └── requireAdmin.js
│   └── routes/
│       ├── auth.js
│       └── items.js
├── server.js
├── package.json
└── package-lock.json
```

## Getting started

### Requirements

- Node.js 20 or a compatible current LTS release
- npm

### Install dependencies

```bash
npm install
```

### Configure the session secret

Set a strong secret in your environment before starting the app. Do not commit secrets.

PowerShell:

```powershell
$env:SESSION_SECRET = "replace-with-a-long-random-secret"
```

macOS / Linux:

```bash
export SESSION_SECRET="replace-with-a-long-random-secret"
```

### Create an administrator

```bash
node src/database/create-admin.js YOUR_USERNAME YOUR_PASSWORD
```

Choose your own credentials. Do not use the example credentials from screenshots or documentation. The password is stored as a bcrypt hash.

### Run the server

```bash
npm start
```

For development with Node's watch mode:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). The SQLite database is created under `data/campus.db` on first server start; the `data/` directory is intentionally excluded from version control.

## API reference

| Method | Endpoint | Access | Description |
|---|---|---|---|
| `GET` | `/api/items` | Public | List reports; optional `search` and `type=Lost\|Found` query parameters |
| `POST` | `/api/items` | Public | Create a report |
| `PATCH` | `/api/items/:id/status` | Admin session | Change status to `Active` or `Returned` |
| `POST` | `/api/auth/login` | Public | Start an administrator session |
| `POST` | `/api/auth/logout` | Public | End the current session |
| `GET` | `/api/auth/me` | Public | Check login state |
| `GET` | `/api/health` | Public | Server and database health check |

Example report body:

```json
{
  "item_name": "Blue water bottle",
  "description": "Blue bottle with a pink stripe",
  "location": "Near gate 4",
  "report_date": "2026-12-18",
  "report_type": "Found"
}
```

## Data model

**`items`** stores `id`, `item_name`, `description`, `location`, `report_date`, `report_type`, `status`, and `created_at`. Report type is constrained to `Lost` or `Found`; status is constrained to `Active` or `Returned`.

**`users`** stores `id`, unique `username`, bcrypt password hash, and `role`.

## Security notes

The supplied backend uses bcrypt password hashes, session-based administrator authorization, parameterized SQL statements, and server-side validation. Before deployment, replace the development fallback session secret, use a persistent production session store, configure secure cookies for HTTPS, add rate limiting and CSRF protections, and review all routes and input handling.

## Implementation status and known gaps

The ZIP is the source of truth for this repository. During repository preparation, the following were observed directly in that package:

- `public/css/style.css` is an empty file.
- `public/js/admin.js`, `browse.js`, `main.js`, and `report.js` are empty files.
- The supplied HTML pages contain inline styles and scripts rather than references to those empty shared assets.
- The current item routes implement listing, creation, and status updates; a delete endpoint and password-change endpoint are not present in the supplied backend files.
- The current administrator HTML dashboard offers status changes and logout; its supplied source does not include a delete action or password-change page.
- `express-session` is configured without a persistent store, so sessions use the default in-memory store.
- A restart-based database persistence check should be run locally before making a claim about persistence. SQLite is configured as the storage engine, but this repository snapshot has not been independently exercised as part of publishing.

The accompanying presentation and report show additional screens and describe a wider feature set. Treat those as project documentation/evidence, not proof that all such functions exist in the source snapshot.

## Testing

No automated test suite is included in the supplied source package. Before submission or deployment, verify at minimum:

1. A new report is created and appears in the public listing.
2. Search and Lost/Found filtering return expected results.
3. Missing fields and invalid report types are rejected by the server.
4. An unauthenticated status update returns HTTP `401`.
5. A logged-in administrator can update status.
6. Login/logout behavior is correct.
7. Records remain available after a full server restart.

## Academic context

Course: CSE5531 / CSE362c — Web Design Concepts  
University: MSA University  
Term: Fall 2026

---

**Campus Lost & Found** — One place to report. One place to search.
