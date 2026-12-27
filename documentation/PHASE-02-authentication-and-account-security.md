# Phase 2 — Authentication and Account Security

## Objective

Provide secure registration, login, OTP verification, Google authentication, password recovery, profile access, and JWT session management.

## Account Model

The custom user model contains a unique email, customer/shop-owner role, account type, Google subject and picture, phone number, profile picture, verification state, and staff status.

## Email and Password Registration

1. React submits a normalized email and password.
2. Django validates the password and account details.
3. Django creates a hashed OTP challenge without creating the user.
4. Gmail SMTP delivers a six-digit code.
5. OTP verification creates the user and consumes the challenge.

## Google Authentication

Django verifies Google ID-token signature, audience, issuer, expiry, and email verification. The backend signs in existing linked accounts, links verified local emails, rejects subject conflicts, or starts a new-account OTP challenge.

Browser-supplied names and email claims are not trusted.

## Password Recovery

Password reset uses the shared OTP challenge system. Unknown-account requests use a generic response to reduce account enumeration.

## OTP Controls

- Six-digit cryptographically generated code
- Five-minute expiry
- Five incorrect attempts
- Sixty-second resend cooldown
- Maximum of four sends in fifteen minutes
- Successful verification deletes the challenge
- Stale challenges are cleaned opportunistically

Plain OTP values are not stored in the database.

## Gmail SMTP

Gmail SMTP uses an account and Google App Password stored outside source control. Delivery failures return controlled API errors and exclude secrets or OTP values from logs. Real delivery requires a real Gmail test.

## Sessions

- Access JWTs remain in React memory.
- Refresh JWTs use the `ridesharex_refresh` HTTP-only cookie.
- Refresh tokens rotate and are blacklisted after rotation.
- The cookie uses restricted path and `SameSite=Lax`; production uses `Secure`.

## Authentication API

- `POST /api/auth/register/`
- `POST /api/auth/register/verify/`
- `POST /api/auth/login/`
- `POST /api/auth/google/`
- `POST /api/auth/google/complete/`
- `POST /api/auth/password/forgot/`
- `POST /api/auth/password/reset/`
- `POST /api/auth/otp/resend/`
- `GET /api/auth/me/`
- `POST /api/auth/refresh/`
- `POST /api/auth/logout/`

## Verification Status

Authentication code and configuration documentation exist. Real Google, Gmail, refresh-cookie, and full database test results remain external verification requirements.
