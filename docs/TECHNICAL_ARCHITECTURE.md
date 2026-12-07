# Technical Architecture

## Repository evolution
The current repository is a single-file HTML/CSS/JavaScript demo. Preserve it as a historical prototype while evolving the project into a structured full-stack application. Do not mix production payment logic into the static demo.

## Proposed monorepo
- frontend/ — React + Vite + TypeScript; public support experience and creator dashboard.
- backend/ — Python 3 / Flask REST API.
- backend/app/ — application factory, configuration, extensions, models, routes, services and payment provider integration.
- backend/migrations/ — Alembic/Flask-Migrate migrations.
- backend/tests/ — unit, integration and tenant-isolation tests.
- docs/ — product, architecture, security and operational documentation.

## Backend design
Use a modular Flask application with service-layer business logic. Suggested modules:
- auth: creator authentication and authorization.
- tenants: podcast profile, slug, branding and settings.
- episodes: episode creation, publication and attribution.
- contributions: contribution intent, amount, type and message.
- payments: payment attempt lifecycle and provider abstraction.
- dashboard: tenant-scoped analytics and exports.

## Data model (initial)
- Podcast: id, name, slug, description, branding configuration, status, created_at.
- User: id, email, password_hash, status, created_at.
- PodcastMembership: id, podcast_id, user_id, role.
- Episode: id, podcast_id, title, slug, description, published_at, status.
- Contribution: id, podcast_id, episode_id nullable, type (coffee/soda/custom), amount_minor, currency, supporter_name nullable, anonymous, message nullable, payment_status, created_at.
- PaymentAttempt: id, podcast_id, contribution_id, provider, merchant_reference, checkout_request_id nullable, provider_receipt nullable, status, request_metadata_redacted, callback_metadata_redacted, created_at, updated_at.
- MpesaAccount: id, podcast_id, shortcode, account_type, encrypted_consumer_key, encrypted_consumer_secret, encrypted_passkey, environment, enabled, created_at, updated_at.
- AuditEvent: id, podcast_id nullable, actor_user_id nullable, event_type, metadata_redacted, created_at.

Use integer minor currency units (KES cents) for storage, with validation and explicit currency. Never use floating-point values for money. Confirm Daraja amount rounding/whole-shilling requirements in the payment adapter.

## Tenant isolation
- Derive tenant access from authenticated membership, never from an untrusted podcast_id supplied by the browser alone.
- Scope every tenant-owned database query by podcast_id.
- Public routes resolve only published podcast/episode data by slug.
- Add automated cross-tenant access tests for every protected resource.
- Keep platform administration separate from tenant creator roles.

## M-Pesa adapter
Implement a provider interface so the rest of the application does not depend on Daraja-specific payloads.
Lifecycle: create contribution intent -> create payment attempt -> request STK Push -> pending -> receive callback -> validate and correlate -> idempotently update attempt/contribution -> reconcile.
- Tenant-specific approved merchant credentials.
- Encrypt secrets at rest; use a managed secret store/KMS when available.
- Never return credentials or access tokens to frontend.
- Validate callback correlation and expected shortcode/amount/reference.
- Persist provider identifiers and redacted payloads for audit.
- Treat callbacks as untrusted input until validated.
- Use idempotency constraints on provider checkout identifiers and internal references.
- Do not enable production payments until Safaricom approval, callback URL verification, and a successful live test are complete.

## Deployment
- Frontend: Vercel.
- Backend: Render or another managed Python host.
- Database: managed PostgreSQL.
- Configure HTTPS, environment-specific secrets, database backups, health checks, structured logs and error monitoring.
- Production secrets must never be committed to Git.

## Testing strategy
- Unit tests: amount validation, contribution rules, payment state machine.
- Integration tests: API + PostgreSQL + mocked Daraja responses.
- Security tests: tenant isolation, authentication, rate limits, callback replay and invalid callback cases.
- End-to-end: public support journey with Daraja sandbox first, then an approved low-value production transaction with the tenant.
