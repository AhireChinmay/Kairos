# Kairos — Backend Requirements Specification

**Document version:** 1.0
**Status:** Draft for engineering review
**Date:** 4 December 2026
**Derived from:** Kairos — Website Requirements Specification v2.0
**Classification:** Confidential — proprietary to Kairos

---

## 1. Purpose, scope and standing assumption

### 1.1 Purpose

This document specifies the server-side system for Kairos: its services, data model, API surface, payment-gateway integration, security controls and acceptance criteria. It is written to be implementable by an engineer who has read the Website Requirements Specification (hereafter **WRS**) and nothing else.

Requirement identifiers here are prefixed **BE-**. Where a backend requirement implements a WRS requirement, the WRS identifier is cited. The WRS governs scope; this document governs implementation.

### 1.2 Standing assumption — read this first

The original brief recommended **managed WordPress with plugins**, which implies there is no custom backend to build. This document assumes the opposite: that Kairos builds a **custom backend**, because that is what has been asked for.

That is **WRS DEC-1, and it is still open.** The two routes diverge immediately and expensively, so the decision should be made before Phase 2 begins. Section 16 states what changes under each route. Everything between here and there assumes the custom build.

### 1.3 Scope

**In scope:** application API, authentication and authorisation, entitlement engine, content service, payment-gateway integration, e-book fulfilment, news ingestion service, notification dispatch, administrative and reporting APIs, scheduled jobs, observability and data lifecycle.

**Out of scope:** frontend implementation, visual design, editorial content, and any infrastructure provisioning beyond the requirements stated in Section 14.

### 1.4 Design principles

| Ref | Principle | Consequence |
| --- | --- | --- |
| PRIN-1 | **The payment provider is the ledger of record for money; Kairos is the ledger of record for access.** | Never reconstruct financial truth locally; never delegate access decisions to the client. |
| PRIN-2 | **Webhooks are the only authority for entitlement change.** | Redirects and client callbacks are advisory UI hints with no server effect. |
| PRIN-3 | **Every externally-triggered state change is idempotent.** | Retries, replays and duplicates are expected traffic, not error conditions. |
| PRIN-4 | **Providers sit behind internal interfaces.** | Razorpay, the email provider and the AI provider are each replaceable without touching domain logic. |
| PRIN-5 | **Fail closed on access, fail open on enrichment.** | A broken entitlement check denies access; a broken recommendation engine renders an empty section. |
| PRIN-6 | **Optimise for billing correctness, not for scale.** | At ~400–900 subscribers (WRS §2.2), a single well-built application is correct and sufficient. |

---

## 2. Architecture

### 2.1 Services

Three deployable units. This is a deliberate minimum — the brief's scale does not justify more.

| # | Service | Responsibility | Scaling | Failure effect |
| --- | --- | --- | --- | --- |
| 1 | **Core API** | Content, accounts, entitlement, payments, store, admin, reporting | Horizontal, stateless | Site down — this is the critical path |
| 2 | **Worker** | Async jobs: webhook processing, email dispatch, invoice generation, watermarking, scheduled reconciliation, dunning | Horizontal by queue depth | Delayed side effects; API unaffected |
| 3 | **News service** | Source polling, deduplication, classification, AI summarisation, draft submission | Single instance, scheduled | **Isolated — must not affect 1 or 2** (WRS REQ-NEWS-12) |

**BE-ARC-1 (M)** — The news service must not share a process or a database connection pool with the Core API. It must reach Kairos only through the authenticated internal API. A crash, a hang or a runaway cost in the news service must leave reading and payment entirely unaffected.

**BE-ARC-2 (M)** — The Core API must be stateless. All session and entitlement state must live in the database or cache, never in process memory, so any instance can serve any request.

**BE-ARC-3 (M)** — Webhook receipt and webhook processing must be separate. The HTTP handler verifies, persists and acknowledges; the worker processes. See Section 7.6.

### 2.2 Data stores

| Store | Purpose | Requirement |
| --- | --- | --- |
| **PostgreSQL** | System of record | Primary with automated backup and point-in-time recovery |
| **Redis** | Cache, queue, rate limiting, idempotency keys | Persistence enabled for the queue; cache may be volatile |
| **Object storage (private)** | E-books, media, invoices, exports | No public bucket policy; access by signed URL only (WRS REQ-EB-8) |

**BE-ARC-4 (M)** — Redis must not be the sole store for anything whose loss would affect money or access. Queue jobs must be recoverable from durable state (BE-PAY-24).

**BE-ARC-5 (M)** — Object storage must have public access blocked at the bucket level, not merely at the object level.

### 2.3 Recommended stack

The requirements in this document are stack-agnostic and can be satisfied by any competent choice. The recommendation below exists so the team has a default, not to foreclose discussion.

**Recommended: Python 3.12 + Django + Django REST Framework + Celery + PostgreSQL + Redis.**

The deciding factor is WRS OBJ-3 — the owner must operate this system alone after handover. Django ships a production-grade admin interface, which directly serves content authoring (WRS REQ-ADM-1), reader lookup (REQ-ADM-11) and configuration (REQ-ADM-8) with far less bespoke work than any alternative. Celery covers the worker and the scheduler in one dependency. Razorpay maintains a Python SDK.

**Credible alternative:** Node.js + NestJS + Prisma + BullMQ, if the team is JavaScript-first and will share types with the frontend. This is a reasonable choice and costs roughly two to three additional weeks building the administrative surface that Django provides out of the box.

**BE-ARC-6 (M)** — Whichever is chosen, the admin surface must satisfy WRS REQ-ADM-1 through REQ-ADM-12 without the owner needing database access.

**BE-ARC-7 (M)** — The runtime must support a request-scoped transaction boundary and reliable raw-body access on the webhook route (BE-PAY-18).

---

## 3. Domain model

### 3.1 Entities

Field lists are indicative of intent, not exhaustive DDL.

**`user`**
`id`, `email` (unique, citext), `password_hash` (nullable for OAuth-only), `name`, `locale`, `country`, `preferred_currency`, `role` (reader | editor | admin), `email_verified_at`, `two_factor_secret` (nullable, encrypted), `two_factor_enabled`, `marketing_consent_at`, `created_at`, `deleted_at`.

**`oauth_identity`**
`id`, `user_id`, `provider`, `provider_user_id` (unique per provider), `created_at`.

**`tier`**
`id`, `code` (free | plus | premium | …), `name`, `rank` (integer — ordering is what makes access comparison work), `is_active`, `created_at`.

> **BE-DM-1 (M)** — Tier comparison must use `rank`, never a hard-coded name list. Adding a tier (WRS REQ-TIER-7) must require no code change.

**`plan`**
`id`, `tier_id`, `interval` (month | year), `currency`, `amount_minor` (integer, minor units), `provider_plan_id`, `is_active`, `created_at`.

> **BE-DM-2 (M)** — All monetary values must be stored as integers in the currency's minor unit. Floating-point types are prohibited for money.
>
> **BE-DM-3 (M)** — A `plan` is unique on (`tier_id`, `interval`, `currency`). Each maps to exactly one provider plan object.

**`subscription`**
`id`, `user_id`, `plan_id`, `provider_subscription_id` (unique, nullable), `status`, `current_period_start`, `current_period_end`, `grace_until`, `cancel_at_period_end`, `cancelled_at`, `paused_at`, `charge_count`, `created_at`, `updated_at`.

> **BE-DM-4 (M)** — `provider_subscription_id` is nullable because WRS REQ-PAY-24 requires support for paid access that did not originate from a provider-managed subscription (annual one-time fall-back, manual grant, merchant-of-record route).

**`entitlement`**
`id`, `user_id`, `tier_id`, `source` (subscription | one_time | manual | promotional), `source_ref`, `starts_at`, `ends_at`, `revoked_at`, `created_at`.

> **BE-DM-5 (M)** — Entitlement is an append-only record, never updated in place. The effective tier is computed from the highest-ranked non-revoked row covering the current instant. This makes every access decision explainable after the fact — "why did this reader have access on that date" must be answerable from the table alone.

**`payment`**
`id`, `user_id`, `provider_payment_id` (unique), `provider_order_id`, `subscription_id` (nullable), `amount_minor`, `currency`, `status`, `method`, `captured_at`, `failure_code`, `failure_reason`, `created_at`.

**`refund`**
`id`, `payment_id`, `provider_refund_id` (unique), `amount_minor`, `reason`, `status`, `initiated_by_user_id`, `created_at`.

**`invoice`**
`id`, `user_id`, `payment_id`, `number` (unique, gapless per financial year), `amount_minor`, `tax_minor`, `currency`, `gst_treatment`, `place_of_supply`, `pdf_object_key`, `issued_at`.

> **BE-DM-6 (M)** — Invoice numbers must be gapless and sequential within a financial year, allocated under a database-level lock. Gaps are a tax-audit problem, not a cosmetic one.

**`coupon`**
`id`, `code` (unique, case-insensitive), `type` (percent | fixed), `value`, `currency` (for fixed), `max_redemptions`, `max_per_user`, `applies_to_tier_ids`, `applies_to_products`, `valid_from`, `valid_until`, `is_active`, `redemption_count`.

**`coupon_redemption`**
`id`, `coupon_id`, `user_id`, `payment_id`, `created_at`. Unique on (`coupon_id`, `payment_id`).

**`content`**
`id`, `type` (case_study | lesson | brief | article), `slug` (unique), `title`, `body`, `excerpt`, `preview_length`, `required_tier_id`, `author_id`, `category_id`, `tags`, `reading_minutes`, `status` (draft | scheduled | published | archived), `published_at`, `region`, `industry`, `is_ai_assisted`, `created_at`, `updated_at`.

> **BE-DM-7 (M)** — `required_tier_id` must be `NOT NULL`. Publication must be rejected if it is unset (WRS REQ-TIER-1).

**`ebook`**
`id`, `slug`, `title`, `description`, `toc`, `cover_object_key`, `sample_object_key`, `is_featured`, `is_active`, `premium_discount_percent`, `premium_free`, `created_at`.

**`ebook_price`** — `id`, `ebook_id`, `currency`, `amount_minor`. Unique on (`ebook_id`, `currency`).

**`ebook_file`** — `id`, `ebook_id`, `format` (pdf | epub), `object_key`, `size_bytes`, `checksum`.

**`ebook_purchase`**
`id`, `user_id`, `ebook_id`, `payment_id`, `amount_minor`, `currency`, `download_count`, `max_downloads`, `expires_at`, `created_at`.

**`download_token`** — `id`, `purchase_id`, `token_hash`, `expires_at`, `used_count`, `revoked_at`.

**`webhook_event`**
`id`, `provider`, `provider_event_id` (**unique**), `event_type`, `signature_verified`, `raw_payload` (jsonb), `received_at`, `processed_at`, `processing_attempts`, `last_error`, `status` (received | processing | processed | failed | ignored).

> **BE-DM-8 (M)** — This table is the idempotency boundary for all payment processing. See Section 7.6.

**`news_item`**
`id`, `source_id`, `source_url`, `source_published_at`, `content_hash` (unique), `title`, `summary`, `why_it_matters`, `topic`, `region`, `importance_score`, `confidence_score`, `status` (pending_review | approved | rejected | published), `reviewed_by_user_id`, `reviewed_at`, `ai_model`, `ai_cost_minor`, `created_at`.

**`news_source`** — `id`, `name`, `kind` (api | rss | official), `url`, `is_enabled`, `terms_reviewed_at`, `terms_reviewed_by`, `terms_notes`, `poll_interval_seconds`.

> **BE-DM-9 (M)** — `is_enabled` must be rejected while `terms_reviewed_at` is null (WRS REQ-NEWS-2). This is a database constraint or a model-level guard, not a convention.

**`audit_log`** — `id`, `actor_user_id`, `action`, `object_type`, `object_id`, `before` (jsonb), `after` (jsonb), `ip`, `user_agent`, `created_at`. Append-only; no update or delete grant for the application role.

**`notification_log`** — `id`, `user_id`, `template`, `channel`, `dedupe_key` (unique), `provider_message_id`, `status`, `sent_at`.

> **BE-DM-10 (M)** — `dedupe_key` prevents duplicate email on webhook replay (WRS REQ-PAY-11). A receipt for payment `pay_X` has key `receipt:pay_X` and can therefore be sent only once regardless of how many times the event arrives.

### 3.2 Integrity constraints

**BE-DM-11 (M)** — Unique constraints must exist on: `user.email`, `payment.provider_payment_id`, `refund.provider_refund_id`, `subscription.provider_subscription_id`, `webhook_event.provider_event_id`, `invoice.number`, `news_item.content_hash`, `notification_log.dedupe_key`.

**BE-DM-12 (M)** — Idempotency must be enforced by database constraint, not by an application-level "check then insert", which races under concurrent webhook delivery.

**BE-DM-13 (M)** — Personal data columns must be identified in the schema so that export (WRS REQ-ACC-5) and erasure (REQ-LEG-2) can be implemented and verified exhaustively.

---

## 4. Authentication and authorisation

### 4.1 Authentication

**BE-AUTH-1 (M)** — Email-and-password registration with verification before any paid action.

**BE-AUTH-2 (M)** — Google OAuth 2.0 sign-in. An OAuth sign-in matching an existing verified email must link to that account, never silently create a duplicate.

**BE-AUTH-3 (M)** — Passwords hashed with Argon2id (or bcrypt cost ≥ 12 if Argon2 is unavailable). Parameters must be configurable and upgradable on next sign-in.

**BE-AUTH-4 (M)** — Sessions carried in `HttpOnly`, `Secure`, `SameSite=Lax` cookies. If a token-based scheme is used instead, access tokens must live no longer than 15 minutes with rotating refresh tokens and server-side revocation.

**BE-AUTH-5 (M)** — TOTP two-factor authentication, mandatory for `editor` and `admin` (WRS REQ-ROL-1). Enrolment must issue single-use recovery codes, stored hashed.

**BE-AUTH-6 (M)** — Password reset tokens must be single-use, expire within 60 minutes, be stored hashed, and be invalidated on use or on password change.

**BE-AUTH-7 (M)** — Authentication responses must not reveal whether an email is registered. Registration, reset and sign-in must return uniform responses and take comparable time.

**BE-AUTH-8 (M)** — All sessions must be revoked on password change, on 2FA reset and on explicit "sign out everywhere".

### 4.2 Authorisation

**BE-AUTHZ-1 (M)** — Every endpoint must declare its required role and minimum tier. The default for an undeclared endpoint must be **deny**.

**BE-AUTHZ-2 (M)** — Entitlement must be evaluated server-side on every access to gated content (WRS REQ-TIER-2). The response body must not contain content the reader is not entitled to, under any circumstance.

**BE-AUTHZ-3 (M)** — Administrative endpoints must be separately rate-limited and must require a session no older than a configurable re-authentication window for destructive actions (refunds, deletions, price changes).

**BE-AUTHZ-4 (M)** — Object-level checks are required: a reader may read only their own orders, invoices, downloads and personal data. Enumeration of another user's identifiers must return 404, not 403.

---

## 5. Entitlement engine

This is the component that decides who may read what. It is small, central, and the place where revenue is lost if it is wrong.

**BE-ENT-1 (M)** — A single function `effective_tier(user, at=now)` must be the only path by which the system determines access. No endpoint may re-implement the comparison.

**BE-ENT-2 (M)** — It returns the highest-ranked tier from non-revoked `entitlement` rows where `starts_at <= at < ends_at`, defaulting to Free.

**BE-ENT-3 (M)** — Access is granted when `effective_tier(user).rank >= content.required_tier.rank`.

**BE-ENT-4 (M)** — The result may be cached for no more than 60 seconds and must be invalidated immediately on any entitlement write.

**BE-ENT-5 (M)** — Grace period: on a failed renewal, `ends_at` is extended by the configured grace interval (default 3 days, WRS REQ-TIER-5) and `grace_until` is set on the subscription. The reader keeps access and is notified.

**BE-ENT-6 (M)** — On upgrade, a new entitlement row starts immediately. On downgrade, the existing row is left to expire naturally and the new one starts at its `ends_at` (WRS REQ-TIER-8).

**BE-ENT-7 (M)** — Cancellation sets `cancel_at_period_end`; it must not revoke the current entitlement row.

**BE-ENT-8 (M)** — Manual grants by an Administrator must create an entitlement row with `source = manual` and must be written to the audit log with a reason.

**BE-ENT-9 (M)** — A refund must revoke the corresponding entitlement according to the configured refund policy, by setting `revoked_at` — never by deleting the row.

### 5.1 Paywall

**BE-PW-1 (M)** — For an unentitled reader, the API must return only `excerpt` plus metadata. The full body must not be serialised into the response.

**BE-PW-2 (M)** — Preview length must be configurable per content type (WRS REQ-PUB-3).

**BE-PW-3 (M)** — The same preview must be served to search engine crawlers as to human readers (WRS REQ-PUB-4). User-agent-conditional content is prohibited.

**BE-PW-4 (M)** — Gated responses must carry `Cache-Control: private, no-store` and must never be cacheable by a shared cache (WRS REQ-PERF-1).

**BE-PW-5 (M)** — Structured data for paywalled articles should declare the paywalled sections so that indexing remains compliant with search engine policy.

---

## 6. Core API

REST over HTTPS, JSON, versioned at `/api/v1`. Cursor pagination. RFC 9457 problem details for errors.

### 6.1 Conventions

**BE-API-1 (M)** — All money in responses: integer minor units plus an ISO 4217 currency code. Never a formatted string, never a float.

**BE-API-2 (M)** — All timestamps: RFC 3339, UTC, with offset.

**BE-API-3 (M)** — Mutating endpoints must accept an `Idempotency-Key` header and must return the original response for a repeated key within 24 hours.

**BE-API-4 (M)** — Error responses must carry a stable machine-readable `type` and must never leak internal detail, stack traces or provider error payloads.

**BE-API-5 (M)** — Every request must carry a correlation identifier, logged and returned, so a reader's report can be traced to a request.

### 6.2 Endpoints

**Authentication**
```
POST   /api/v1/auth/register
POST   /api/v1/auth/verify-email
POST   /api/v1/auth/login
POST   /api/v1/auth/logout
POST   /api/v1/auth/refresh
POST   /api/v1/auth/password/forgot
POST   /api/v1/auth/password/reset
GET    /api/v1/auth/oauth/google/start
GET    /api/v1/auth/oauth/google/callback
POST   /api/v1/auth/2fa/enrol
POST   /api/v1/auth/2fa/verify
POST   /api/v1/auth/2fa/disable
```

**Account**
```
GET    /api/v1/me
PATCH  /api/v1/me
GET    /api/v1/me/entitlement
GET    /api/v1/me/subscription
GET    /api/v1/me/invoices
GET    /api/v1/me/invoices/{id}/pdf
GET    /api/v1/me/purchases
GET    /api/v1/me/bookmarks
POST   /api/v1/me/bookmarks
DELETE /api/v1/me/bookmarks/{contentId}
GET    /api/v1/me/reading-history
POST   /api/v1/me/data-export
DELETE /api/v1/me                          # account deletion request
```

**Content**
```
GET    /api/v1/content                     # filters: type, category, tag, region, industry, tier, q
GET    /api/v1/content/{slug}              # tier-aware: full body or excerpt
GET    /api/v1/content/{slug}/related
GET    /api/v1/categories
GET    /api/v1/tags
GET    /api/v1/search
GET    /api/v1/news                        # public feed
GET    /api/v1/news/{id}
```

**Catalogue and checkout**
```
GET    /api/v1/plans                       # currency-resolved for the caller
GET    /api/v1/ebooks
GET    /api/v1/ebooks/{slug}
POST   /api/v1/coupons/validate            # validation only; never applies
POST   /api/v1/checkout/subscription       # -> provider subscription + checkout params
POST   /api/v1/checkout/ebook              # -> provider order + checkout params
GET    /api/v1/checkout/{ref}/status       # advisory UI polling only
```

> **BE-API-6 (M)** — `/checkout/{ref}/status` reports what the backend currently believes. It must never itself cause an entitlement change (PRIN-2).

**Subscription management**
```
POST   /api/v1/subscription/cancel         # at period end by default
POST   /api/v1/subscription/resume
POST   /api/v1/subscription/change-plan
POST   /api/v1/subscription/update-payment-method
```

**Downloads**
```
POST   /api/v1/purchases/{id}/download     # issues a short-lived signed URL
GET    /api/v1/download/{token}            # redeems; counts; enforces limits
```

**Webhooks**
```
POST   /api/v1/webhooks/razorpay           # unauthenticated; signature-verified
```

**Newsletter**
```
POST   /api/v1/newsletter/subscribe
GET    /api/v1/newsletter/unsubscribe/{token}
```

**Administration** — all under `/api/v1/admin`, role `admin` or `editor` as applicable:
content CRUD and scheduling; ebook CRUD, pricing and file upload; plan and price management; coupon CRUD; reader search and detail; subscription inspection and manual entitlement grant; refund initiation; news source management, review queue and approve/reject; dashboard metrics; data export; audit log search; webhook event inspection and manual replay.

**BE-API-7 (M)** — An administrative endpoint must exist to inspect a stored `webhook_event` and replay its processing. This is the primary operational recovery tool when a provider event fails to process.

---

## 7. Payment gateway integration — Razorpay

This is the highest-risk area of the system. Treat every requirement in this section as load-bearing.

### 7.1 Provider model and mapping

| Razorpay object | Kairos object | Note |
| --- | --- | --- |
| Plan | `plan` | One per (tier, interval, currency) |
| Subscription | `subscription` | Lifecycle mirrored, not reimplemented |
| Order | transient | Created per one-time checkout |
| Payment | `payment` | Captured state is authoritative |
| Invoice | `invoice` | Razorpay's invoice is referenced; Kairos issues its own GST-compliant document |
| Refund | `refund` | Always linked to the originating payment |

**BE-PAY-1 (M)** — Razorpay access must be confined to a single internal `PaymentProvider` interface (PRIN-4). No Razorpay SDK type may appear in domain logic, view code or templates. WRS REQ-PAY-24 makes this concrete: a merchant-of-record fall-back must be addable by implementing the interface a second time.

**BE-PAY-2 (M)** — Test and live credentials must be held in separate environment configuration and must never coexist in one environment. The application must log, at startup, which mode it is in.

**BE-PAY-3 (M)** — Live credentials must not be configurable until the Section 15 test checklist has passed (WRS REQ-PAY-3).

### 7.2 Subscription checkout flow

```
1. Reader selects plan.
2. POST /checkout/subscription
   - Resolve currency from reader country (WRS REQ-TIER-4).
   - Validate coupon if supplied; compute the offer.
   - Create Razorpay Subscription against the mapped provider plan.
   - Persist local `subscription` row with status = created.
   - Return subscription_id + public key to the client.
3. Client opens Razorpay hosted checkout. Card data never reaches Kairos (WRS CON-1).
4. Reader authenticates the mandate with their bank/issuer.
5. Razorpay redirects the browser back.
   -> Kairos shows "we are confirming your payment".
   -> NO ENTITLEMENT IS GRANTED HERE. (PRIN-2)
6. Razorpay POSTs subscription.authenticated / subscription.activated / subscription.charged.
   -> Signature verified, event persisted, acknowledged, queued.
7. Worker processes the event and writes the entitlement row.
8. Reader's next poll of /me/entitlement reflects access.
```

**BE-PAY-4 (M)** — Step 5 must be implemented as a waiting state with polling or server-sent events, not as a success page. A reader who closes the browser at step 5 must still receive access, because step 6 is independent of the browser.

**BE-PAY-5 (M)** — If no activating event arrives within a configurable window (default 10 minutes), the reader must be shown a clear status and a support route, and the Administrator must be alerted.

### 7.3 One-time purchase flow

```
1. POST /checkout/ebook with one or more ebook ids and an optional coupon.
2. Server computes the price (never trusts a client-supplied amount).
3. Create Razorpay Order for the computed amount and currency.
4. Persist a pending purchase intent referencing the order id.
5. Client opens hosted checkout.
6. order.paid / payment.captured webhook arrives.
7. Worker creates `ebook_purchase`, issues a download token, sends the email.
```

**BE-PAY-6 (M)** — The charge amount must be computed server-side from `ebook_price` and the validated coupon. A client-supplied amount must be rejected outright, not merely validated.

**BE-PAY-7 (M)** — Coupon redemption must be recorded only on webhook-confirmed payment, inside the same transaction as the purchase record, so an abandoned checkout does not consume a limited coupon.

### 7.4 Subscription state machine

Razorpay's states and the required Kairos response:

| Razorpay state | Trigger | Kairos action |
| --- | --- | --- |
| `created` | Subscription created | Persist; no entitlement |
| `authenticated` | Mandate authenticated | Persist; no entitlement unless an upfront amount was charged |
| `active` | Billing cycle begins / charge succeeds | **Grant or extend entitlement**; set period dates; send receipt |
| `pending` | Auto-charge failed; provider is retrying | **Retain entitlement**; set `grace_until`; notify reader; offer payment-method update |
| `halted` | Retries exhausted | **Downgrade to Free**; notify with recovery route |
| `paused` | Paused by admin or API | Suspend entitlement at period end |
| `cancelled` | Cancelled | Retain to `current_period_end`, then downgrade |
| `completed` | All cycles billed | Allow to expire naturally |
| `expired` | Not authenticated before `start_at` | No entitlement; clean up the intent |

**BE-PAY-8 (M)** — Kairos must mirror provider state, never attempt to compute it. If the two disagree, the provider wins and the discrepancy is logged for reconciliation (Section 7.8).

**BE-PAY-9 (M)** — `pending` must not downgrade the reader. The provider is still retrying; downgrading here causes support load and churn for a payment that frequently succeeds on retry.

**BE-PAY-10 (M)** — `halted` → `active` is a valid recovery transition. Entitlement must be restored on the next successful charge.

**BE-PAY-11 (M)** — Transitions must be validated. An out-of-order event that would move the subscription backwards must be recorded and ignored, not applied (WRS §15.1 case 10).

### 7.5 Webhook events to subscribe

**BE-PAY-12 (M)** — The following must be configured and handled:

| Event | Handling |
| --- | --- |
| `subscription.authenticated` | Record mandate authentication |
| `subscription.activated` | Grant entitlement; set period |
| `subscription.charged` | Extend entitlement; record payment; issue invoice; send receipt |
| `subscription.pending` | Enter grace; notify; offer card update |
| `subscription.halted` | Downgrade; notify |
| `subscription.cancelled` | Mark cancelled; retain to period end |
| `subscription.completed` | Mark completed; allow natural expiry |
| `subscription.paused` | Suspend |
| `subscription.resumed` | Reinstate (payload status is `active`) |
| `subscription.updated` | Re-sync plan and amount |
| `payment.captured` | Record payment; fulfil one-time purchase |
| `payment.failed` | Record failure with code and reason |
| `order.paid` | Confirm one-time order |
| `refund.created` / `refund.processed` | Record refund; adjust entitlement per policy |

> **BE-PAY-13 (M)** — The exact event list, including the refund event names, must be confirmed against Razorpay's dashboard event catalogue for the account before Phase 2 completes. The refund event names above were not verified during the preparation of this document and must not be taken on trust.

**BE-PAY-14 (M)** — An unrecognised event type must be stored with status `ignored` and acknowledged with 2xx. It must never cause a non-2xx response, which would trigger provider retries and eventual endpoint disablement.

### 7.6 Webhook endpoint — normative requirements

This endpoint is the system's trust boundary. The requirements below are not negotiable.

**BE-PAY-15 (M)** — Signature verification must use **HMAC-SHA256** over the **raw request body**, keyed with the **webhook secret** configured in the Razorpay dashboard, compared against the **`X-Razorpay-Signature`** header.

**BE-PAY-16 (M)** — The **webhook secret is not the API key secret.** They must be stored as separate configuration values with names that cannot be confused.

**BE-PAY-17 (M)** — Comparison must be constant-time. A naive string equality is a timing oracle.

**BE-PAY-18 (M)** — The signature must be computed over the **exact bytes received**. The body must not be parsed, decoded, re-encoded or passed through JSON middleware before verification. Frameworks that parse JSON by default must be configured to expose the raw body on this route specifically. *This is the single most common implementation error in Razorpay integrations and it fails silently in test mode when the body happens to round-trip identically.*

**BE-PAY-19 (M)** — A request failing verification must be rejected with **no side effect of any kind** — no database write other than a security log entry, no email, no queue job.

**BE-PAY-20 (M)** — During a webhook secret rotation, the previous secret must remain accepted for a configurable overlap window, because the provider may retry older events signed with it.

**BE-PAY-21 (M)** — The endpoint must respond **2xx within 5 seconds**. Processing must therefore not occur inline. The handler performs only: verify → insert `webhook_event` → enqueue → return 200.

**BE-PAY-22 (M)** — Idempotency must key on the provider's unique event identifier (the `x-razorpay-event-id` header). Insertion must rely on a unique constraint; on conflict, the handler returns 200 without re-queueing.

**BE-PAY-23 (M)** — Failures are retried by the provider with exponential back-off for approximately **24 hours**, after which the webhook is **disabled** and must be re-enabled manually in the dashboard. The system must therefore alert the Administrator on repeated processing failure *before* that window elapses — a disabled webhook silently stops all entitlement changes, which is the worst available failure mode.

**BE-PAY-24 (M)** — A persisted `webhook_event` must survive application restart and must be reprocessable. Loss of the Redis queue must not lose the event (BE-ARC-4).

**BE-PAY-25 (M)** — Worker processing must be transactional: entitlement write, payment record, invoice allocation and notification enqueue either all commit or none do.

**BE-PAY-26 (M)** — The endpoint must be reachable on port 443 over a public hostname, must not contain `razorpay` in its own domain, and must tolerate provider source-IP changes. Localhost tunnelling services commonly blocked by the provider must not be relied on for acceptance testing.

**BE-PAY-27 (S)** — Processing should be resilient to out-of-order arrival: `payment.captured` may precede `order.paid`, and the documented ordering is not guaranteed.

### 7.7 Regulatory handling

**BE-PAY-28 (M)** — For **domestic** card mandates, the RBI e-mandate framework applies. Current guidance indicates an AFA-free ceiling of **₹15,000** per transaction and an issuer pre-debit notification **24 hours** ahead. The system must treat an AFA-required outcome as an actionable reader state, not a terminal failure (WRS REQ-PAY-13, REQ-PAY-14).

**BE-PAY-29 (M)** — Renewal messaging must not assert a precise debit time, because the issuer notification and the debit are separate events outside Kairos's control (WRS REQ-PAY-15).

**BE-PAY-30 (M)** — For **international** cards, guidance indicates the RBI framework does not apply and that settlement occurs in INR. Both points, together with the list of chargeable currencies, must be confirmed with Razorpay **in writing** and recorded against WRS DEC-5 before the Phase 2 design freeze.

**BE-PAY-31 (M)** — The schema must record, per payment, the presentment currency, the settlement currency and the amount in each, so that revenue reporting by currency (WRS REQ-ADM-2) remains correct when the two differ.

**BE-PAY-32 (M)** — If recurring international billing proves unavailable, the fall-back paths in WRS REQ-PAY-24 must be implementable without a schema migration. BE-DM-4 exists for this reason.

### 7.8 Reconciliation

**BE-PAY-33 (M)** — A daily scheduled job must fetch subscriptions and payments modified in the preceding 48 hours from the provider and compare them with local state.

**BE-PAY-34 (M)** — Discrepancies must be recorded and alerted, never auto-corrected silently. A divergence between the money ledger and the access ledger is an incident, and a silent repair destroys the evidence needed to find its cause.

**BE-PAY-35 (M)** — A monthly settlement report must be produced showing gross revenue, refunds, fees and net settlement by currency, for the owner's accountant.

### 7.9 Dunning

**BE-PAY-36 (M)** — On `subscription.pending`: notify immediately with a payment-method update link; enter grace.

**BE-PAY-37 (M)** — Reminders at a configurable schedule within the grace period (default: day 0, day 1, day 3).

**BE-PAY-38 (M)** — Kairos must not initiate its own charge retries. The provider retries; duplicating this risks double-charging (WRS REQ-PAY-18).

**BE-PAY-39 (M)** — On downgrade, send a recovery email with a one-click resubscribe path.

**BE-PAY-40 (M)** — Alert the Administrator when daily failures exceed a configurable threshold (WRS REQ-PAY-20).

### 7.10 Refunds

**BE-PAY-41 (M)** — Refunds are initiated by an Administrator through the admin API, never automatically.

**BE-PAY-42 (M)** — Full and partial refunds must both be supported and must link to the originating payment.

**BE-PAY-43 (M)** — Entitlement adjustment on refund follows the configured policy and must be applied by revocation, not deletion (BE-ENT-9).

**BE-PAY-44 (M)** — A credit note must be generated for any refund against a GST invoice.

**BE-PAY-45 (M)** — Refund initiation must be audit-logged with actor and reason, and must require re-authentication (BE-AUTHZ-3).

---

## 8. E-book fulfilment

**BE-EB-1 (M)** — Files reside in private object storage. No public read policy (BE-ARC-5).

**BE-EB-2 (M)** — Download proceeds only via `POST /purchases/{id}/download`, which verifies ownership, checks `download_count < max_downloads` and `expires_at > now`, then issues a signed URL valid for no more than 15 minutes.

**BE-EB-3 (M)** — The counter must increment atomically on redemption, not on link issuance, so a failed transfer does not consume an attempt.

**BE-EB-4 (M)** — Expiry and maximum-download values must be configurable (WRS REQ-EB-7). Suggested defaults: 7 days, 5 downloads.

**BE-EB-5 (M)** — Self-service re-issue must be available within the entitlement window (WRS REQ-EB-12).

**BE-EB-6 (S)** — PDF watermarking with purchaser name and email, applied asynchronously by the worker. The download must wait for watermarking to complete rather than serving an unwatermarked file.

**BE-EB-7 (M)** — Premium entitlement must apply the configured discount or complimentary access at price computation time (WRS REQ-EB-10).

**BE-EB-8 (M)** — Download activity must be logged. An anomalous pattern on a single purchase must raise an alert.

---

## 9. News service

**BE-NEWS-1 (M)** — Scheduled polling at a configurable interval per source, default 15–30 minutes.

**BE-NEWS-2 (M)** — A source must not be pollable while `terms_reviewed_at` is null (BE-DM-9).

**BE-NEWS-3 (M)** — Deduplication by normalised content hash plus near-duplicate detection across sources.

**BE-NEWS-4 (M)** — Each item is classified by topic and region and scored for importance and for confidence.

**BE-NEWS-5 (M)** — Generated output is limited to: a 2–3 sentence original summary, topic, region, a "why it matters for business" line, timestamp and source link (WRS REQ-NEWS-4).

**BE-NEWS-6 (M)** — Source text must not be stored beyond what is needed for deduplication and attribution, and must never be served (WRS REQ-NEWS-5, CON-4).

**BE-NEWS-7 (M)** — Two modes, with **review-queue as the enforced default** for at least the first month (WRS REQ-NEWS-6). The mode must be a stored configuration value, not a deployment flag.

**BE-NEWS-8 (M)** — `is_ai_assisted` must be set on every generated item and must drive a visible label (WRS REQ-NEWS-7).

**BE-NEWS-9 (M)** — Low-confidence items must route to review regardless of mode.

**BE-NEWS-10 (M)** — Per-call AI cost must be recorded on `news_item.ai_cost_minor`.

**BE-NEWS-11 (M)** — A daily spend cap must **halt** processing when reached, with an alert at 80% (WRS REQ-NEWS-11). The cap must be enforced before the call is made, not after.

**BE-NEWS-12 (M)** — Administrative controls: pause, block source, edit topics, view daily cost.

**BE-NEWS-13 (M)** — A weekly job must assemble a draft geopolitical brief from the week's approved items for owner editing (WRS REQ-NEWS-10).

**BE-NEWS-14 (M)** — The service must degrade silently. Source failures, rate limits and AI provider outages must be logged and retried, never surfaced to readers.

---

## 10. Notifications

**BE-NOTIF-1 (M)** — All outbound email through an abstraction supporting a transactional provider and a newsletter provider independently (WRS REQ-NL-4).

**BE-NOTIF-2 (M)** — Transactional templates required: email verification, password reset, welcome, payment receipt, invoice available, renewal reminder, payment failed, grace expiring, downgraded, subscription cancelled, e-book delivery, download re-issue, data export ready.

**BE-NOTIF-3 (M)** — Every send must write `notification_log` with a `dedupe_key`; a duplicate key must suppress the send (BE-DM-10).

**BE-NOTIF-4 (M)** — Marketing email requires recorded consent and one-click unsubscribe. Transactional email must not carry marketing content.

**BE-NOTIF-5 (M)** — Sends are queued and retried with back-off; a provider outage must not fail the originating request.

**BE-NOTIF-6 (M)** — Administrator alerts (WRS REQ-ADM-5) must use a channel independent of the system being monitored — an alert about the site being down cannot be delivered by the site.

---

## 11. Administration and reporting

**BE-ADM-1 (M)** — Content CRUD with draft, scheduled publication, preview and tier assignment.

**BE-ADM-2 (M)** — Dashboard metrics endpoint serving every figure in WRS REQ-ADM-2, pre-aggregated.

**BE-ADM-3 (M)** — Metrics must be computed by a scheduled aggregation job, not by live queries over the transaction tables.

**BE-ADM-4 (M)** — Reader search by email with full subscription, payment and entitlement history (WRS REQ-ADM-11).

**BE-ADM-5 (M)** — Coupon management per WRS REQ-PAY-21.

**BE-ADM-6 (M)** — Plan and price management, including creating the corresponding provider plan.

> **BE-ADM-7 (M)** — A price change must create a **new** plan version. Existing subscriptions must continue on their original plan until explicitly migrated. Silently repricing an active mandate is both a billing defect and, for domestic card mandates, a regulatory one.

**BE-ADM-8 (M)** — News review queue with approve, edit and reject.

**BE-ADM-9 (M)** — Data export (WRS REQ-ADM-12) in CSV and JSON, generated asynchronously and delivered by expiring signed URL.

**BE-ADM-10 (M)** — Audit log search by actor, object and date range.

**BE-ADM-11 (M)** — Webhook event inspection and replay (BE-API-7).

---

## 12. Data protection

**BE-DP-1 (M)** — Account deletion must soft-delete immediately, then hard-delete or irreversibly anonymise after a configurable retention window.

**BE-DP-2 (M)** — Financial records must be retained for the statutory period even after account deletion, with personal identifiers reduced to the legal minimum. **This must be confirmed with the chartered accountant** — deletion and tax retention obligations conflict and the resolution is a legal determination, not an engineering one.

**BE-DP-3 (M)** — Data export must include profile, subscription, payment, invoice, purchase, bookmark, reading-history and consent records.

**BE-DP-4 (M)** — Consent events must be recorded with timestamp, version of terms and source.

**BE-DP-5 (M)** — Non-essential analytics and tracking must not execute before consent (WRS REQ-LEG-3).

**BE-DP-6 (M)** — Personal data must not appear in application logs. Email addresses, tokens and payment identifiers must be redacted or hashed in log output.

---

## 13. Security

**BE-SEC-1 (M)** — TLS 1.2 minimum, HSTS, origin reachable only through the CDN (WRS REQ-SEC-1).

**BE-SEC-2 (M)** — Rate limits, per IP and per account: sign-in 5/min, registration 3/min, password reset 3/hour, checkout 10/min, download 20/hour. All configurable.

**BE-SEC-3 (M)** — Parameterised queries only. String-built SQL is prohibited.

**BE-SEC-4 (M)** — Output encoding on all rendered content; a strict Content-Security-Policy.

**BE-SEC-5 (M)** — CSRF protection on all cookie-authenticated state-changing requests.

**BE-SEC-6 (M)** — Uploads validated by content sniffing, not by extension; stored outside the web root; served only through the application.

**BE-SEC-7 (M)** — Secrets from managed secret storage, injected at runtime (WRS CON-3).

**BE-SEC-8 (M)** — Dependency vulnerability scanning in CI, with a documented response time for critical findings.

**BE-SEC-9 (M)** — Security events — failed sign-ins, signature failures, authorisation denials, rate-limit breaches — logged to a separate stream with alerting.

**BE-SEC-10 (M)** — The application database role must hold no DDL privilege and no delete privilege on `audit_log`.

**BE-SEC-11 (M)** — Administrative endpoints should be IP-restricted where operationally feasible.

---

## 14. Non-functional requirements

| Ref | Requirement | Target |
| --- | --- | --- |
| BE-NFR-1 (M) | API response time, cached content | p95 under 200 ms |
| BE-NFR-2 (M) | API response time, authenticated content | p95 under 500 ms |
| BE-NFR-3 (M) | Entitlement check | p99 under 50 ms |
| BE-NFR-4 (M) | Webhook acknowledgement | **Under 5 s, always** (BE-PAY-21) |
| BE-NFR-5 (M) | Webhook processing to entitlement visible | p95 under 30 s |
| BE-NFR-6 (M) | Concurrent authenticated users | 300 without error (WRS NFR-3) |
| BE-NFR-7 (M) | Availability | 99.9% monthly |
| BE-NFR-8 (M) | RTO / RPO | 2 h / 24 h |

**BE-OBS-1 (M)** — Structured JSON logging with correlation identifiers.

**BE-OBS-2 (M)** — Metrics for request rate, error rate, latency, queue depth, webhook processing lag, payment success rate and AI spend.

**BE-OBS-3 (M)** — Alerts on: webhook processing failure, queue depth growth, payment failure rate, reconciliation discrepancy, spend cap, error rate, availability.

**BE-OBS-4 (M)** — Health endpoints: liveness, readiness and a dependency check covering database, cache, queue and provider reachability.

**BE-OBS-5 (M)** — Daily automated backup with a scripted, tested restore (WRS REQ-REL-3).

---

## 15. Testing and acceptance

**BE-TEST-1 (M)** — Unit test coverage of entitlement, pricing, coupon and webhook logic at **90% or above**. These four are where money is lost.

**BE-TEST-2 (M)** — Integration tests against Razorpay **test mode** covering every case in WRS §15.1.

**BE-TEST-3 (M)** — Webhook test suite must explicitly cover:

| Case | Expected |
| --- | --- |
| Valid signature | Processed exactly once |
| Invalid signature | 4xx, no side effect, security log entry |
| **Signature valid but body re-serialised** | **Must fail** — proves raw-body handling is correct (BE-PAY-18) |
| Duplicate event id | Second delivery is a no-op, 200 returned |
| Out-of-order delivery | Final state correct |
| Processing exception | Event retained, retriable, alert raised |
| Unknown event type | 200, stored as ignored |
| Old secret during rotation window | Accepted |
| Slow downstream | Still acknowledged within 5 s |

**BE-TEST-4 (M)** — Load test to WRS NFR-2 and NFR-3 with results documented.

**BE-TEST-5 (M)** — Authorisation test matrix: every role against every endpoint, asserting both permitted and denied outcomes.

**BE-TEST-6 (M)** — A restore test from backup into a clean environment, documented, before launch.

**BE-TEST-7 (M)** — Migrations must be tested forward and backward on a production-shaped dataset.

### 15.1 Phase exit criteria

| Phase | Backend exit criteria |
| --- | --- |
| **2 — Payments** | All of WRS §15.1 passing in test mode; BE-TEST-3 green; reconciliation job running; no live credential present in any environment |
| **3 — Store and news** | Purchase → webhook → download verified end to end; link expiry and re-issue verified; news queue operated one week; spend cap demonstrated by forcing it |
| **4 — Launch** | Load test met; restore tested; one live INR payment, one live foreign-currency payment and one live refund verified; audit log populated; all developer credentials revoked |

---

## 16. If the WordPress route is chosen instead

Recorded so the decision can be made on evidence rather than momentum (WRS DEC-1).

**What survives unchanged:** Sections 7.4 through 7.10 in full — the subscription state machine, webhook verification, idempotency, reconciliation, dunning and refunds. These are properties of Razorpay, not of Kairos, and a plugin that gets them wrong is a plugin that loses money.

**What changes:** Sections 3, 4, 5, 6 and 11 are largely replaced by the chosen membership plugin's data model and administrative interface. The custom build shrinks to the news service plus whatever the plugins cannot do.

**What must be verified before choosing it:**

1. Does the membership plugin verify webhook signatures over the raw body, and is that verifiable in its source?
2. Does it deduplicate provider events, or will a replay double-grant?
3. Does it support per-currency pricing for the six required currencies?
4. Does it handle `pending` → grace → `halted` as distinct states, or does it downgrade on first failure?
5. Can tiers, coupons and prices be changed without code (WRS CON-5)?
6. Can all subscriber and payment data be exported in a documented schema (RSK-5)?

**BE-WP-1 (M)** — If the WordPress route is chosen, questions 1 and 2 must be answered by **reading the plugin's source**, not by reading its marketing material. They are the two failure modes that cost real money, and a vendor page will not tell you the answer.

---

## 17. Open items

| Ref | Item | Blocks | Owner |
| --- | --- | --- | --- |
| BE-OPEN-1 | DEC-1: custom backend or WordPress | All of Phases 2–3 | Owner + Engineering |
| BE-OPEN-2 | Written Razorpay confirmation: international recurring support, chargeable currencies, settlement currency, RBI applicability | Phase 2 design freeze | Owner |
| BE-OPEN-3 | Exact Razorpay event names for refunds, confirmed from the account's dashboard catalogue (BE-PAY-13) | Phase 2 build | Engineering |
| BE-OPEN-4 | GST treatment, export treatment, LUT applicability, invoice format | Invoice implementation | Owner + CA |
| BE-OPEN-5 | Refund policy: partial-period treatment and entitlement effect | BE-PAY-43 | Owner + Legal |
| BE-OPEN-6 | Financial record retention versus erasure obligation (BE-DP-2) | Deletion implementation | Owner + CA/Legal |
| BE-OPEN-7 | AI provider and model selection; cost per item at expected volume | BE-NEWS-11 cap setting | Engineering |
| BE-OPEN-8 | Initial news sources with recorded terms review | Phase 3 start | Owner + Legal |
| BE-OPEN-9 | Hosting provider, region and environment topology | Phase 1 | Owner + Engineering |
| BE-OPEN-10 | Final stack decision (BE-ARC-6) | Phase 2 start | Engineering |

---

## Appendix A — Implementation order for Phase 2

The sequence matters; each step depends on the one before it.

1. Users, roles, authentication, 2FA.
2. Tiers, plans, entitlement engine, `effective_tier`. **Test exhaustively before proceeding** — everything downstream assumes this is correct.
3. Content model and paywall.
4. Razorpay provider interface, test-mode credentials.
5. Webhook endpoint: verification, persistence, acknowledgement. **BE-TEST-3 green before any business logic is attached to it.**
6. Worker: event processing, entitlement writes, idempotency.
7. Subscription checkout; the full state machine.
8. Invoices, receipts, notifications.
9. Coupons.
10. Dunning and grace.
11. Reconciliation job.
12. Admin surface and dashboard.

Steps 5 and 6 before step 7 is deliberate. Building checkout first invites the error of granting access on the redirect, and that mistake is far harder to remove once the flow is written around it.

## Appendix B — Sources consulted

Razorpay subscription webhook events, lifecycle states, signature verification and retry behaviour were taken from Razorpay's published documentation in December 2026. RBI e-mandate figures were taken from secondary summaries of the 2026 framework and are **not** verified against the circular itself. Both sets of facts carry re-confirmation requirements in this document (BE-PAY-13, BE-PAY-30, BE-OPEN-2, BE-OPEN-3).
