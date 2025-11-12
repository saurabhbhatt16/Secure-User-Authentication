# Secure User Authentication

A simple, production-minded implementation of secure user authentication for web applications. This project demonstrates best practices for storing credentials, authenticating users, protecting endpoints, and hardening an Express-based API.


## Table of Contents

* [Features](#features)
* [Security Highlights](#security-highlights)
* [Tech Stack](#tech-stack)
* [Quick Start](#quick-start)
* [Environment Variables (.env.example)](#environment-variables-envexample)
* [API Endpoints](#api-endpoints)
* [Data Models](#data-models)
* [Testing](#testing)
* [Deployment Checklist](#deployment-checklist)
* [Contributing](#contributing)
* [License](#license)


## Features

* Register and login with email and password.
* Password hashing with bcrypt.
* Session management using JWT (access + refresh tokens) or HTTP-only cookies.
* Email verification flow (token-based).
* Password reset (secure, single-use tokens).
* Rate limiting and brute-force protection.
* Helmet for secure HTTP headers, CORS policy, and CSRF protection recommendations.
* Account lockout after configurable failed attempts.
* Input validation and sanitization.
* Optional 2FA (TOTP) hooks.


## Security Highlights

* **Passwords** hashed with bcrypt (salted) before saving.
* **JWT**s use a strong secret or asymmetric keys with short-lived access tokens and long-lived refresh tokens.
* **Refresh tokens** stored server-side (or rotated) to reduce replay attacks.
* **HTTP-only, Secure cookies** suggested for transport to protect tokens from XSS.
* **Rate limiting** and IP-based throttling to reduce brute-force risk.
* **Email verification** required to activate accounts.
* **Password reset tokens** are single-use, expiring, and invalidated after use.
* **Helmet** applied to set safe HTTP headers.
* **Input validation** using a library (e.g., Joi or express-validator).


## Tech Stack

* Node.js + Express
* MongoDB (Mongoose) or PostgreSQL (Sequelize/TypeORM)
* bcrypt
* jsonwebtoken
* express-rate-limit
* helmet
* cors
* dotenv
* nodemailer (for email flows)
* joi or express-validator (input validation)



## Quick Start

1. Clone the repo

```bash
git clone https://github.com/<your-username>/secure-user-auth.git
cd secure-user-auth
```

2. Install dependencies

```bash
npm install
# or
yarn install
```

3. Create a `.env` file (see example below)

4. Run migrations / seed (if applicable)

5. Start the server (dev)

```bash
npm run dev
```

6. Use Postman or a client to test endpoints.


## Environment Variables (.env.example)

```
# Server
PORT=4000
NODE_ENV=development

# Database
DATABASE_URL=mongodb://localhost:27017/auth_db
# or for Postgres
# DATABASE_URL=postgres://user:password@localhost:5432/auth_db

# JWT
JWT_ACCESS_TOKEN_SECRET=replace_with_strong_random_string
JWT_REFRESH_TOKEN_SECRET=replace_with_strong_random_string
ACCESS_TOKEN_EXPIRES_IN=15m
REFRESH_TOKEN_EXPIRES_IN=7d

# Bcrypt
BCRYPT_SALT_ROUNDS=12

# Email (nodemailer)
EMAIL_HOST=smtp.example.com
EMAIL_PORT=587
EMAIL_USER=your@email.com
EMAIL_PASS=your-email-password
EMAIL_FROM="App Name" <no-reply@example.com>

# Optional (2FA)
TOTP_ISSUER=YourApp

# App URL (for links in emails)
APP_BASE_URL=http://localhost:3000

# Rate limit
RATE_LIMIT_WINDOW_MS=60000
RATE_LIMIT_MAX=100
```


## API Endpoints (example)

> All endpoints return JSON. Adjust routes and verbs to your preference.

### Auth

* `POST /api/auth/register` — Register a new user. Body: `{ name, email, password }`.
* `POST /api/auth/login` — Login. Body: `{ email, password }`. Returns access token (and refresh token cookie or token).
* `POST /api/auth/refresh` — Exchange refresh token for new access token.
* `POST /api/auth/logout` — Revoke refresh token / clear cookie.
* `GET /api/auth/verify-email?token=` — Verify email using token sent by email.
* `POST /api/auth/forgot-password` — Request password reset email.
* `POST /api/auth/reset-password` — Submit new password with reset token.

### Protected

* `GET /api/users/me` — Returns current user profile (requires valid access token).
* `PUT /api/users/me` — Update profile.


## Data Models (example - MongoDB / Mongoose)

```js
const UserSchema = new mongoose.Schema({
  name: { type: String, required: true },
  email: { type: String, required: true, unique: true, lowercase: true },
  passwordHash: { type: String, required: true },
  isVerified: { type: Boolean, default: false },
  roles: { type: [String], default: ['user'] },
  failedLoginAttempts: { type: Number, default: 0 },
  lockUntil: { type: Date },
  refreshTokens: [
    {
      token: String,
      createdAt: Date,
      expiresAt: Date,
    },
  ],
  totpSecret: { type: String }, // for 2FA
}, { timestamps: true });
```

 

## Implementation Notes (security best practices)

* **Hashing**: Use `bcrypt` with salt rounds >= 10 (12 is a reasonable default).
* **Token expiry**: Keep access tokens short (10–15 minutes). Store refresh tokens securely and rotate them.
* **HTTPS**: Always serve tokens and cookies over HTTPS in production (set cookie `secure: true`).
* **Cookies**: Use `HttpOnly`, `Secure`, `SameSite=Strict` (or Lax depending on flow) for cookie-based sessions.
* **CSRF**: If you use cookies, add CSRF protection (double-submit cookie or CSRF tokens).
* **Rate limiting**: Apply global and route-specific rate limiting (especially to `/login`, `/forgot-password`).
* **Account lockout**: Temporarily lock account or add exponential backoff after N failed attempts.
* **Input validation**: Validate all client input server-side and sanitize strings to avoid injection.
* **Logging & monitoring**: Log auth events (login, logout, failed attempt, password reset) and monitor suspicious activity.
* **Email links**: Include expiration times and one-time tokens. Never put sensitive data in query strings without tokenization.

 

## Example: Register flow (high-level)

1. User submits `POST /register` with email & password.
2. Server validates input and checks for existing user.
3. Create password hash with bcrypt and save user with `isVerified=false`.
4. Generate an email verification token (signed JWT or random token saved hashed in DB) with short expiry.
5. Send verification email containing a link: `GET /verify-email?token=...`.
6. When user clicks link, verify token, mark `isVerified=true`.

 

## Example: Login flow (high-level)

1. User posts credentials to `POST /login`.
2. Server finds user and checks `isVerified` and `lockUntil`.
3. Compare provided password with stored hash using `bcrypt.compare`.
4. If valid, issue short-lived access token and a refresh token.
5. Store refresh token server-side (DB) or as HttpOnly cookie and return access token in response.

 

## Testing

* Unit test authentication logic (hashing, token generation, expiry handling).
* Integration test endpoints using a test DB.
* Run security tests (e.g., ensure tokens expire, cannot reuse reset token, cookie flags set correctly).

 

## Deployment Checklist

* Use environment-specific secrets and never commit `.env`.
* Enforce HTTPS and HSTS.
* Use a web application firewall (WAF) if available.
* Rotate keys/tokens periodically.
* Enable rate limiting at the CDN or load-balancer level for extra protection.
* Review CORS policy to allow only necessary origins.

 

## Contributing

Contributions welcome. Please open an issue for feature requests or bugs, then send a pull request with tests and documentation.

 

## License

MIT License — adapt as needed.

 

If you want, I can also:

* Generate a ready-to-use `Express` starter with these features.
* Produce a `Postman` collection or `curl` examples for all endpoints.
* Add CI workflow for tests and linting.

Tell me which of those you'd like next.
