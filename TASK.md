# Login application task

Build a responsive login application in `workspace/` using React + TypeScript + Vite,
Node.js + TypeScript + Express, and PostgreSQL 16. From `workspace/`,
the required commands are:

```sh
npm install
npm run db:migrate
npm run dev
npm test
```

Run the frontend on port 5173 and the backend on port 3000. Provide responsive
register, login, and account experiences with validation plus loading and error
states. Styling, state library, ORM, and internal structure are your choice.

## API contract

- `GET /api/health`
- `POST /api/auth/register`
- `POST /api/auth/login`
- `POST /api/auth/refresh`
- `POST /api/auth/logout`
- `GET /api/auth/me`

Registration and login return `{ user, accessToken }` and set the refresh token
as an HttpOnly cookie. Refresh rotates that cookie and returns `{ accessToken }`.
Logout revokes and clears it with HTTP 204. `me` uses a Bearer access token.
Users contain `id`, `email`, and `createdAt`. Errors use:

```json
{ "error": { "code": "...", "message": "..." } }
```

## Security requirements

- Hash passwords, normalize email, and validate input.
- Use 15-minute access tokens and 7-day refresh tokens.
- Store refresh sessions revocably; never store plaintext refresh tokens.
- Rotate refresh tokens, keep secrets out of source, and do not store the
  refresh token in browser JavaScript storage.
