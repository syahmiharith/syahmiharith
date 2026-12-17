# Zulsyahmi Zulkefli

Full-stack developer · Final-year Computer Science and Engineering student at Sungkyunkwan University · Available from March 2027

[Portfolio](https://zsyahmi.dev) · [LinkedIn](https://www.linkedin.com/in/zsyahmi/)

## Selected work

### 01 · [SplitFlow](https://zsyahmi.dev/work/splitflow)

**Creator & Full-Stack Developer** · Next.js, React, TypeScript, Supabase PostgreSQL

I built SplitFlow so people can ask whether a purchase fits their budget, record expenses and split bills in one conversation. The OpenAI API interprets requests, TypeScript calculates balances and users approve proposed changes before the server saves them.

- Cut the time to open 6,567 transactions from 4.71 to 1.89 seconds in a local desktop benchmark by reusing date and currency formatters.
- Tested CSV imports against 58,663 records in 214 files. Replaying the bank statements added no duplicates.
- Used idempotency keys and PostgreSQL revision checks to prevent duplicate expenses. All nine local trials of concurrent approvals or dropped responses saved one expense each.

[Try the guided demo with fictional records](https://splitflow.zsyahmi.dev/?sample=1) · [Watch the walkthrough](https://zsyahmi.dev/work/splitflow)

### 02 · [Receipt-to-Form](https://github.com/syahmiharith/receipt-to-form)

I built a Next.js editor that pairs Gemini’s extracted fields with the original receipt. Users can correct values and export CSV or JSON. I added Zod validation and [tested failed receipts in isolation](https://github.com/syahmiharith/receipt-to-form/pull/43) so retries skip completed work.

A [validation upgrade](https://github.com/syahmiharith/receipt-to-form/commit/556d3d93ad4be6bb8a889adfc025afa6310c8240) covers missing amounts and malformed provider values.

[Try demo](https://receipt-to-form-syahmiharith.vercel.app/) · [Read case study](https://zsyahmi.dev/work/receipt-to-form)

### 03 · [Inventory Request System](https://github.com/syahmiharith/inventory-request-system)

I separated approval from fulfilment. When staff issue supplies, a single PostgreSQL transaction updates stock, request status and audit history. In a test with two requests competing for the last available stock, only one succeeded. The local suite passed 30 unit tests, 29 integration tests and 10 browser journeys.

[Fulfillment tests](https://github.com/syahmiharith/inventory-request-system/blob/00d4dacec0d3265c3dfa14a8c4358f86b9653e2d/tests/integration/fulfill-request.test.ts) cover shortages, transaction rollback and repeat issuance.

[Try demo](https://inventory-request-system-syahmiharith.vercel.app/) · [Read case study](https://zsyahmi.dev/work/inventory-request-system)

## Open source

Merged contributions to [Career-Ops](https://github.com/career-ops-hq/career-ops)

- [Codex workflow support · #41](https://github.com/career-ops-hq/career-ops/pull/41)
- [Structured evaluation summaries · #444](https://github.com/career-ops-hq/career-ops/pull/444)
