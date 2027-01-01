# Auth Service (Exam Bank)

Identity, authentication, and account management microservice for the Exam Bank platform. It issues HS256 JWT access tokens and rotating refresh tokens, handles Google OAuth2 code exchange, enforces Redis-backed brute-force limits, manages manual subscription payment reviews, streams admin/contributor presence over SSE, and records security audit logs.

Status: Active course and portfolio project. Part of the Exam Bank multi-service suite alongside [exam_service](https://github.com/tvhoang2910/exam_service), [study_service](https://github.com/tvhoang2910/study_service), [community_service](https://github.com/tvhoang2910/community_service), [notification_service](https://github.com/tvhoang2910/notification_service), and [Exam Web](https://github.com/tvhoang2910/Chuyen_de_cong_nghe_Japan).

Default context path: `/api/v1/auth`  
Default port: `8080`  
Health check: `GET /api/v1/auth/actuator/health`

## Scope and boundaries

This service owns user identity, roles (`USER`, `CONTRIBUTOR`, `ADMIN`), session revocation, profile media, push subscriptions, and subscription purchase approvals. It publishes user profile and push subscription sync events to RabbitMQ (`auth.events`) so downstream services (`community_service`, `notification_service`) read from local projections instead of making synchronous HTTP calls.

## Tech stack

- Java 21, Spring Boot 4.0.3, Maven Wrapper (`mvnw` / `mvnw.cmd`)
- Spring MVC, Spring Validation, Spring Security, OAuth2 Client, OAuth2 Resource Server (JWT HS256)
- Spring Data JPA with PostgreSQL
- Redis (token blacklist, SHA-256 hashed refresh tokens, OTP codes, rate limiting, profile cache, SSE presence pub/sub)
- RabbitMQ (notification and sync events)
- MinIO (user avatars and payment bill images)

## Prerequisites

- JDK 21
- PostgreSQL
- Redis
- RabbitMQ
- MinIO

## Run locally

Configure the required environment variables:

```bash
PORT=8080

DATABASE_URL=jdbc:postgresql://localhost:5432/exam_bank_db
DATABASE_USERNAME=postgres
DATABASE_PASSWORD=postgres

JWT_ISSUER=auth_service
JWT_EXPIRATION_SECONDS=3600
JWT_SECRET_BASE64=<base64-secret-at-least-32-bytes-after-decode>
REFRESH_TOKEN_EXPIRATION_SECONDS=604800

REDIS_HOST=localhost
REDIS_PORT=6379

RABBITMQ_HOST=localhost
RABBITMQ_PORT=5672
RABBITMQ_USERNAME=guest
RABBITMQ_PASSWORD=guest

MINIO_URL=http://localhost:9000
MINIO_ACCESS_KEY=admin
MINIO_SECRET_KEY=password
MINIO_BUCKET_NAME=users

VAPID_PUBLIC_KEY=<public-vapid-key>
NOTIFICATION_INTERNAL_TOKEN=<shared-internal-token>

GOOGLE_CLIENT_ID=<google-client-id>
GOOGLE_CLIENT_SECRET=<google-client-secret>
OAUTH2_SUCCESS_REDIRECT_URL=http://localhost:5173/oauth2/success

CORS_ALLOWED_ORIGINS=http://localhost:5173
```

Start the service:

```bash
# Linux / macOS
./mvnw spring-boot:run

# Windows PowerShell
.\mvnw.cmd spring-boot:run
```

Build and run tests:

```bash
./mvnw clean package
./mvnw test
```

## API overview

All paths below are relative to `/api/v1/auth`.

### Public endpoints

- `POST /register`, `POST /register/resend-verification`, `POST /register/verify-email`
- `POST /login`, `POST /refresh`
- `POST /forgot-password`, `POST /forgot-password/resend`, `POST /forgot-password/verify-otp`, `POST /reset-password`
- `GET /oauth2/authorization/google`, `POST /oauth2/exchange`
- `GET /push-subscription/vapid-public-key`
- `GET /sse/presence`, `POST /sse/presence/heartbeat` (requires valid `ADMIN` or `CONTRIBUTOR` token via `Authorization` header or `token` query param)
- `GET /actuator/health`

Deprecated internal endpoints (protected by `X-Internal-Token`, scheduled for sunset on `2026-10-31` in favor of `auth.events` projections):

- `GET /push-subscription/user/{userId}`
- `GET /push-subscription/role/{role}`
- `GET /internal/users/{userId}/display-name`
- `GET /internal/users/{userId}/premium-status`
- `POST /internal/users/display-names`

### Authenticated endpoints

- `POST /logout`
- `GET /me`, `PATCH /me` (`fullName`, `avatarUrl`, `phoneNumber`, `school`, `subject`, or `currentPassword` + `newPassword`)
- `POST /me/avatar` (`multipart/form-data`, `file` field, `image/*`, max 5 MB, stored in MinIO under `avatars/user-{userId}/...`)
- `POST /push-subscription`, `DELETE /push-subscription`
- `GET /subscriptions/plans`, `GET /subscriptions/plans/manage`, `POST /subscriptions/plans`
- `POST /subscriptions/purchase-requests` (`multipart/form-data`, `bill` field, `image/*`, max 10 MB)
- `GET /subscriptions/my-requests`, `GET /subscriptions/review-queue`
- `PATCH /subscriptions/purchase-requests/{subscriptionId}/review`
- `GET /subscriptions/purchase-requests/{subscriptionId}/approvals`

### Admin endpoints

- `GET /admin/users`, `POST /admin/users`, `POST /admin/users/import-json`
- `PUT /admin/users/{id}/status`, `PUT /admin/users/{id}/role`
- `GET /admin/audit-logs`, `GET /admin/audit-logs/stats`, `GET /admin/audit-logs/actions`

## Security and domain behavior

- JWT access tokens are signed with HS256 and carry `sub` (email), `userId`, and `role`.
- Refresh tokens rotate on every successful refresh. Redis stores both user-to-token and SHA-256-hashed token-to-user mappings.
- Logout blacklists the current access token until its TTL expires (`JwtBlacklistFilter` returns `401`) and revokes the user's refresh token.
- Brute-force limits block login for 30 minutes after 5 failed attempts. Forgot-password OTP routes allow 5 requests, 10 verifications, and 3 resends per 300 seconds.
- Email/password accounts start with `emailVerified = false` and cannot log in until the 6-digit OTP is verified.
- Subscription purchase reviews prevent self-approval, block duplicate `PENDING_REVIEW` or `APPROVED` requests per user and plan, and record decisions in `subscription_approval_audits`.
- Security actions (`LOGIN`, `LOGOUT`, `REFRESH_TOKEN`, `FORGOT_PASSWORD`, `VERIFY_RESET_OTP`, `VERIFY_REGISTER_EMAIL`, `RESET_PASSWORD`, `UPDATE_PROFILE`, `UPLOAD_AVATAR`) are persisted to `security_audit_logs`.
- Real-time presence uses Redis pub/sub channel `presence:all` and streams join/leave and role online counts to `ADMIN` and `CONTRIBUTOR` clients.

## Error format

`GlobalExceptionHandler` returns a consistent JSON payload (`400`, `401`, `403`, `409`, `429`, `500`):

```json
{
  "timestamp": "2026-04-10T09:00:00Z",
  "status": 400,
  "error": "Bad Request",
  "message": "Validation failed",
  "fieldErrors": {
    "email": "must be a well-formed email address"
  }
}
```

## Key source files

- `src/main/java/com/exam_bank/auth_service/controller/AuthController.java`
- `src/main/java/com/exam_bank/auth_service/controller/AdminUserController.java`
- `src/main/java/com/exam_bank/auth_service/controller/SubscriptionRequestController.java`
- `src/main/java/com/exam_bank/auth_service/controller/PushSubscriptionController.java`
- `src/main/java/com/exam_bank/auth_service/controller/PresenceSseController.java`
- `src/main/java/com/exam_bank/auth_service/config/WebSecurityConfig.java`
- `src/main/java/com/exam_bank/auth_service/service/AuthService.java`
- `src/main/resources/application.properties`

## License

MIT. See [LICENSE](LICENSE).
