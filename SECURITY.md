# Security Policy

## Supported version
Security reports should target the latest repository state on the `main` branch.

## Reporting a vulnerability
Please do not publish credentials, session cookies, personal data, or exploit details in a public issue. Contact the project maintainers privately through the repository owner's GitHub profile and include:
- A concise description and impact
- Steps to reproduce in a local test environment
- Any suggested mitigation

## Deployment safeguards
Before exposing this prototype publicly:
- Set a long, random `SESSION_SECRET` outside source control.
- Use HTTPS and secure, HttpOnly, SameSite cookies.
- Replace the default in-memory session store with a persistent store.
- Add CSRF protection and rate limiting, especially to authentication and report submission.
- Validate and constrain all input on the server.
- Avoid rendering user-submitted content as HTML.
- Keep dependencies patched and never commit database files or credentials.
