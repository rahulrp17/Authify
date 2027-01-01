# AUTHIFY

A full-stack identity and authentication platform built on the MERN stack: an **Express 5 + MongoDB API** and a **React 19 SPA** that covers the complete account lifecycle - email-OTP verification, JWT sessions with device tracking, password reset with OTP + single-use reset tokens, CSRF protection, email notifications and a security dashboard.

| | |
| --- | --- |
| **Live app** | https://authify-for-security.vercel.app |
| **API** | https://authify-0v57.onrender.com (`GET /api/health`, proxied through `/api` on the Vercel app) |
| **Backend** | Node.js 20+, Express 5, Mongoose 8, Zod 4, JWT, bcryptjs |
| **Frontend** | React 19, Vite 8, Tailwind CSS 4, React Router 7, React Hook Form + Zod, Framer Motion |

---

## Features

### Authentication
- **Register** with full name, email and strong password validation; passwords hashed with bcrypt (configurable cost, default 12).
- **Email verification** with a hashed 6-digit OTP (purpose-bound, expiry, attempt limit, resend cooldown) and a welcome email once verified. Unverified accounts cannot sign in.
- **Login** issues a JWT stored in an **HttpOnly cookie** (`authify_session`, never readable by JavaScript) and records a server-side session. "Remember me" extends the session from `JWT_EXPIRES_IN` (default 1h) to `JWT_REMEMBER_EXPIRES_IN` (default 7 days).
- **Logout** revokes the current session server-side and clears the cookie.

### Password reset
1. `POST /api/auth/forgot-password` sends a reset OTP (generic response, so account existence is never leaked).
2. `POST /api/auth/verify-reset-otp` checks the OTP and returns a short-lived, single-use **reset token** bound to that OTP.
3. `POST /api/auth/reset-password` sets the new password, revokes **all** sessions and sends a confirmation email.

### Account and security dashboard
- **Overview**: account status, verification state, last login and quick stats.
- **Profile**: update full name and avatar (stored as a size-capped data URL).
- **Security**: change password (requires current password, rejects reuse) - revokes every other session and sends a security notification email.
- **Sessions**: list active sessions with device / user-agent and last-used time, revoke any individual session, and see which one is current.
- **Delete account**: requires password confirmation, deletes the user together with all sessions and OTP records, and sends a final notification email.

### Hardening
- **CSRF protection**: double-submit cookie token (`GET /api/auth/csrf` + `X-CSRF-Token` header) plus an Origin allow-list check on state-changing requests.
- **Rate limiting** on general API traffic, registration, login, OTP and password-reset routes.
- **Zod validation** on every request body and **fail-fast environment validation** (`src/config/env.js`) - production refuses to boot with missing or weak secrets.
- **Helmet**, strict CORS allow-list with credentials, JSON body-size limits, `Cache-Control: no-store` on API responses.
- **Session hygiene**: MongoDB TTL indexes auto-expire sessions and OTP records; every authenticated request verifies the JWT and confirms the matching session exists, is not revoked and has not expired. Changing or resetting a password revokes the affected sessions.
- **Email delivery**: Brevo HTTPS API, then Resend HTTPS API, then SMTP (via Nodemailer). In development/test an in-memory "capture" transport is used when nothing is configured - tests can read the latest OTP without a real mailbox.

---

## Tech stack

| Layer | Tools |
| --- | --- |
| Backend | Express 5, Mongoose 8, MongoDB, jsonwebtoken, bcryptjs, Zod 4, Nodemailer, Helmet, express-rate-limit, cookie-parser |
| Frontend | React 19, Vite 8, Tailwind CSS 4, React Router 7, Axios, React Hook Form + Zod, Framer Motion, lucide-react, Sonner toasts |
| Testing | Vitest 5 + Supertest + mongodb-memory-server (23 tests across auth and user suites) |
| Tooling | ESLint 10, Prettier, Vercel (frontend) + Render (API) |

---

## Repository layout

```
Authify/
- backend/
  - src/
    - config/          env validation, MongoDB connection
    - controllers/     authController, userController
    - middleware/      authenticate, csrf, errorHandler, rateLimiters, validate
    - models/          User, Session, OtpToken
    - routes/          /api/auth, /api/user
    - services/        authService, otpService, tokenService, emailService, templates
    - utils/           AppError, asyncHandler, cookies, crypto, response, serializeUser
    - validators/      Zod schemas
  - scripts/           migrate-mysql-users.js (optional legacy import)
  - tests/             Vitest + Supertest suites and helpers
- frontend/
  - src/
    - pages/           public (landing), auth (login, register, verify, forgot, reset), dashboard (overview, profile, security, sessions)
    - components/      common UI, layout, dashboard panels, marketing sections
    - context/         AuthProvider
    - hooks/           useCountdown, usePasswordStrength, useSessions
    - layouts/         PublicLayout, AuthLayout, DashboardLayout
    - routes/          AppRoutes, ProtectedRoute, PublicOnlyRoute
    - services/        axios client, authService, userService
  - vercel.json        /api/* rewrite to the Render API
```

---

## Getting started

### Prerequisites

- Node.js **20+** and npm
- MongoDB running locally (`mongodb://127.0.0.1:27017/authify`) or a MongoDB Atlas connection string

### 1. Backend

```bash
cd backend
npm install
cp .env.example .env        # Windows: copy .env.example .env
npm run dev                 # node --watch src/server.js -> http://localhost:5000
```

For local development, secrets shorter than 32 characters fall back to random values (and sessions/OTPs are invalidated whenever the server restarts). In production the API **requires** real secrets of at least 32 characters.

Useful `.env` values for local work:

```env
NODE_ENV=development
PORT=5000
MONGODB_URI=mongodb://127.0.0.1:27017/authify
JWT_SECRET=replace-with-at-least-32-random-characters
COOKIE_SECRET=replace-with-at-least-32-random-characters
OTP_HASH_SECRET=replace-with-at-least-32-random-characters
CLIENT_URL=http://localhost:5173
```

Without an email provider configured, verification and reset OTPs are captured in memory instead of being sent (see `src/services/emailService.js`), so you can develop the whole flow without SMTP.

### 2. Frontend

```bash
cd frontend
npm install
cp .env.example .env        # Windows: copy .env.example .env
npm run dev                 # http://localhost:5173
```

| Variable | Default | Purpose |
| --- | --- | --- |
| `VITE_APP_NAME` | `AUTHIFY` | Public app name |
| `VITE_API_URL` | `/api` | Axios base URL |
| `VITE_API_PROXY_TARGET` | `http://127.0.0.1:5000` | Dev/preview proxy target for `/api` |

---

## Environment reference (`backend/.env.example`)

| Variable | Notes |
| --- | --- |
| `NODE_ENV` | `development` / `test` / `production` |
| `PORT` | API port (default `5000`) |
| `MONGODB_URI` | MongoDB connection string |
| `JWT_SECRET`, `JWT_EXPIRES_IN`, `JWT_REMEMBER_EXPIRES_IN`, `RESET_TOKEN_EXPIRES_IN` | Signing secret (>= 32 chars in production) and token lifetimes (`1h`, `7d`, `10m`) |
| `COOKIE_SECRET`, `COOKIE_SAME_SITE`, `COOKIE_DOMAIN` | Cookie signing and attributes (`none` is required for cross-site production cookies over HTTPS; `lax` for local dev) |
| `OTP_HASH_SECRET`, `OTP_EXPIRES_MINUTES`, `OTP_MAX_ATTEMPTS`, `OTP_RESEND_SECONDS` | OTP hashing and policy |
| `BCRYPT_ROUNDS` | 10-14 (default `12`) |
| `CLIENT_URL` | Comma-separated allowed frontend origins |
| `BREVO_API_KEY`, `RESEND_API_KEY`, `SMTP_HOST`, `SMTP_PORT`, `SMTP_SECURE`, `SMTP_USER`, `SMTP_PASS` | Email transport - precedence: Brevo -> Resend -> SMTP |
| `EMAIL_FROM_NAME`, `EMAIL_FROM_ADDRESS` (or `EMAIL_FROM`) | Sender identity |
| `RATE_LIMIT_DISABLED` | Only for automated tests |
| `LEGACY_MYSQL_*` | Optional - only for `npm run migrate:users` |

---

## API reference

Base URL: `/api`

### Auth (`/api/auth`)

| Method | Route | Auth | Purpose |
| --- | --- | --- | --- |
| GET | `/csrf` | - | Issue CSRF token cookie |
| POST | `/register` | - | Create account and send verification OTP |
| POST | `/verify-email` | - | Verify email with OTP |
| POST | `/resend-otp` | - | Resend verification OTP (cooldown enforced) |
| POST | `/login` | - | Sign in and set session cookie (`remember` optional) |
| POST | `/logout` | Cookie | Revoke session and clear cookie |
| GET | `/me` | Cookie | Current user |
| POST | `/forgot-password` | - | Send password-reset OTP |
| POST | `/verify-reset-otp` | - | Exchange reset OTP for a single-use reset token |
| POST | `/reset-password` | - | Set new password using the reset token |

### Account (`/api/user`, all authenticated)

| Method | Route | Purpose |
| --- | --- | --- |
| GET | `/profile` | Get profile |
| PUT | `/profile` | Update full name / avatar |
| PUT | `/change-password` | Change password (revokes other sessions) |
| DELETE | `/account` | Delete account (password confirmation required) |
| GET | `/sessions` | List active sessions |
| DELETE | `/sessions/:sessionId` | Revoke a session |

State-changing requests must send the `X-CSRF-Token` header matching the signed `authify_csrf` cookie and come from an allowed `Origin`.

---

## Scripts

### Backend (`backend/`)

| Script | Description |
| --- | --- |
| `npm run dev` | Start with file watching |
| `npm start` | Start in production mode |
| `npm test` | Vitest run (Supertest + in-memory MongoDB; no external services needed) |
| `npm run test:watch` | Vitest watch mode |
| `npm run lint` / `npm run format` | ESLint / Prettier |
| `npm run migrate:users` | Import users from a legacy MySQL `tbl_users` table (`LEGACY_MYSQL_*`) |

### Frontend (`frontend/`)

| Script | Description |
| --- | --- |
| `npm run dev` | Vite dev server on port 5173 with `/api` proxy |
| `npm run build` | Production build to `dist/` |
| `npm run preview` | Preview the build (also proxies `/api`) |
| `npm run lint` | ESLint |

---

## Deployment notes

- **Frontend (Vercel)**: `frontend/vercel.json` rewrites `/api/:path*` to `https://authify-0v57.onrender.com/api/:path*`, so the browser talks to the API same-origin and cookies stay first-party. Update the destination if you host the API elsewhere.
- **Backend (Render or any Node host)**: build `npm ci --omit=dev`, start `npm start`, health check `GET /api/health`.
- **Production environment**: set `NODE_ENV=production`, three unique 32+ character secrets (`JWT_SECRET`, `COOKIE_SECRET`, `OTP_HASH_SECRET`), `MONGODB_URI`, `CLIENT_URL` (your deployed frontend origin), `COOKIE_SAME_SITE=none` (HTTPS), and one email provider (`BREVO_API_KEY` + verified `EMAIL_FROM_ADDRESS`, or `RESEND_API_KEY`, or SMTP credentials). The API refuses to start if a required value is missing.
- **Cross-site cookies**: if the frontend and API end up on different sites without a rewrite proxy, browsers require `Secure` + `SameSite=None` cookies; prefer the same-origin rewrite whenever possible.

---

## Author

**Rahul R** - MERN Stack Developer

- GitHub: [github.com/rahulrp17](https://github.com/rahulrp17)
- Email: [rahulrp4021@gmail.com](mailto:rahulrp4021@gmail.com)
- Portfolio: [rahul-uiux-dev.vercel.app](https://rahul-uiux-dev.vercel.app)
