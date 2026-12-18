# Academy return handover — 18 Dec 2026

Existing queue/worker and costCents/priceCents patterns inform the Academy production design. Separate actual provider cost from customer credit quotes; record model/version, currency, rate card and retries; unknown usage cannot be priced as zero. Reserve and settle atomically, handle duplicate jobs and failed generations; benchmark per accepted asset rather than per render. Start with deterministic templates and local GPU candidates, original/cleared assets and human medical review. No media worker or provider was activated.

Academy PR #2 and IMPLANT PR #4: 64 committed pure JS test bodies passed in an isolated V8 runner with shims, 8 mock staff route cases passed. These are not test results for this repository. Source findings are code-review observations; no source code or manuscript modified. Native Node, database, browser, and model evaluation remain outstanding. Return changes through independent review, not a direct merge.
