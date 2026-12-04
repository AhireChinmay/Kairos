# Kairos

Kairos is a planned premium publication for business case studies, practical business lessons, e-books, and analysis of geopolitical and economic developments that affect businesses. It is for founders, managers, students, and professionals in India and internationally.

The product is intended to earn revenue from paid memberships and one-time e-book purchases. A business target in the project brief is **₹50 lakh gross revenue by the end of 2027**; this is a target, not a forecast or guarantee.

## Project scope

### Reader experience

- A fast, mobile-first publication with a home page, searchable archive, categories, and topic and region filters.
- Original case studies, business lessons, articles, geopolitical briefs, and e-books, with authorship, reading time, tags, and access level.
- Free previews and a clear subscription prompt for paid articles; previews should remain useful to search engines.
- Reader accounts, profile and billing history, self-service plan changes and cancellation, bookmarks, reading history, and related articles.
- Newsletter signup, welcome emails, and a weekly digest.
- A separate e-book store with previews, coupons, secure time-limited downloads, and purchase receipts.
- About, Pricing, Contact, FAQ, Privacy, Terms, and Refund and Cancellation pages.
- Light and dark reading modes and privacy-conscious traffic and subscription conversion analytics.

### Membership and revenue model

Starting prices from the requirements brief (the owner may change these):

| Tier | Starting price | Intended access |
| --- | --- | --- |
| Free | ₹0 | Newsletter, previews, and selected free articles |
| Plus | ₹499/month | Case studies, weekly geopolitical brief, and archive search |
| Premium | ₹999/month | Plus benefits, in-depth analysis, templates, live Q&A, and selected e-book benefits |

Annual plans are expected to cost about ten months of monthly billing. The product should allow local pricing where supported (INR, USD, EUR, GBP, AED, and SGD), with USD as the fallback. Coupons and tier-specific offers should be manageable without code changes.

### Editorial and news workflow

- A small scheduled service may collect headlines from permitted APIs, RSS feeds, and official sources; source terms must be checked before use.
- It should deduplicate and categorize items, then create short original summaries with source links, timestamps, and an “AI-assisted” label.
- Begin with a human approval queue. The service must not reproduce full source articles; paid editorial content always requires human review.
- Include controls to pause collection, block sources, manage topics, and cap and monitor daily API/AI spend.
- The news feed supports the publication; Kairos's value is original analysis and case studies, not competing on breaking-news speed.

### Payments and operations

- Use hosted Razorpay checkout so card details do not pass through Kairos. Grant or remove paid access only after a verified payment or subscription webhook.
- Build and test in Razorpay test mode first. Confirm international recurring-payment support with the provider before choosing the launch flow.
- Automate receipts, renewal reminders, failed-payment notices, grace-period downgrades, backups, and owner alerts where supported.
- Give the owner a simple workflow for publishing, reviewing news drafts, and viewing subscribers, revenue, cancellations, content performance, and service status.

## Planned architecture

The requirements recommend **managed WordPress** for publishing and owner-operated administration, with a mature membership plugin, WooCommerce for digital products, and Razorpay integration. A separate small Python or Node.js service is proposed for scheduled news collection and draft creation through the WordPress REST API. Cloudflare, managed hosting, a newsletter provider, and an independent backup/monitoring service are candidates.

These are planning recommendations, not deployed services or final vendor selections. Keep payments, email, news collection, and analytics replaceable through provider integrations. Confirm vendors, plugin compatibility, hosting, and recurring/international billing before implementation.

## Security, compliance, and quality goals

- Require two-factor authentication for editor and admin accounts; keep secrets out of source control.
- Verify payment webhooks, rate-limit sensitive flows, restrict uploads, and store purchased e-books privately with expiring, limited-use links.
- Use HTTPS, Cloudflare protections, daily off-site backups, and documented restore tests.
- Support applicable privacy obligations, consent, data export/deletion, and clear privacy, terms, refund, and cancellation information.
- Have a qualified Indian chartered accountant and lawyer confirm GST, export-tax, business-entity, and privacy requirements before launch.
- Performance goals from the brief: LCP below 2.5 seconds on a mid-range phone over 4G; 100,000 cached page views/day; 300 concurrent logged-in users; and 99.9% monthly uptime. These are targets to validate with measurements and load tests, not current guarantees.
- Use original writing, licensed imagery, and permitted news sources. Editorial content is educational and is not financial or legal advice.

## Delivery phases

1. **Foundation:** approve design, choose domain and managed hosting, establish page templates, security basics, and backups.
2. **Subscriptions and payments:** accounts, access tiers, paywall, coupons, email flows, and Razorpay test-mode webhook handling.
3. **Store and news workflow:** e-book checkout and secure delivery, plus the news collection and human-review queue.
4. **Testing and launch:** payment and access checks, restore test, load test, legal-page review, live-payment readiness, and owner handover.

Each phase should be reviewed and approved by the owner before the next begins.

## Documentation

| Document | Purpose |
| --- | --- |
| [Website Requirements Specification v2.0](./docs/Kairos-Website-Requirements-Specification-v2.0.md) ([.docx](./docs/Kairos-Website-Requirements-Specification-v2.0.docx)) | The formal product specification. Numbered requirements with MoSCoW priorities, acceptance criteria, risks and a decision register. Governs scope. |
| [Backend Requirements Specification v1.0](./docs/Kairos-Backend-Requirements-Specification-v1.0.md) ([.docx](./docs/Kairos-Backend-Requirements-Specification-v1.0.docx)) | Server-side design: services, data model, API surface, Razorpay integration, security and acceptance tests. |
| [Kairos Website Requirements Document.docx](./Kairos%20Website%20Requirements%20Document.docx) | The original brief of 19 November 2026, retained as the v1.0 source of record. Superseded by the specification above. |

**Open decision:** the original brief recommends managed WordPress, which implies no custom backend. The Backend Requirements Specification assumes a custom build. That choice is recorded as DEC-1 and must be settled before Phase 2 begins.

## Repository layout

```text
frontend/
  README.md                 Frontend status and prototype notes
  prototypes/               Existing standalone HTML design explorations
backend/
  README.md                 Backend and integration scope
Kairos Website Requirements Document.docx
LICENSE                     Proprietary; all rights reserved
README.md
```

The HTML files are design explorations, not a production frontend. There is no production backend, deployment configuration, or application package setup yet. This repository is a project foundation for the implementation phases above.

## Getting started

At this stage, open either HTML file in `frontend/prototypes/` in a browser to view the design explorations. They load some fonts and styling from external CDNs and may require an internet connection. No build or test command is defined yet.

Before implementation begins, confirm the final design, hosting and plugin choices, payment capabilities, legal and tax details, initial news sources, and the ownership/access arrangements for all provider accounts.

## License

This repository is proprietary. All rights are reserved; see [LICENSE](./LICENSE). No open-source reuse or redistribution rights are granted by this notice.
