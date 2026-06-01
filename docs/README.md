# EarnEarly — Earned Wage Access Platform (Ethiopia)

## What This Is

EarnEarly is a B2B earned wage access (EWA) platform built specifically for Ethiopia. It allows formal salaried employees to access a portion of their already-earned wages before payday — not as a loan, but as early access to money they have already worked for. The available balance grows daily as the worker earns. Repayment is automatic via employer payroll deduction. There is zero interest. Ever.

The platform operates as a technology vendor sitting on top of a licensed Microfinance Institution (MFI) partner who provides the float capital and regulatory cover. EarnEarly owns the employer relationships, the worker-facing app, the HR dashboard, and the disbursement ledger engine.

---

## The Problem

Ethiopian salaried workers run out of money before payday every month. They borrow from equb (rotating savings clubs), family, colleagues, or informal moneylenders at effective rates of 20–60% per cycle. Only 0.28% of Ethiopians have access to formal bank credit. Inflation is running at nearly 20% annually, compressing real take-home pay every month.

The demand for mid-month liquidity is massive and proven — the equb culture itself is evidence. EarnEarly formalizes and digitizes a behavior that already exists, making it cheaper, faster, and safer for workers.

---

## The Solution

Workers download the EarnEarly app. From day one of each pay cycle, they see a growing balance showing how much of their salary they have earned that day. The balance grows every day at a fixed daily rate. When they need money, they tap once. Money hits their Telebirr in under 2 minutes. On payday, the employer deducts the total advance plus the service fee automatically and sends it back to EarnEarly. The worker never interacts with a lender. The employer does one bank transfer per month. EarnEarly handles everything else.

---

## Target Market

**Phase 1 — Launch:** NGOs and international organizations in Addis Ababa

- 4,500+ registered NGOs/CSOs in Ethiopia
- 300–500 active mid-size NGOs with formal salaried staff
- Average NGO staff salaries: 11,000–75,000 birr/month
- International NGO staff (Save the Children avg: 74,739 birr/month)
- UN agency staff paid in USD ($1,540–$1,833+/month) — disbursed in birr equivalent

**Why NGOs first:**
- Formal payroll systems
- International donor funding — low insolvency risk
- HR directors understand staff welfare programs
- Fast decision cycles compared to government
- Staff are digitally literate
- Near-zero salary disruption risk

**Phase 2:** Commercial banks, telecoms, industrial park factories

---

## How Advances Work

EarnEarly advances against a worker's **protected net** — not gross salary, not stated net take-home. Protected net is calculated internally by EarnEarly:

```
Gross salary (from onboarding)
- Income tax   (Ethiopian tax brackets, calculated by EarnEarly)
- Pension (7%) (fixed formula, calculated by EarnEarly)
= Protected net  ← this is the advance base
```

This means EarnEarly advances against the most stable, predictable portion of a worker's earnings. Variable allowances and voluntary deductions (credit union, etc.) are excluded from the calculation — they sit below EarnEarly in the deduction priority order.

**Daily accrual:**
```
Daily rate = Protected net / 30
Day 1:  Worker can access 1 day's accrued earnings
Day 10: Worker can access 10 days' accrued earnings
Day 15: Worker hits 50% cap — balance stops growing
```

The cap ensures workers never access more than 50% of their protected net in a single cycle, regardless of what day they request.

---

## Business Model

### Revenue Streams

| Stream | Description | Amount |
|--------|-------------|--------|
| Standard access fee | Worker accesses accrued wages — fee charged once on payday on total accessed | 3.3% of total accessed that cycle |
| Employer subscription | Monthly SaaS fee per employer | 3,000 birr/month |
| Onboarding fee | One-time fee per employer at partnership | 5,000–10,000 birr |

**Note:** Instant access tier is planned for Phase 2 after 6 months of live repayment data. Not in Phase 1.

### Unit Economics (1 NGO, 100 employees, avg protected net ~13,000 birr)

At 89% advance rate, avg advance ~6,500 birr:
- Gross revenue: ~25,000 birr/month (transaction fees)
- Employer subscription: 3,000 birr/month
- MFI share (~27% of transaction fees): ~6,750 birr
- Telebirr fees (~1% of disbursements): ~5,785 birr
- Net to EarnEarly: ~15,465 birr/month per NGO

*Note: MFI revenue share is not yet negotiated. 27% is the working assumption. Actual split will be determined at partnership signing and will materially affect these projections.*

### Scale Target

| NGOs | Employees | Monthly Net (est.) |
|------|-----------|-------------------|
| 3    | 300       | ~46,395 birr      |
| 12   | 1,200     | ~185,580 birr     |

---

## Key Rules — Never Violate

- **Zero interest. Ever.** All charges are called service fees, never interest.
- **Never advance more than 50% of protected net** (gross minus income tax minus pension)
- **Minimum gross salary: ~15,000 birr** (giving a viable protected net floor)
- **Minimum employment: 6 months** before worker is eligible
- **One access session per pay cycle per worker** — multiple claims allowed, one fee at end of cycle on total
- **Repayment is always via employer payroll deduction** — never chased from the worker directly
- **EarnEarly deduction priority: first after income tax and pension**, before all other voluntary deductions
- **Never call it a loan** in any marketing, UI, or legal document
- **MFI brand must appear** on all financial screens: "Financial services provided by [MFI Name], licensed by the National Bank of Ethiopia"
- **Base salary only for advance calculation** — allowances and overtime excluded in Phase 1

---

## Deduction Priority Order

Ethiopian payroll waterfall EarnEarly operates in:

```
1. Income tax          (mandatory — government)
2. Pension (7%)        (mandatory — government)
3. EarnEarly repayment (first voluntary — contractually secured)
4. Credit union loans  (voluntary — below EarnEarly)
5. Other deductions    (voluntary — below EarnEarly)
```

This priority is secured via the employer partnership agreement and protects EarnEarly from most salary variation scenarios.

---

## Regulatory Strategy

EarnEarly operates as a **technology vendor**, not a financial institution. The MFI partner holds the NBE license and provides float capital. EarnEarly provides the technology layer.

**Long-term path:**
1. Year 1–2: Operate under MFI umbrella
2. Year 2–3: Apply for Payment System Operator license (NBE)
3. Year 3–5: Approach Telebirr for full infrastructure partnership
4. Year 5+: Consider MFI license (requires 75M birr paid-up capital) or acquisition by licensed institution

**What to never do to stay clean:**
- Never use the words: loan, borrow, credit, interest, repay, lend
- Always use: access, service fee, earned wages, salary deduction, early wage access
- Never advertise annualized rates — flat fee only
- Never present EarnEarly as a financial institution

---

## Current Status

- Pre-launch / Planning stage
- Founding team: 2 developers (IT background)
- Seeking: First MFI partner, first 3 NGO employers, grant funding (Tony Elumelu Foundation, USAID, Mastercard Foundation)

---

## Open Questions (Genuinely Unsettled)

1. **NBE formal legal opinion** — lawyer must write formal inquiry before scaling beyond 3 NGOs
2. **MFI exact revenue split** — 27% is the working assumption; actual terms not yet negotiated; MFI facility fee (estimated 1% of float monthly) is separate from revenue share and must be negotiated together
3. **Telebirr B2C disbursement API** — the public developer portal covers B2B collection and Mini App integration; B2C disbursement to individual wallets may require a separate agreement. Clarify at API application. Use MFI's existing Telebirr credentials as bridge during approval period.
4. **Ethiopian legal enforceability of director-signed Excel** — get lawyer opinion before onboarding employer #2, not just before scaling
5. **Africa's Talking SMS delivery rates** — verify actual delivery rates in Ethiopia before building SMS-dependent flows; evaluate Infobip as fallback
6. **Payment System Operator license** — capital requirements and timeline not yet researched

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Mobile app | React Native (Android + iOS) |
| HR & Director web dashboard | Next.js |
| Marketing website + waitlist | Next.js |
| Backend API | Laravel PHP |
| Database | PostgreSQL |
| Cloud hosting | DigitalOcean |
| SMS/OTP gateway | Africa's Talking |
| Primary disbursement | Telebirr API (MFI bridge until own approval) |
| Fallback disbursement | Bank transfer to worker's registered account |
| Queue system | Laravel Queues (Redis backend) |

---

## Documentation

Read all four documents before writing any code or making any product decisions:

- `README.md` — this file, project overview
- `docs/context.md` — full business context, market, model, partnerships, fraud prevention
- `docs/architecture.md` — technical architecture, all user flows, security layers, build order
- `docs/employer-policies.md` — all employer contract clauses, obligations, and operational policies

Every product decision in these documents has a reason rooted in the Ethiopian regulatory, cultural, and financial context. Do not change core flows without understanding why they exist.

**Priority build order:**
1. Marketing website + waitlist
2. Backend ledger and core API
3. HR web dashboard
4. React Native mobile app
5. Telebirr API integration + testing
6. Security audit, load testing, and UAT

**Contact:** [Add founder contact]
**Repository:** [Add GitHub link]
