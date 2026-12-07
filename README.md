# AICTE Security Deposit Register

A treasury-workflow prototype for Smart India Hackathon 2026, PS 26265. It follows an institution’s fixed deposit receipt (FDR) from intake through maturity checks, discrepancy review and a release decision.

[Open the demo](https://aicte-treasury-portal.vercel.app/) · [Design decisions](DECISIONS.md)

![Treasury dashboard with deposit and maturity information](docs/screenshots/01-treasury-dashboard.png)

## Walk through a blocked release

1. Choose **Run Demo Scenario** in the header, or open the seeded receipt `fdr-ec-04-ifsc-mismatch` to inspect a conflict between the declared bank and IFSC prefix.
2. Compare the two records and follow the discrepancy into the officer’s review.
3. Open `fdr-ec-05-release-blocked` as a regional officer. An unverified lien prevents release. The release-gate tests capture the conditions that must hold.

The [bank service](src/lib/mockBankService.ts) provides simulated confirmations. A role switch changes the demonstration view. A release in the demo does not move money or instruct a bank.

## Run locally

```bash
npm install
npm test
npm run dev
```

Open [localhost:3000](http://localhost:3000). For the compiled app, run `npm run build` followed by `npm start`.

## Read the rules

| Question | Source |
| --- | --- |
| How does a deposit reach the review queue? | [Attention score](src/lib/rules/attentionScore.ts) |
| What blocks a release? | [Release-gate tests](tests/releaseGate.test.ts) |
| How does the audit chain link successive events? | [Hash chain](src/lib/hashChain.ts) and [tests](tests/hashChain.test.ts) |
| Which integrations are simulated? | [Project decisions](DECISIONS.md) and [known issues](BUGS.md) |
