# Backend

**Specification:** [Kairos — Backend Requirements Specification v1.0](../docs/Kairos-Backend-Requirements-Specification-v1.0.md). Read it before writing any code here. Appendix A gives the implementation order for Phase 2, and the sequence matters: the webhook endpoint and its test suite come before checkout, so that access is never granted on a browser redirect.

There is no backend implementation yet. The requirements recommend managed WordPress as the content and membership platform, with a separate scheduled Python or Node.js service for news collection and draft creation. Confirm the final platform, hosting, plugins, and integrations before building.

Planned responsibilities:

- Content, accounts, tier-based access, subscription state, coupons, invoices, and e-book orders/download permissions.
- Verify Razorpay webhook signatures and process payment, subscription, cancellation, and refund events idempotently; never grant access based only on a browser redirect.
- Keep e-book files in private storage and issue expiring, download-limited links after verified payment.
- Collect news from permitted sources, deduplicate it, and submit original, attributed, AI-labelled drafts for human review. Respect source terms and do not republish full articles.
- Integrate email, backups, monitoring, and analytics through replaceable providers; keep credentials in managed secrets, not in source control.

Start with Razorpay test mode and the human-review workflow. Do not enable live payments or automatic news publication until the owner has reviewed the relevant tests and controls.
