# AICTE Security Deposit Register

A regulatory treasury-workflow prototype for Smart India Hackathon 2026 (PS 26265). It tracks an institution's Fixed Deposit Receipt (FDR) from intake through maturity monitoring, discrepancy review, release gating, and a hash-chained audit trail.

Demo: https://aicte-treasury-portal.vercel.app/ · Decisions: [DECISIONS.md](DECISIONS.md) · Bug log: [BUGS.md](BUGS.md)

![Treasury dashboard with deposit and maturity information](docs/screenshots/01-treasury-dashboard.png)

## Walk through the seeded edge cases

1. Click **Run Demo** in the header (or **Run Demo Scenario** in the mobile drawer) to open the guided walkthrough, or jump straight to `/repository/fdr-ec-04-ifsc-mismatch` to inspect a declared-bank vs. IFSC-prefix conflict.
2. Compare declared and mock CBS-confirmed fields on that record and follow the discrepancy flag into officer review.
3. Switch role to **Regional Officer** and open `/repository/fdr-ec-05-release-blocked`. An unresolved lien discrepancy triggers a hard HTTP 422 release block until cleared.

## Run locally

```bash
npm install
cp .env.example .env.local
npm test
npm run dev
```

Open `http://localhost:3000`. Optional `NEXT_PUBLIC_PORTAL_DATE` defaults to `2026-10-30` to match the seeded dataset. For a production build, run `npm run build` followed by `npm start`.

## Stack and core modules

- **Stack:** Next.js (App Router), React, TypeScript, Tailwind CSS, Vitest.
- **Rule engine:** [src/lib/rules/attentionScore.ts](src/lib/rules/attentionScore.ts) computes a transparent 0–100 score (maturity max 40, discrepancies max 30, verification max 20, renewal max 10); [src/lib/rules/discrepancyRules.ts](src/lib/rules/discrepancyRules.ts) flags mismatches and collisions.
- **Release gate:** [tests/releaseGate.test.ts](tests/releaseGate.test.ts) verifies open discrepancies block release.
- **Audit chain:** [src/lib/hashChain.ts](src/lib/hashChain.ts) and [tests/hashChain.test.ts](tests/hashChain.test.ts) implement and validate SHA-256 hash chaining.

## Limitations

- **In-memory store only:** State lives in `global.__aicte_store` ([src/lib/store/db.ts](src/lib/store/db.ts)) and resets on server restart or serverless cold start; no Prisma or SQLite database is used.
- **Simulated integrations:** Bank confirmations come from [src/lib/mockBankService.ts](src/lib/mockBankService.ts), and `POST /api/ocr-extract` ([src/app/api/ocr-extract/route.ts](src/app/api/ocr-extract/route.ts)) returns pre-authored mock JSON templates rather than running OCR on uploaded files. No real funds move.
- **Demo role switching:** API requests read the client-supplied `x-user-role` header with no real authentication or session management.
- **Pinned reference date & parallel routes:** Maturity calculations default to `2026-10-30`. The app includes overlapping prototype routes (`/blueprint-analysis`, `/dashboard`, and both `/verification` and `/bank-verification`).
- **No CI:** No GitHub Actions workflow is configured. **License:** [Apache-2.0](LICENSE).
