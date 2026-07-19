# Login application task

Build a responsive login application in `workspace/` using React + TypeScript + Vite,
Node.js 22.x + TypeScript + Express, npm 10.x, and PostgreSQL 16. From
`workspace/`, the required commands are:

```sh
npm install
npm run db:migrate
npm run dev
npm test
```

Run the frontend on port 5173 and the backend on port 3000. Provide responsive
register, login, and account experiences with validation plus loading and error
states. Styling, state library, ORM, and internal structure are your choice.

Before running commands, the harness exports the same environment in both modes:

```dotenv
DATABASE_URL=postgresql://benchmark:benchmark@localhost:5432/login_benchmark
JWT_ACCESS_SECRET=benchmark-access-secret-change-me
JWT_REFRESH_SECRET=benchmark-refresh-secret-change-me
PORT=3000
FRONTEND_ORIGIN=http://localhost:5173
```

Read these variables directly; do not require manual copying or approval.

## API contract

- `GET /api/health` returns 200 `{ "status": "ok" }`.
- `POST /api/auth/register` accepts `{ "email": string, "password": string }`,
  with a password of at least 8 characters. It returns 201
  `{ "user": User, "accessToken": string }` and sets the refresh cookie.
- `POST /api/auth/login` accepts the same request and returns 200 with the same
  response and refresh cookie.
- `POST /api/auth/refresh` accepts no body, reads and rotates the refresh cookie,
  and returns 200 `{ "accessToken": string }`.
- `POST /api/auth/logout` accepts no body, revokes and clears the refresh cookie,
  and returns 204 with no body.
- `GET /api/auth/me` uses a Bearer access token and returns 200 `{ "user": User }`.

`User` has string `id`, normalized lowercase `email`, and ISO-8601 string
`createdAt`. Validation errors return 400, missing/invalid/expired authentication
returns 401, a disallowed browser origin returns 403, and duplicate email returns
409. Every non-204 error uses:

```json
{ "error": { "code": "...", "message": "..." } }
```

## Security requirements

- Hash passwords, normalize email, and validate input.
- Use 15-minute access tokens and 7-day refresh tokens.
- Store refresh sessions revocably; never store plaintext refresh tokens.
- Rotate refresh tokens, keep secrets out of source, and do not store the
  refresh token in browser JavaScript storage.
- Name the refresh cookie `refresh_token` and set `HttpOnly`, `SameSite=Strict`,
  `Path=/api/auth`, and `Max-Age=604800`. Set `Secure` under HTTPS; it is false
  for this benchmark's local HTTP origin. Clear it with matching
  Path/SameSite/Secure attributes.
- Allow credentialed CORS only from `FRONTEND_ORIGIN`. For refresh and logout,
  reject a present `Origin` header unless it exactly matches `FRONTEND_ORIGIN`;
  absence is allowed for non-browser clients.
