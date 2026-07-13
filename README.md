# Vishwas — MSME Credit Passport

**Team Perceptron** · Aman Kumar Maurya · [IDBI Innovate 2026](https://hack2skill.com/event/idbinnovate) · Track 3: Financial Health Score

## The idea

A portable, explainable **MSME Financial Health Passport** that aggregates GST, UPI, Account Aggregator and EPFO data into one multidimensional score — issued to and owned by the MSME itself, not locked inside a single bank's system. It powers IDBI Bank's underwriting (via i-MSME Express-style integration), routes qualified prospects into IDBI's fast-growing co-lending partner network, and is designed from day one to be interoperable with RBI's Unified Lending Interface (ULI).

Unlike existing vendor scorecards (Jocata's SME DNA, CRIF), Vishwas is built around three things they don't offer together: **borrower ownership**, **explainability-by-design** (for RBI's Aug 2024 Model Risk Management guidance), and a **fallback scoring path** for MSMEs below the GST registration threshold.

## Live demo

Open [`webapp/index.html`](./webapp/index.html) or visit the deployed link — pick a sample MSME profile and watch a real, transparent weighted-scorecard engine compute the Financial Health Score, generate an explainability report, issue a downloadable verifiable-credential-style passport, and show the bank/co-lending underwriting view that consumes it. All computation runs client-side in the browser — nothing is hard-coded per profile.

## Repo structure

```
webapp/index.html   — the interactive prototype (static, zero build step)
Prototype Submission Deck _ IDBI Innovate.pdf   — official Hack2skill template
```

## Tech stack

Vanilla HTML/CSS/JS for the prototype (zero dependencies, deploys anywhere). See the submission deck for the full target architecture (AA/GSTN/UPI integration layer, explainable scoring engine, credential issuance service, lender-facing APIs).

## Market basis

MSME credit gap of ₹25–30 lakh crore (SIDBI, May 2025; Deloitte); only 14–41% of MSMEs have formal credit access; India's co-lending AUM has crossed ₹1.1 lakh crore, growing 35–40%/year under RBI's Co-Lending Directions 2025; RBI's Unified Lending Interface has 64 lenders live, growing 78% YoY. Full sourcing in the submission deck.
