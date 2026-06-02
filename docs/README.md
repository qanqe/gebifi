# GebiFi

**Earned Wage Access for Ethiopian salaried workers.**

GebiFi lets formal salaried workers — starting with NGO staff in Addis Ababa — access the wages they have already earned before official payday. No loan. No credit score. No default risk. Money they earned, available when they need it.

---

## How It Works

Workers earn a daily growing balance based on their salary. They request access anytime. The amount is deducted automatically from their next paycheck by their employer. GebiFi never touches the repayment — the employer handles it through normal payroll.

A flat 3.3% service fee is charged once per cycle on the total amount accessed — never per claim, never upfront.

---

## What GebiFi Is

- A **technology vendor** — not a financial institution
- Financial services are provided under a licensed MFI partner's NBE license
- GebiFi builds and operates the platform; the MFI provides float capital and regulatory cover
- Registered as a **Private Limited Company (PLC)** under Ethiopian trade law as a technology services company

---

## Current Status

**Pre-launch. Building.**

- [ ] Company registered (PLC — technology services)
- [ ] TIN obtained from ERCA
- [ ] Business bank account opened
- [ ] Telebirr business API application submitted
- [ ] MFI partner identified and in conversation
- [ ] Working prototype: HR dashboard
- [ ] Working prototype: Worker app
- [ ] First NGO employer signed
- [ ] First disbursement completed

---

## Company Registration Steps

1. Reserve GebiFi name at Ethiopian Trade Bureau
2. Prepare memorandum and articles of association
3. Register at Trade Bureau — receive business license (category: Software Development and Technology Services)
4. Register at ERCA — receive TIN
5. Open business bank account using TIN
6. Apply for Telebirr business API — same week as registration, do not wait
7. Begin MFI partner conversations

Estimated timeline: 5–10 business days for steps 1–5 if documents are in order. Use a lawyer — costs 5,000–15,000 birr and avoids delays.

---

## Documentation

| File | Contents |
|------|----------|
| `docs/context.md` | Business model, product, eligibility, fraud prevention |
| `docs/market.md` | NGO landscape, salary data, competitors, GTM strategy |
| `docs/financials.md` | Float model, fee structure, projections, funding |
| `docs/partnerships.md` | MFI strategy, Telebirr strategy, contracts, regulatory position |
| `docs/architecture.md` | Full technical architecture, flows, security, integrations |
| `docs/employer-policies.md` | Employer contract clauses and operational policies |
| `docs/open-questions.md` | All unresolved and blocked decisions — read this before building |

**Read order:** context.md → architecture.md → relevant specific doc → open-questions.md

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Mobile app | React Native |
| Web dashboards | Next.js |
| Backend API | Laravel PHP |
| Database | PostgreSQL |
| Hosting | DigitalOcean |
| SMS/OTP | Africa's Talking |
| Disbursement | Telebirr (via MFI bridge initially) |
| Queue | Laravel Queues (Redis) |

---

## Phase 1 Target

- 3 NGO employers in Addis Ababa
- ~300 employees
- Float facility: 1,200,000 birr (from MFI partner)
- Launch market: mid-size NGOs, 50–300 salaried staff
