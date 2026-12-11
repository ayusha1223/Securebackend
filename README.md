# SecureBackend

SecureBackend is a Node.js and Express API for a secure password-vault application. It provides JWT-based authentication, MFA, email verification and password recovery, encrypted vault entries, password-health utilities, audit logging, rate limiting, and administrative controls.

## Features

- User registration, login, logout, email verification, password reset, and refresh tokens
- Time-based MFA enrollment and verification
- AES-256-GCM encryption for stored vault credentials
- HMAC-SHA256 fingerprints for reuse detection without exposing plaintext passwords
- Password strength checks and secure password generation
- Vault search, categories, favourites, and password-health reporting
- User audit logs and administrator audit logs
- Admin dashboard, user management, account locking, and system settings
- Helmet security headers, CORS restrictions, request size limits, and route-specific rate limits

## Tech Stack

- Node.js 20
- Express 5
- MongoDB with Mongoose
- JWT and HTTP-only cookies
- bcrypt
- Nodemailer
- express-validator
- Helmet
- Docker

## API Routes

| Base path | Purpose |
| --- | --- |
| `/api/auth` | Registration, login, logout, email verification, password recovery, MFA, and refresh tokens |
| `/api/users` | Profile and password management |
| `/api/vault` | Vault entry CRUD, search, categories, favourites, and password health |
| `/api/utility` | Password generation, strength checks, and public system settings |
| `/api/audit` | Personal and administrator audit logs |
| `/api/admin` | Administrator statistics, users, settings, dashboard, and audit logs |

`GET /` returns a health-style status response for the running service.

## Requirements

- Node.js 20+
- npm
- MongoDB
- SMTP credentials for email-based verification and recovery
- A frontend origin allowed by the CORS configuration

## Environment Variables

Create a `.env` file in the project root:

```dotenv
PORT=5000
NODE_ENV=development
MONGO_URI=mongodb://127.0.0.1:27017/securevault

JWT_SECRET=replace-with-a-long-random-secret
REFRESH_SECRET=replace-with-a-different-long-random-secret

ENCRYPTION_KEY=64-character-hexadecimal-aes-256-key
FINGERPRINT_KEY=64-character-hexadecimal-hmac-key
# Optional only when migrating from the previous CBC implementation
OLD_ENCRYPTION_KEY=

CLIENT_URL=http://localhost:5173
EMAIL_USER=your-smtp-account@example.com
EMAIL_PASS=your-smtp-password
RECAPTCHA_SECRET_KEY=your-recaptcha-secret
```

Generate suitable encryption and fingerprint keys with:

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

Run this command twice and use separate values for `ENCRYPTION_KEY` and `FINGERPRINT_KEY`. The encryption key and fingerprint key must each be exactly 64 hexadecimal characters.

## Local Setup

```bash
npm install
npm run dev
```

The server listens on `http://localhost:5000` by default.

For a production-style start:

```bash
npm start
```

## Docker

The included Dockerfile exposes port 5000 and runs the development command:

```bash
docker build -t securebackend .
docker run --env-file .env -p 5000:5000 securebackend
```

Make sure `MONGO_URI` can reach MongoDB from inside the container. For example, use a MongoDB host reachable on the Docker network rather than `localhost` on the container.

## Encryption Migration

The project contains a one-time migration helper for data stored by the previous CBC encryption implementation:

```bash
node scripts/migrate-cbc-to-gcm.js
```

Set `MONGO_URI` and `OLD_ENCRYPTION_KEY` where applicable before running the migration. Back up the database first and verify the migrated records before discarding legacy ciphertext or keys.

## Security Notes

- Never commit `.env`, JWT secrets, database credentials, SMTP passwords, or cryptographic keys.
- Use separate, high-entropy values for `JWT_SECRET`, `REFRESH_SECRET`, `ENCRYPTION_KEY`, and `FINGERPRINT_KEY`.
- Use HTTPS and secure, SameSite cookie settings in production.
- Configure `CLIENT_URL` and CORS origins explicitly for the deployed frontend.
- Keep MongoDB, SMTP, and application secrets outside source control.
