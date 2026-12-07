# Podcast Appreciation Platform — Product Requirements

## Product summary
A multi-tenant SaaS that lets podcast audiences support creators through branded contribution pages and lets creators track verified support. Murata is the first branded pilot tenant. The existing 97s Soda demo is the visual and interaction starting point, not the production architecture.

## Product decisions
- First tenant / pilot: Murata.
- Public experience: Murata-branded.
- Product scope: reusable multi-tenant SaaS.
- Currency: KES.
- Payments: live Safaricom M-Pesa Daraja STK Push, only after production approval and end-to-end verification.
- Contribution types: Coffee, Soda, and Custom amount.
- Supporter messages: optional; supporters may choose anonymous display.
- Episode attribution: optional episode selection / episode-specific links.
- Creator dashboard: contributions, verified payment totals, episodes, messages and reporting.
- Payment ownership: each tenant connects its own approved M-Pesa business account; platform does not pool or hold creator funds.

## MVP personas
1. Supporter: discovers a podcast support link, chooses a contribution, optionally selects an episode and writes a message, then pays via M-Pesa.
2. Creator: manages podcast profile, episodes, contribution options, messages and sees verified contribution analytics.
3. Platform administrator: provisions tenants, manages platform configuration and supports onboarding without viewing tenant payment secrets.

## Functional requirements
### Public support page
- Resolve a podcast by a unique public slug.
- Render tenant branding, description and configured contribution options.
- Offer Coffee, Soda and Custom amount.
- Validate custom amounts server-side against configured minimum and maximum.
- Allow optional supporter name, anonymous display and message.
- Allow optional episode attribution; support episode-specific URLs.
- Show clear payment pending, success, failure and cancelled states.
- Never represent a payment as successful based only on the browser redirect or an STK request response.

### M-Pesa
- Initiate STK Push from the backend using the tenant's approved Daraja configuration.
- Store each attempt with a unique internal reference and Safaricom checkout/request identifiers.
- Verify callback data, match it to the expected tenant and transaction, and process callbacks idempotently.
- Keep pending, successful, failed and cancelled states distinct.
- Reconcile successful payments with available Daraja/M-Pesa records.
- Never store customer M-Pesa PINs.
- Do not expose Daraja consumer secrets, passkeys or access tokens to the browser.
- Production payments remain disabled until the tenant has valid production credentials, callback reachability, and a completed end-to-end test.

### Creator dashboard
- Authenticated, tenant-scoped access.
- Summary of verified gross contributions and counts.
- Filters by date, episode and contribution type.
- Transaction history and payment status.
- Episode CRUD.
- Message moderation (approve, hide, feature); public appreciation wall is a later optional release.
- CSV export of tenant-scoped records.

### Multi-tenancy and access
- Every tenant-owned record carries a podcast/tenant identifier.
- Public reads are limited to published tenant profile and episodes.
- Creator users can only access their own tenant.
- Platform admin access is explicit and audited.
- Tenant isolation is enforced in backend service/query layers, not only in the UI.

## Initial contribution configuration
Amounts are configurable per tenant. Proposed Murata defaults for the prototype only:
- Coffee: KES 200, 300, 500.
- Soda: KES 100, 200, 500.
- Custom: tenant-configured minimum and maximum.
These are not final commercial or audience price recommendations.

## Non-functional requirements
- Mobile-first responsive public page.
- Secure password hashing and session/token handling.
- Secrets encrypted at rest and never logged.
- HTTPS for all production traffic.
- CSRF protection where cookie-based authentication is used; strict CORS allowlist.
- Rate limiting on authentication, payment initiation and public message endpoints.
- Input validation, output encoding and audit logging for sensitive admin actions.
- Database migrations and automated tests.
- Backups and documented restore procedure before production launch.
- Privacy notice, retention policy and applicable Kenya data-protection compliance review before public launch.

## Out of scope for MVP
- Public donor leaderboard.
- Subscription/membership billing.
- Multiple payment providers.
- Automated creator payouts from a pooled platform account.
- Native mobile applications.
- Public comments/replies or social feed.

## Acceptance criteria
1. A Murata public page resolves independently of other tenants.
2. A second test tenant can be created without code changes.
3. A supporter can choose Coffee, Soda or a valid custom amount.
4. A contribution can optionally be attributed to an episode and include a message.
5. Payment attempts are stored as pending until a verified callback confirms the result.
6. Duplicate callbacks do not duplicate successful contributions.
7. Creator A cannot read or modify Creator B's data through API requests.
8. Dashboard totals include only verified successful transactions.
9. No real-money payment is enabled without approved tenant production credentials and successful end-to-end verification.
