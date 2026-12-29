# ParchiFlow — Problem Statement

## The problem

Kirana shops and small retail counters sell loose goods — rice, dal, sugar, spices, oil — against a daily rate card. The counter still writes each customer's slip (a *parchi*) by hand. Handwritten slips are slow at the counter, easy to miscalculate, hard to read, and leave the shop with no reliable record of what was sold, at what rate, or for how much.

Existing billing and POS products are built for larger stores with full inventory catalogues, product SKUs and English-first screens. They are too heavy for a counter that mainly needs today's rates and a quick, accurate customer slip in the customer's own language.

## Who is affected

- **Shopkeeper / counter staff** — need to update today's rates quickly and create a correct, itemised slip while the customer is waiting.
- **Walk-in customers** — need a readable slip in their language showing the items, weights, rates and total.
- **Returning customers** — want to keep or look up their earlier parchis without creating a full account first.

## What is needed

1. A simple per-shop rate card with common loose-goods units (`KG`, `G`, `L`, `ML`, `PCS`, `PKT`) and append-only rate history, so changing today's rate never rewrites an earlier slip.
2. A fast shorthand entry flow for counter staff: type or speak the lines, parse them deterministically, reconcile the weighed quantity, and finalise an itemised parchi.
3. A customer-facing public page per shop where a customer can view or create their parchi without an account, using one of twelve Indian languages.
4. Optional customer accounts and a "My parchis" view, while keeping guest access and guest-token tracking working.
5. A printable/shareable final slip showing the shop's UPI ID for payment; payment itself happens outside the app.
6. Daily insights for the shopkeeper and a clear audit trail, with strong tenant isolation, rate limits, input limits, CSP and least-privilege database access.

## Proposed solution

**ParchiFlow** is a small two-part web application:

- **Backend:** Java 21 + Spring Boot API with Flyway migrations, H2 for local development and PostgreSQL 18 in production.
- **Frontend:** React 18 + Vite + TypeScript SPA with twelve UI languages and deterministic multilingual parsing (no model calls).
- **Safety and correctness:** append-only rate history, stale-version protection (`409`), finalised parchis immutable, soft delete refused after finalising, strict validation and rate limits.

The repository contains the complete Phase 1 implementation, deployment configuration and documentation.

## Scope

**Included in Phase 1**

- Shopkeeper registration and login; short-lived access token, rotating HttpOnly refresh cookie.
- Rate card, shorthand parchi creation, reconciliation, finalisation, cancellation and soft delete rules.
- Public customer parchi and arranged shop page, with optional customer accounts.
- Daily insights, audit logs, multilingual UI, CI/CD and production deployment workflow.

**Deliberately out of scope for this cut**

- Payment collection or payment-status accounting.
- Udhaar ledger and credit records.
- WhatsApp or email delivery.
- Model-based parsing (the parser is deterministic).

## Success criteria

- A shopkeeper can set today's rates and finalise an itemised parchi without errors.
- Changing a rate never changes an already-finalised parchi.
- A customer can open `/p/<shopSlug>` without an account and read the slip in their language.
- Guest access, customer access and shopkeeper access remain isolated and authorised.
- Backend, frontend and deployment checks pass as documented in `README.md`.
