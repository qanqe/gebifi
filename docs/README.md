# EarnEarly — Earned Wage Access Platform (Ethiopia)

## What This Is

EarnEarly is a B2B earned wage access (EWA) platform built specifically for Ethiopia. It allows formal salaried employees to access up to 50% of their net take-home salary before payday — not as a loan, but as early access to wages they have already earned. Repayment is automatic via employer payroll deduction. There is zero interest. Ever.

The platform operates as a technology vendor sitting on top of a licensed Microfinance Institution (MFI) partner who provides the float capital and regulatory cover. EarnEarly owns the employer relationships, the worker-facing app, the HR dashboard, and the disbursement ledger engine.

---

## The Problem

Ethiopian salaried workers run out of money before payday every month. They borrow from equb (rotating savings clubs), family, colleagues, or informal moneylenders at effective rates of 20–60% per cycle. Only 0.28% of Ethiopians have access to formal bank credit. Inflation is running at nearly 20% annually, compressing real take-home pay every month.

The demand for mid-month liquidity is massive and proven — the equb culture itself is evidence. EarnEarly formalizes and digitizes a behavior that already exists, making it cheaper, faster, and safer for workers.

---

## The Solution

Workers download the EarnEarly app. Each day, they see a growing balance showing how much of their salary they have earned so far that month. When they need money, they tap once. Money hits their Telebirr in under 2 minutes. On payday, the employer deducts the advance automatically from their salary and sends it back to EarnEarly. The worker never interacts with a lender. The employer does one bank transfer per month. EarnEarly handles everything else.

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

**Phase 2:** Commercial banks, telecoms, industrial park factories

---

## Business Model

### Revenue Streams

| Stream | Description | Amount |
|--------|-------------|--------|
| Standard access fee | Worker accesses earned wages at day 15 | 3.3% of advance amount |
| Instant access fee | Worker accesses on day 1 (premium) | 5% of advance amount |
| Employer subscription | Monthly SaaS fee per employer | 3,000 birr/month |

### Unit Economics (1 NGO, 100 employees, avg net take-home 15,000 birr)

At 89% advance rate, avg advance 7,500 birr:
- Gross revenue: ~28,680 birr/month
- MFI share (27%): ~6,933 birr
- Telebirr fees (1% of float): ~6,375 birr
- Net to EarnEarly: ~8,447 birr/month per NGO

### Scale Target

| NGOs | Employees | Monthly Gross | Monthly Net |
|------|-----------|--------------|-------------|
| 3 | 300 | ~86,040 birr | ~25,341 birr |
| 12 | 1,200 | ~322,653 birr | ~123,024 birr |

**Year 1 projection (launching with 1,200 employees):**
- Total annual gross: ~3,337,406 birr
- Total annual net: ~1,149,548 birr
- Monthly average net: ~95,796 birr

---

## Key Rules — Never Violate

- **Zero interest. Ever.** All charges are called service fees, never interest.
- **Never advance more than 50% of net take-home salary**
- **Minimum salary: 11,000 birr net take-home**
- **Minimum employment: 6 months** before worker is eligible
- **One advance per pay cycle per worker**
- **Repayment is always via employer payroll deduction** — never chased from the worker directly
- **Never call it a loan** in any marketing, UI, or legal document
- **MFI brand must appear** on all financial screens: "Financial services provided by [MFI Name], licensed by the National Bank of Ethiopia"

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

## Open Questions (Unsettled)

1. **NBE formal legal opinion** — lawyer needs to write formal inquiry before scaling beyond 3 NGOs
2. **MFI exact terms** — 27% share and dedicated account assumed, not yet negotiated
3. **Telebirr business API** — formal approval process timeline unknown
4. **Ethiopian legal enforceability** of director-signed Excel as binding data document
5. **Payment System Operator license** — capital requirements and timeline not yet researched
6. **ERPNext payroll digitization** — deferred to Phase 2, no timeline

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
| Disbursement | Telebirr API |
| Queue system | Laravel Queues |

---

## How to Contribute

This is an early stage project. Contributors must read `context.md` and `architecture.md` fully before writing any code. Every product decision has a reason rooted in the Ethiopian regulatory, cultural, and financial context. Do not change core flows without understanding why they exist.

**Priority build order:**
1. Marketing website + waitlist
2. Backend ledger and core API
3. HR web dashboard
4. React Native mobile app
5. Telebirr API integration + testing
6. Security audit and UAT

**Contact:** [Add founder contact]
**Repository:** [Add GitHub link]
