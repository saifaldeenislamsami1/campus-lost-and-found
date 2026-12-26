# Campus Lost & Found

A campus-focused web application for reporting lost and found belongings, browsing reports, and managing report status through an administrator interface.

**Course:** CSE5531 / CSE362c — Web Design Concepts  
**University:** MSA University · **Term:** Fall 2026

## Team
- Abdalla Taha Ibrahim (237001)
- Seif Islam (230647)
- Abdelrahman Salem (231199)

## Technology
Node.js, Express, HTML, CSS, browser JavaScript, SQLite (better-sqlite3), express-session, and bcryptjs.

## Features represented in the supplied source
- Create Lost and Found reports
- Browse, search, and filter reports
- Administrator login and logout
- Administrator status updates (Active / Returned)
- SQLite-backed item and administrator records

## Run locally
Requires Node.js 20+ and npm.

```bash
npm install
```

Set a strong session secret before running.

**PowerShell**
```powershell
$env:SESSION_SECRET = "replace-with-a-long-random-secret"
```

**macOS / Linux**
```bash
export SESSION_SECRET="replace-with-a-long-random-secret"
```

Create an administrator with credentials you choose, then start the app:

```bash
node src/database/create-admin.js YOUR_USERNAME YOUR_PASSWORD
npm start
```

Open http://localhost:3000.

## API overview
| Method | Endpoint | Access | Purpose |
|---|---|---|---|
| GET | `/api/items` | Public | List reports; supports search and type filters |
| POST | `/api/items` | Public | Create a report |
| PATCH | `/api/items/:id/status` | Admin session | Update report status |
| POST | `/api/auth/login` | Public | Administrator login |
| POST | `/api/auth/logout` | Public | End session |
| GET | `/api/auth/me` | Public | Check session state |
| GET | `/api/health` | Public | Health check |

## Source snapshot limitations
This repository is based on the supplied project source archive. In that archive, `public/css/style.css` and several `public/js/*.js` files are empty; some pages use inline styles and scripts instead. The supplied backend does not include delete-report or password-change endpoints, although the accompanying report describes those workflows. The default Express in-memory session store is suitable for a prototype, not production.

The project report and presentation contain screenshots and wider feature descriptions. Those documents are not proof that every described feature exists in this source snapshot. Verify functionality against the code before submission. No production-readiness or independent test-pass claim is made here.

## Security before deployment
Use HTTPS, secure cookie settings, a persistent session store, CSRF protection, rate limiting, and reviewed input/output handling. Never commit credentials, session secrets, or database files. See [SECURITY.md](SECURITY.md).

## Repository layout
```
public/                 HTML pages and static assets
src/database/           SQLite setup and administrator creation
src/middleware/         Administrator authorization
src/routes/             Authentication and item API routes
server.js               Express application entry point
```

See [CONTRIBUTING.md](CONTRIBUTING.md) for contribution conventions and [LICENSE](LICENSE) for licensing.
