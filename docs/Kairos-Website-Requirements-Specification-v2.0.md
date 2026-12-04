# Kairos — Website Requirements Specification

**Document version:** 2.0
**Status:** Draft for owner approval
**Date:** 4 December 2026
**Supersedes:** Kairos: Website Requirements Document, 19 November 2026 (v1.0)
**Owner:** Mihir (Product Owner)
**Classification:** Confidential — proprietary to Kairos

### Revision history

| Version | Date | Author | Summary of change |
| --- | --- | --- | --- |
| 1.0 | 19 Nov 2026 | Mihir | Initial brief |
| 2.0 | 04 Dec 2026 | Engineering | Restructured to a formal specification. Requirements given unique identifiers and MoSCoW priorities. Acceptance criteria, assumptions, constraints and a decision register added. Regulatory detail on RBI e-mandates and international recurring card payments added. Content unchanged in intent. |

### Approval

| Role | Name | Signature | Date |
| --- | --- | --- | --- |
| Product Owner | Mihir | | |
| Engineering Lead | | | |

---

## 1. Introduction

### 1.1 Purpose

This document defines the functional and non-functional requirements for the Kairos website — a subscription publication selling business case studies, analysis and e-books. It is the contractual basis for design, build, test and acceptance.

A companion document, *Kairos — Backend Requirements Specification v1.0*, derives the server-side design from these requirements. Where the two differ, this document governs scope and its requirement identifiers are authoritative.

### 1.2 Scope

In scope: the public publication, reader accounts, tiered access control, subscription and one-time payments, an e-book store with secure delivery, an AI-assisted news pipeline with human review, an owner-facing administration and reporting surface, and the supporting operational controls.

Out of scope for the initial release: native mobile applications, a public API for third parties, user-generated content or comments, affiliate and referral programmes (the design must not preclude them), multi-author royalty accounting, and live video streaming infrastructure for Q&A sessions (a third-party meeting tool is assumed).

### 1.3 Intended audience

Product Owner; engineering team; the chartered accountant and legal adviser retained for Section 12; and any third-party vendor evaluated under Section 13.

### 1.4 Definitions

| Term | Definition |
| --- | --- |
| **Tier** | A named access level — Free, Plus or Premium — that determines which content a reader may open. |
| **Entitlement** | A reader's currently effective tier, derived from verified payment state rather than from any client-side assertion. |
| **Paywall** | The control that serves a preview instead of full content when a reader's entitlement is below the content's required tier. |
| **Grace period** | The interval after a failed renewal during which entitlement is retained before downgrade. |
| **Webhook** | A signed server-to-server notification from the payment provider that is the sole authority for changing entitlement. |
| **AI-assisted** | Content whose first draft was machine-generated and which carries a visible label to that effect. |
| **MoR** | Merchant of Record — a provider that becomes the legal seller, assuming tax and compliance obligations. |

### 1.5 Requirement notation

Each requirement carries a unique identifier and a priority.

- **M (Must)** — required for launch. The release is not acceptable without it.
- **S (Should)** — required for a complete product; may be deferred by written agreement.
- **C (Could)** — desirable; implement if effort allows.
- **W (Won't, this release)** — explicitly deferred; recorded so it is not lost.

The words *must*, *should* and *may* carry their conventional specification meanings.

---

## 2. Business context

### 2.1 Objectives

| Ref | Objective |
| --- | --- |
| OBJ-1 | Establish Kairos as a paid publication for original business analysis, serving readers in India and internationally. |
| OBJ-2 | Earn revenue from recurring subscriptions and one-time e-book sales. |
| OBJ-3 | Reduce the owner's post-launch operating burden to content creation, draft approval and dashboard review. |
| OBJ-4 | Keep every third-party dependency replaceable, so no single vendor decision is irreversible. |

### 2.2 Commercial target and its engineering consequence

The business plan targets **₹50 lakh gross revenue by the end of 2027**. This is a target, not a forecast, and no requirement in this document should be read as a guarantee of it.

Its engineering consequence is deliberate and important. At the stated price points that target implies roughly **420 paying subscribers at ₹1,000/month, or about 830 at ₹500/month**. This is a small-to-moderate user base. The system must therefore be optimised for *reliability, correctness of billing and low operating cost* — not for the horizontal scale a mass-market consumer product would require. Engineering effort spent on premature scale is effort not spent on payment correctness, which is where the commercial risk actually sits.

### 2.3 Success metrics

| Ref | Metric | Target |
| --- | --- | --- |
| KPI-1 | Free-to-paid conversion rate | Measured from launch; baseline established in month 1 |
| KPI-2 | Monthly recurring revenue | Tracked by tier and by currency |
| KPI-3 | Involuntary churn (failed payments) | Below 5% of active subscriptions per month |
| KPI-4 | Voluntary churn | Tracked with cancellation reasons |
| KPI-5 | Owner time spent on operations | Under 2 hours per week excluding writing |

### 2.4 Assumptions

| Ref | Assumption | If false |
| --- | --- | --- |
| ASM-1 | The owner completes Razorpay business verification, including international payments, before live testing begins. | Launch date slips; build continues in test mode. |
| ASM-2 | Razorpay approves the account for recurring international card payments (see RSK-1). | Fall back to annual one-time billing or an MoR provider; re-plan Section 7. |
| ASM-3 | The owner supplies logo, colour palette and style references before design begins. | Design phase blocked. |
| ASM-4 | The owner provides original editorial content; the system does not generate paid content autonomously. | Out of scope. |
| ASM-5 | Live Q&A runs on an existing third-party meeting tool; Kairos only gates access and schedules. | Scope increase. |
| ASM-6 | A chartered accountant confirms GST and export treatment before live payments. | Launch blocked on legal grounds, not technical. |

### 2.5 Constraints

| Ref | Constraint |
| --- | --- |
| CON-1 | Card data must never reach a Kairos server or a Kairos-controlled form. Hosted provider checkout only. |
| CON-2 | All production accounts (domain, hosting, CDN, payment provider, email, analytics) are registered in the owner's name. Developer access is separate, limited and revoked at handover. |
| CON-3 | Secrets are held in managed secret storage, never in source control. |
| CON-4 | The news pipeline must not reproduce third-party articles in full; only original summaries with attribution and source links. |
| CON-5 | The owner must be able to change prices, tiers, coupons and content types without a code change. |

### 2.6 Principal risks

| Ref | Risk | Impact | Mitigation |
| --- | --- | --- | --- |
| RSK-1 | Recurring international card billing is unavailable or restricted for the account. | Foreign subscribers cannot auto-renew; revenue target at risk. | Confirm in writing with Razorpay before Phase 2 design freeze. Fall-back routes defined in REQ-PAY-24. |
| RSK-2 | Entitlement granted on an unverified signal. | Revenue loss or unpaid access. | Webhook-only entitlement (REQ-PAY-10); verified by the Section 15 test checklist. |
| RSK-3 | News source terms prohibit automated collection. | Feature withdrawal after build. | Legal review of each source before integration (REQ-NEWS-2). |
| RSK-4 | AI operating cost grows unbounded. | Margin erosion. | Hard daily spend cap with automatic halt (REQ-NEWS-11). |
| RSK-5 | Vendor lock-in through a membership plugin's proprietary data model. | Costly migration. | Data export capability (REQ-ADM-12) and interface isolation (CON-5). |

---

## 3. Users and roles

| Ref | Role | Description | Authentication |
| --- | --- | --- | --- |
| ROL-1 | **Visitor** | Unauthenticated. Sees previews, free articles and the public news feed. | None |
| ROL-2 | **Free member** | Registered, no active payment. Newsletter and free content. | Email or Google |
| ROL-3 | **Plus subscriber** | Active Plus entitlement. | Email or Google |
| ROL-4 | **Premium subscriber** | Active Premium entitlement. | Email or Google |
| ROL-5 | **Editor** | Creates and edits content; reviews AI drafts. No billing or configuration access. | Email + mandatory 2FA |
| ROL-6 | **Administrator** | The owner. Full access including pricing, coupons, refunds and configuration. | Email + mandatory 2FA |

**REQ-ROL-1 (M)** — Editor and Administrator accounts must require two-factor authentication. Authentication must fail closed if the second factor is unavailable.

**REQ-ROL-2 (M)** — Role assignment must be auditable: every change records actor, target, old value, new value and timestamp.

**REQ-ROL-3 (S)** — Administrators must be able to impersonate a reader account read-only for support purposes, with the impersonation recorded in the audit log.

---

## 4. Membership tiers and access control

### 4.1 Tier definitions

Prices are **starting points, configurable by the Administrator without a code change** (CON-5).

| Tier | Audience | Entitlements | Starting price |
| --- | --- | --- | --- |
| **Free** | Visitors | Weekly newsletter, article previews, selected full articles, public news feed | ₹0 |
| **Plus** | Regular readers | All case studies, weekly geopolitical brief, full archive search | ₹499 / month |
| **Premium** | Professionals | Everything in Plus, long-form deep dives, downloadable templates, live Q&A access, e-book discounts | ₹999 / month |

### 4.2 Requirements

**REQ-TIER-1 (M)** — Every content item must carry exactly one minimum access tier. Content must not be publishable without this attribute set.

**REQ-TIER-2 (M)** — Access control must be enforced server-side. Serving full content to the client and hiding it with styling or script is not acceptable.

**REQ-TIER-3 (M)** — Annual plans must be offered at approximately two months' discount relative to twelve monthly payments. The exact ratio must be configurable.

**REQ-TIER-4 (M)** — The system must support local pricing in INR, USD, EUR, GBP, AED and SGD, selected from the reader's country, with USD as the fallback for unlisted countries.

**REQ-TIER-5 (M)** — On subscription expiry or payment failure, entitlement must fall to Free after a configurable grace period, defaulting to **3 days**.

**REQ-TIER-6 (M)** — Reminder notifications must be sent before expiry and after downgrade. Timings must be configurable.

**REQ-TIER-7 (S)** — The Administrator must be able to create additional tiers without a code change.

**REQ-TIER-8 (M)** — A tier change must take effect immediately on upgrade. On downgrade, the existing entitlement must persist until the end of the paid period.

**REQ-TIER-9 (M)** — Entitlement must be derived from verified payment state at the time of each access decision, never cached in a client-readable token beyond a short, configurable lifetime.

---

## 5. Reader experience

### 5.1 Publication

**REQ-PUB-1 (M)** — The home page must present the latest case study, the latest geopolitical brief, the current news feed and an unambiguous subscribe call to action.

**REQ-PUB-2 (M)** — The system must support these content types, each with category, tags, author, estimated reading time and access tier: case study, business lesson, geopolitical brief, article, e-book.

**REQ-PUB-3 (M)** — Readers below the required tier must receive a preview followed by a subscription prompt. Preview length must be configurable per content type.

**REQ-PUB-4 (M)** — Preview text must be visible to search engine crawlers for indexing. The implementation must not cloak — crawlers and readers must receive the same preview.

**REQ-PUB-5 (M)** — Archive search must filter by keyword, industry, region, topic and tier, and must indicate which results the reader can currently open.

**REQ-PUB-6 (M)** — The interface must be mobile-first and must offer light and dark reading modes, with the choice persisted per reader.

**REQ-PUB-7 (S)** — Each article must offer related-article recommendations.

**REQ-PUB-8 (S)** — Readers must be able to bookmark articles and review their reading history.

**REQ-PUB-9 (S)** — Share links must be provided for major platforms, with correct link-preview metadata.

**REQ-PUB-10 (M)** — The following pages must exist and be reachable from the global footer: About, Pricing, Contact, FAQ, Privacy Policy, Terms of Use, Refund and Cancellation Policy.

### 5.2 Accounts

**REQ-ACC-1 (M)** — Readers must be able to register with email and password or with Google sign-in.

**REQ-ACC-2 (M)** — Readers must be able to reset a forgotten password through a time-limited, single-use link.

**REQ-ACC-3 (M)** — The account area must show current plan, renewal date, payment method summary, invoice history and downloadable invoices.

**REQ-ACC-4 (M)** — Readers must be able to upgrade, downgrade and cancel without contacting support and without hidden steps. Cancellation must be reachable in no more than two clicks from the account page.

**REQ-ACC-5 (M)** — Readers must be able to export their personal data and request account deletion (see Section 12).

**REQ-ACC-6 (S)** — A cancellation survey must be presented at cancellation, and must be skippable.

### 5.3 Newsletter

**REQ-NL-1 (M)** — Email capture must be available on every page.

**REQ-NL-2 (M)** — A welcome sequence must be sent on subscription to the newsletter.

**REQ-NL-3 (M)** — A weekly digest must be sent to subscribed readers.

**REQ-NL-4 (M)** — Newsletter delivery must integrate with an external provider by API, and the provider must be replaceable without a rebuild (CON-5).

**REQ-NL-5 (M)** — Every marketing email must carry a working one-click unsubscribe.

---

## 6. E-book store

**REQ-EB-1 (M)** — The store must operate independently of subscriptions. A visitor must be able to buy an e-book without a subscription.

**REQ-EB-2 (M)** — The store listing must show cover, title, short description, price in the reader's currency, sample availability and a purchase action.

**REQ-EB-3 (M)** — Each book must have a detail page with long description, table of contents, preview and related titles.

**REQ-EB-4 (S)** — Each book detail page must support reviews, subject to moderation.

**REQ-EB-5 (M)** — Checkout must support one or more books in a single transaction, a coupon field, and must issue an emailed receipt.

**REQ-EB-6 (M)** — After a verified payment, the buyer must receive download links in both PDF and EPUB, by email and in their account.

**REQ-EB-7 (M)** — Download links must expire after a configurable period and must enforce a configurable maximum download count.

**REQ-EB-8 (M)** — E-book files must be held in private storage. No file may be reachable by a predictable or permanent public URL.

**REQ-EB-9 (S)** — Purchased PDFs should carry a visible watermark identifying the purchaser.

**REQ-EB-10 (M)** — Premium subscribers must receive a configurable discount or complimentary access to selected titles, set per title by the Administrator.

**REQ-EB-11 (M)** — The Administrator must be able to upload a title, set prices per currency, mark it featured, enable or disable it, and view sales per title.

**REQ-EB-12 (M)** — A buyer must be able to re-download a purchased title within the entitlement window after an exhausted or expired link, through a self-service action.

**REQ-EB-13 (W)** — Bundles, pre-orders and a free e-book as a newsletter incentive are deferred to a later release.

---

## 7. Payments

This section states commercial and behavioural requirements. The integration design is specified in the *Backend Requirements Specification*, Section 7.

### 7.1 Provider and account

**REQ-PAY-1 (M)** — All payments must be processed through **Razorpay hosted checkout**. No card data may be captured, transmitted or stored by Kairos (CON-1).

**REQ-PAY-2 (M)** — Live payment testing must not begin before Razorpay business verification and international payment approval are complete (ASM-1).

**REQ-PAY-3 (M)** — The entire payment surface must be built and verified in Razorpay **test mode** before any live credential is configured.

### 7.2 Methods and currency

**REQ-PAY-4 (M)** — Indian readers must be offered UPI, cards, net banking and wallets.

**REQ-PAY-5 (M)** — International readers must be offered international cards.

**REQ-PAY-6 (M)** — Prices must be displayed in the reader's local currency per REQ-TIER-4 and charged in that currency where the provider supports it.

**REQ-PAY-7 (S)** — Where a currency is unsupported for charging, the reader must be shown the charge currency and an indicative local-currency equivalent before confirming.

### 7.3 Subscriptions

**REQ-PAY-8 (M)** — Monthly and annual recurring plans must be created in the provider and mapped to Kairos tiers. The mapping must be visible to the Administrator.

**REQ-PAY-9 (M)** — The system must handle the full subscription lifecycle: authentication, activation, successful charge, failed charge and retry, halt, pause, resume, cancellation and completion.

**REQ-PAY-10 (M)** — **Entitlement must change only in response to a signature-verified provider webhook.** A browser redirect, a client callback or a success page must never, under any circumstance, grant or extend access. This is the single most important control in this specification.

**REQ-PAY-11 (M)** — Webhook processing must be idempotent. Repeated delivery of the same event must not produce duplicate entitlement, duplicate email or duplicate accounting records.

**REQ-PAY-12 (M)** — The system must subscribe to, at minimum: `subscription.authenticated`, `subscription.activated`, `subscription.charged`, `subscription.pending`, `subscription.halted`, `subscription.cancelled`, `subscription.completed`, `subscription.paused`, `subscription.resumed`, `subscription.updated`, `payment.captured`, `payment.failed` and `order.paid`.

### 7.4 Regulatory constraints on recurring payments

These constraints are imposed by the Reserve Bank of India and are not discretionary. **The figures below must be re-confirmed against the current RBI circular and with Razorpay before the Phase 2 design freeze** (see DEC-5).

**REQ-PAY-13 (M)** — For recurring debits on **domestic** cards, the system must accommodate the RBI e-mandate framework: additional factor of authentication is required above a per-transaction threshold understood to be **₹15,000**, and the card issuer sends a pre-debit notification at least **24 hours** before each debit.

**REQ-PAY-14 (M)** — Because the ₹999 Premium monthly price sits below that threshold, monthly plans are expected to debit without per-transaction AFA. **Annual plans at roughly ₹9,990 also sit below it, but a future price rise or a multi-year plan could cross it.** The system must therefore handle an AFA-required outcome gracefully rather than treating it as a hard failure, and must surface it to the reader as an action to complete.

**REQ-PAY-15 (M)** — The renewal reminder schedule must not assume the debit occurs at a precise moment, because the issuer's pre-debit notification and the actual debit are separate events outside Kairos's control.

**REQ-PAY-16 (S)** — Guidance available at the time of writing indicates the RBI e-mandate framework applies to domestic cards and **not** to international cards, and that international card subscription payments settle in INR. Both points must be confirmed with Razorpay in writing and recorded in the decision register.

### 7.5 Dunning and failure handling

**REQ-PAY-17 (M)** — On a failed renewal the system must retain entitlement for the grace period (REQ-TIER-5), notify the reader, and provide a self-service route to update the payment method.

**REQ-PAY-18 (M)** — The system must track provider-side retry attempts and must not duplicate them with its own retries.

**REQ-PAY-19 (M)** — On exhaustion of retries the subscription must be marked halted, entitlement downgraded to Free, and the reader notified with a recovery route.

**REQ-PAY-20 (M)** — The Administrator must be alerted when the daily count of failed payments exceeds a configurable threshold.

### 7.6 Coupons, invoicing and refunds

**REQ-PAY-21 (M)** — The Administrator must be able to create percentage or fixed-amount coupon codes with expiry date, total usage limit, per-reader usage limit and tier restriction, without a code change.

**REQ-PAY-22 (M)** — Every successful payment must produce an emailed receipt and a downloadable invoice carrying GST details where applicable.

**REQ-PAY-23 (M)** — Refunds must be initiable by the Administrator, must be recorded against the original payment, and must adjust entitlement according to the published Refund Policy.

### 7.7 Contingency

**REQ-PAY-24 (M)** — If recurring international card billing proves unavailable (RSK-1), the system must support, as a documented fall-back: **(a)** annual one-time payment with a renewal reminder and a manual renewal path, and **(b)** the option to route international sales through a merchant-of-record provider. The data model must not assume that every paid entitlement originates from a provider-managed subscription object.

---

## 8. Editorial and AI-assisted news

### 8.1 Position

The news pipeline exists to support the owner's original analysis. Kairos does not compete on breaking-news speed, and no requirement here should be implemented in a way that implies it does.

### 8.2 Requirements

**REQ-NEWS-1 (M)** — A scheduled service must collect items from licensed news APIs, permitted RSS feeds and official sources, on a configurable interval with a default of 15–30 minutes.

**REQ-NEWS-2 (M)** — Each source's terms of use must be reviewed and recorded before that source is enabled. A source must not be enabled without a recorded review.

**REQ-NEWS-3 (M)** — The service must deduplicate items, classify them by topic and region, and rank them by assessed importance.

**REQ-NEWS-4 (M)** — Generated items must contain only an original summary of 2–3 sentences, the topic, the region, a "why it matters for business" line, the publication timestamp and a link to the source.

**REQ-NEWS-5 (M)** — The service must never reproduce source article text verbatim beyond short quotation with attribution.

**REQ-NEWS-6 (M)** — Two operating modes must be supported: **(a)** auto-publish to the free news feed, restricted to low-risk headline summaries, and **(b)** route all items to a human review queue. **Mode (b) must be the default and must remain in force for at least the first month of operation.**

**REQ-NEWS-7 (M)** — Every generated item must display its source and timestamp and must carry a visible **"AI-assisted"** label.

**REQ-NEWS-8 (M)** — The service must flag items it assesses as low-confidence for mandatory review regardless of operating mode.

**REQ-NEWS-9 (M)** — No AI-generated text may appear in paid content without human review and approval.

**REQ-NEWS-10 (M)** — The service must draft a weekly geopolitical brief from the week's items for the owner to edit and publish. The draft is an input to the paid product, not the paid product.

**REQ-NEWS-11 (M)** — The Administrator must be able to pause collection, block individual sources, edit the topic list, and view cost per day. A configurable **daily spend cap** must halt processing when reached, with an email alert at 80% of the cap.

**REQ-NEWS-12 (M)** — A failure in the news service must not affect the availability of the publication or the payment flow.

---

## 9. Administration and operations

**REQ-ADM-1 (M)** — Content authoring must support title, body, images, category, tags, tier, author, publication date, scheduled publication, draft state and preview.

**REQ-ADM-2 (M)** — A single dashboard must show: new subscribers, cancellations, monthly revenue by country and currency, top-performing articles, free-to-paid conversion, failed payments, uptime, news service status and its daily cost.

**REQ-ADM-3 (M)** — The following transactional emails must be sent automatically: welcome, payment receipt, renewal reminder, failed-payment notice, cancellation confirmation and weekly digest.

**REQ-ADM-4 (M)** — Coupons must be creatable, limitable and expirable from the administration interface (REQ-PAY-21).

**REQ-ADM-5 (M)** — The Administrator must be alerted on: site unavailability, failed backup, payment processing failure, security event, news service error and spend cap reached.

**REQ-ADM-6 (M)** — Security updates must be applied automatically. Feature updates must be tested on a staging copy before production and applied in a scheduled monthly maintenance window.

**REQ-ADM-7 (M)** — Payments, email, news collection and analytics must be integrated as independently replaceable components (CON-5).

**REQ-ADM-8 (M)** — New tiers, prices, offers and content types must be configurable without a code change.

**REQ-ADM-9 (M)** — A staging environment that mirrors production configuration must exist and must use provider test credentials only.

**REQ-ADM-10 (M)** — All administrative actions affecting money, access or configuration must be written to an append-only audit log retained for at least 12 months.

**REQ-ADM-11 (S)** — The Administrator must be able to search readers by email and view a single reader's subscription, payment and entitlement history.

**REQ-ADM-12 (M)** — The owner must be able to export subscriber, payment and content data at any time, in a documented, non-proprietary format.

---

## 10. Non-functional requirements

### 10.1 Performance and capacity

These are **targets to be validated by measurement before launch**, not characteristics of any existing system.

| Ref | Requirement | Target | Verification |
| --- | --- | --- | --- |
| NFR-1 (M) | Page load | Largest Contentful Paint under **2.5 s** on a mid-range Android handset over 4G | Field and lab measurement on the launch content set |
| NFR-2 (M) | Public traffic | **100,000 page views/day** on cacheable pages with no degradation | Load test |
| NFR-3 (M) | Authenticated concurrency | **300 concurrent signed-in users** without error | Load test; this is the binding constraint, as these responses are not cacheable |
| NFR-4 (M) | Availability | **99.9%** monthly, excluding announced maintenance | External uptime monitoring |
| NFR-5 (M) | Spike test | A documented load test using k6 or equivalent, results shared with the owner | Pre-launch gate |
| NFR-6 (M) | Growth statement | The engineering team must state in writing what must change to support ten times the traffic | Written deliverable |

**REQ-PERF-1 (M)** — Public article pages must be cacheable at the CDN edge. Authenticated and paid responses must be excluded from shared caches, and must carry cache headers that prevent intermediary storage.

**REQ-PERF-2 (M)** — Images must be served in a modern format with responsive sizing and lazy loading.

**REQ-PERF-3 (S)** — A page cache and an object cache must be in use.

### 10.2 Reliability

**REQ-REL-1 (M)** — Recovery Time Objective: **2 hours**. Recovery Point Objective: **24 hours**.

**REQ-REL-2 (M)** — Automated daily backups of files and database, retained **30 days**, stored off-host in a separate region.

**REQ-REL-3 (M)** — A documented restore test must be completed before launch and repeated quarterly. An untested backup is not a backup.

**REQ-REL-4 (M)** — Uptime checks must run at one-minute intervals with alerting by email and phone.

**REQ-REL-5 (M)** — Payment webhook processing must be durable: an event accepted from the provider must survive an application restart before it is processed.

### 10.3 Usability and accessibility

**REQ-UX-1 (M)** — The publication must meet WCAG 2.1 Level AA for colour contrast, keyboard navigation, focus visibility and text alternatives.

**REQ-UX-2 (M)** — Both reading modes must satisfy contrast requirements independently.

**REQ-UX-3 (S)** — Core reading pages must remain usable with JavaScript unavailable.

### 10.4 Maintainability

**REQ-MNT-1 (M)** — Plugin and dependency count must be minimised, and every dependency must be actively maintained at the time of selection.

**REQ-MNT-2 (M)** — Deployment, configuration and restore procedures must be documented to a standard that allows a different engineer to operate the system.

---

## 11. Security

**REQ-SEC-1 (M)** — All traffic must be served over HTTPS with HSTS. The origin must not be reachable except through the CDN.

**REQ-SEC-2 (M)** — The site must sit behind Cloudflare with proxying enabled, SSL mode Full (strict), WAF, bot protection and DDoS protection active.

**REQ-SEC-3 (M)** — Rate limiting must be applied to sign-in, registration, password reset, checkout and download endpoints.

**REQ-SEC-4 (M)** — Two-factor authentication is mandatory for Editor and Administrator accounts (REQ-ROL-1).

**REQ-SEC-5 (M)** — The administrative sign-in path must not be the platform default, and failed sign-in attempts must be limited and logged.

**REQ-SEC-6 (M)** — Webhook endpoints must verify the provider's signature on the **raw request body** before any parsing, and must reject unverified requests without side effects.

**REQ-SEC-7 (M)** — File uploads must be restricted by type and size and must not be executable from the web root.

**REQ-SEC-8 (M)** — E-book files must reside in private storage accessible only through short-lived signed URLs (REQ-EB-8).

**REQ-SEC-9 (M)** — Secrets must be held in managed secret storage. A secret committed to source control must be treated as compromised and rotated.

**REQ-SEC-10 (M)** — Passwords must be stored using a current memory-hard hashing algorithm. Reversible storage is prohibited.

**REQ-SEC-11 (M)** — A weekly security and update report must be delivered to the owner.

**REQ-SEC-12 (S)** — A documented incident response procedure must exist, naming who is contacted and in what order.

**REQ-SEC-13 (M)** — Personal data must be encrypted in transit and at rest.

---

## 12. Legal, tax and compliance

The owner is responsible for obtaining professional advice. The engineering obligation is to build a system that supports the resulting decisions.

**REQ-LEG-1 (M)** — Privacy Policy, Terms of Use, Refund and Cancellation Policy and contact details must be published before the payment provider's review.

**REQ-LEG-2 (M)** — The system must support India's **DPDP Act** and, for readers in the EU and UK, **GDPR**: lawful basis capture, cookie consent, consent withdrawal, data export and account deletion.

**REQ-LEG-3 (M)** — Cookie consent must default to the privacy-preserving option. Non-essential tracking must not run before consent.

**REQ-LEG-4 (M)** — Invoices must carry GST details where applicable. Treatment of exported digital services, including whether a Letter of Undertaking applies, must be confirmed by a chartered accountant before live payments (ASM-6).

**REQ-LEG-5 (M)** — The business entity must be determined before provider verification, as verification and settlement accounts depend on it.

**REQ-LEG-6 (M)** — Only original writing, licensed imagery and permitted sources may be published.

**REQ-LEG-7 (M)** — A plain-language disclaimer must state that content is educational and is not financial or legal advice.

**REQ-LEG-8 (M)** — AI-assisted content must be labelled and human-reviewed before reaching paid readers (REQ-NEWS-7, REQ-NEWS-9).

**REQ-LEG-9 (M)** — Cancellation must be self-service with no hidden steps (REQ-ACC-4).

**REQ-LEG-10 (M)** — Analytics must be privacy-respecting; personal data must not be passed to analytics providers without a lawful basis.

---

## 13. Architecture

### 13.1 Platform decision — open

Version 1.0 of this brief recommended **managed WordPress** with a membership plugin, WooCommerce and a separate Python or Node service for news collection, on the grounds that the owner can operate it without a developer.

That recommendation remains defensible for the publication and store. However, the decision to build a **custom backend** materially changes it, and the two routes are not compatible half-way. This is recorded as **DEC-1** and must be settled before Phase 1 completes. The *Backend Requirements Specification* sets out the custom-build route in full; the comparison below is the basis for the decision.

| Factor | Managed WordPress + plugins | Custom backend |
| --- | --- | --- |
| Time to launch | Shorter | Longer |
| Owner self-sufficiency | High — familiar editing and plugin administration | Requires a purpose-built admin surface |
| Billing correctness | Dependent on plugin quality; harder to audit | Fully controlled and testable |
| Multi-currency and tier logic | Constrained by plugin capability | Unconstrained |
| Ongoing maintenance | Plugin updates and compatibility risk | Dependency management and hosting |
| Cost at this scale | Lower initially | Higher initially |
| Data ownership and export | Plugin-dependent schema (RSK-5) | Fully owned |
| Suitability to the revenue model | Adequate | Strong |

The deciding question is not technical capability but **who operates the system after handover**, and how much billing complexity the business genuinely needs on day one.

### 13.2 Infrastructure requirements, independent of that decision

**REQ-ARC-1 (M)** — Cloudflare must front all traffic (REQ-SEC-2).

**REQ-ARC-2 (M)** — Hosting must be in a Mumbai or Singapore region to serve the primary audience.

**REQ-ARC-3 (M)** — The news service must be deployed and scaled independently of the publication, so that its failure cannot affect reading or payment (REQ-NEWS-12).

**REQ-ARC-4 (M)** — Payment, email, news and analytics integrations must sit behind internal interfaces that allow provider substitution (REQ-ADM-7).

**REQ-ARC-5 (M)** — Separate production and staging environments with separate credentials (REQ-ADM-9).

### 13.3 Domain, accounts and ownership

**REQ-OWN-1 (M)** — The `.com` domain must be registered as primary, with the `.in` redirecting to it. Registrar lock, two-factor authentication and auto-renew must be enabled.

**REQ-OWN-2 (M)** — All domain, hosting, CDN, payment, email and analytics accounts must be registered in the **owner's** name and under the owner's control (CON-2).

**REQ-OWN-3 (M)** — Developer access must be through separate, limited accounts, revoked at handover.

**REQ-OWN-4 (M)** — Business email must be established on the domain.

---

## 14. Delivery plan

Phases are sequential. **A phase must not begin until the owner has approved the preceding one in writing.** The durations below are indicative and must be confirmed by the engineering team against the agreed architecture (DEC-1).

| Phase | Scope | Indicative duration | Exit criteria |
| --- | --- | --- | --- |
| **1. Foundation** | Domain, hosting, Cloudflare, design approval, page templates, security baseline, backups, staging environment | Weeks 1–2 | Design approved; staging reachable; first backup restored successfully |
| **2. Subscriptions and payments** | Accounts, tiers, paywall, Razorpay test mode, webhook handling, coupons, transactional email | Weeks 3–5 | Section 15 payment checklist passed in test mode |
| **3. Store and news** | E-book store, secure delivery, news collection, review queue, weekly brief draft | Weeks 5–7 | Purchase-to-download verified; news queue operated for one week |
| **4. Test and launch** | Load test, restore test, live payment verification, legal page review, handover | Weeks 7–8 | Section 15 handover checklist complete |

---

## 15. Acceptance

### 15.1 Payment test checklist — must pass in test mode before Phase 2 approval

| # | Case | Expected result |
| --- | --- | --- |
| 1 | Successful first subscription payment | Entitlement granted only after webhook; receipt sent once |
| 2 | Failed first payment | No entitlement granted; reader informed |
| 3 | Successful renewal | Entitlement extended; receipt sent |
| 4 | Failed renewal | Grace period applied; reminder sent; entitlement retained |
| 5 | Retries exhausted | Subscription halted; entitlement downgraded; recovery route offered |
| 6 | Cancellation by reader | Entitlement retained to period end, then downgraded |
| 7 | Refund issued | Recorded against original payment; entitlement adjusted per policy |
| 8 | **Webhook replayed** | No duplicate entitlement, email or accounting record |
| 9 | **Webhook with invalid signature** | Rejected; no state change; logged |
| 10 | **Webhook received out of order** | Final state correct regardless of arrival order |
| 11 | Upgrade mid-cycle | Immediate access; proration applied as configured |
| 12 | Downgrade mid-cycle | Access retained to period end |
| 13 | Coupon applied at limit | Rejected with a clear message |
| 14 | One-time e-book purchase | Download link issued after webhook only |
| 15 | Download link expired and re-requested | Self-service re-issue works within entitlement window |

### 15.2 Handover checklist

- [ ] Owner holds administrative access to domain, hosting, Cloudflare, Razorpay, email and analytics
- [ ] Live verification: one real payment in INR, one in a foreign currency, and one refund
- [ ] Access rules verified: Free, Plus and Premium readers each see only their entitled content
- [ ] E-book purchase, link expiry and re-download verified
- [ ] Backup restored successfully on a test copy
- [ ] Load test results shared and meeting Section 10.1
- [ ] News pipeline operated under review mode for one week; spend cap and pause control verified
- [ ] Privacy Policy, Terms of Use and Refund Policy published
- [ ] Administrator guide delivered (written or recorded)
- [ ] 30-day defect correction period agreed in writing
- [ ] All developer credentials revoked

---

## 16. Decision register

Each item must be resolved and recorded with a date and a decision owner.

| Ref | Decision required | Owner | Needed by |
| --- | --- | --- | --- |
| DEC-1 | Managed WordPress or custom backend (Section 13.1) | Owner + Engineering | End of Phase 1 |
| DEC-2 | Final tier names and prices | Owner | Phase 2 start |
| DEC-3 | Business entity and GST registration status | Owner + CA | Before provider verification |
| DEC-4 | Logo, colour palette and style references | Owner | Phase 1 start |
| DEC-5 | Written confirmation from Razorpay on recurring international card support, supported currencies, settlement currency and applicable RBI treatment | Owner | Phase 2 design freeze |
| DEC-6 | Initial news sources and topic list, with terms reviewed | Owner + Legal | Phase 3 start |
| DEC-7 | Email service provider selection | Owner | Phase 2 start |
| DEC-8 | Hosting provider and region | Owner + Engineering | Phase 1 start |
| DEC-9 | Refund policy terms, including partial-period treatment | Owner + Legal | Phase 2 start |

---

## Appendix A — Source document

This specification restates and structures the brief *Kairos: Website Requirements Document*, 19 November 2026. Where this document adds regulatory detail, acceptance criteria or a decision register, that material is new and is marked as requiring confirmation where it has not been verified with the relevant provider or adviser.
