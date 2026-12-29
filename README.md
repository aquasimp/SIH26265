# AICTE Security Deposit Register

An unresolved discrepancy should stop a deposit release. This Smart India Hackathon prototype (2026, PS 26265) tracks fixed deposit receipts, compares bank details and shows why a release was blocked.

[Try a blocked release](https://aicte-treasury-portal.vercel.app/repository/fdr-ec-05-release-blocked) · [Release gate test](tests/releaseGate.test.ts) · [Design decisions](DECISIONS.md)

**Demo only.** Bank responses, OCR and user roles are simulated. Use sample records. No funds move.

![Treasury dashboard with deposit and maturity information](docs/screenshots/01-treasury-dashboard.png)

## Walk through the seeded edge cases

1. Click **Run Demo** in the header (or **Run Demo Scenario** in the mobile drawer) to open the guided walkthrough, or jump straight to `/repository/fdr-ec-04-ifsc-mismatch` to inspect a declared-bank vs. IFSC-prefix conflict.
2. Compare declared and mock CBS-confirmed fields on that record and follow the discrepancy flag into officer review.
3. Switch role to **Regional Officer** and open `/repository/fdr-ec-05-release-blocked`. An unresolved lien discrepancy triggers a hard HTTP 422 release block until cleared.

## Run locally

```bash
npm ci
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

## What resets

The [in-memory store](src/lib/store/db.ts) may reset on a server restart or cold start. The reference date stays fixed to keep the maturity examples repeatable. Role switching is a UI demonstration and provides no authentication. The [bank service](src/lib/mockBankService.ts) and [document extractor](src/app/api/ocr-extract/route.ts) return fixtures.

[Automated checks](.github/workflows/checks.yml) · [Known issues](BUGS.md) · [Apache-2.0](LICENSE)
