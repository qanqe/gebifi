# context.md — Business Model, Product, and Operations

This document covers the GebiFi business model, product design, eligibility rules, data architecture, and fraud prevention. Read this before touching anything.

For market data and GTM: see `market.md`
For financial model and float: see `financials.md`
For MFI, Telebirr, and regulatory: see `partnerships.md`
For unresolved decisions: see `open-questions.md`

---

## 1. The Problem in Depth

### Ethiopian Salaried Worker Reality

Ethiopian formal salaried workers — NGO staff, bank employees, factory workers, government employees — receive their salary once a month. Between paydays, many run out of money and resort to:

- **Equb** — rotating savings clubs where members pool salaries monthly and one person receives the lump sum. Trusted but illiquid and relationship-dependent.
- **Informal moneylenders** — effective rates of 20–60% per cycle. Expensive and exploitative.
- **Borrowing from family and colleagues** — socially costly and unreliable.
- **Credit unions at their workplace** — formal but slow, collateral-required, long approval cycles.

Only **0.28% of Ethiopians** have access to formal bank credit. Ethiopia has **nearly 20% annual inflation** as of 2025, compressing real purchasing power every month. Workers are squeezed harder every cycle.

The equb culture is direct behavioral evidence that workers need mid-month liquidity. They have already built informal systems to solve this problem. GebiFi formalizes and digitizes that behavior — making it cheaper, faster, and safer.

### Why Existing Solutions Fail

| Solution | Problem |
|----------|---------|
| Bank loans | Require collateral, long approval, most workers ineligible |
| MFI loans | Better but still slow, individual application, collateral often needed |
| Credit unions | Workplace-based but slow approval, limited amounts |
| Equb | Illiquid — you only get the lump sum once in the rotation |
| Informal lenders | 20–60% per cycle — predatory |
| Telebirr Tila | Credit score based, manual repayment, default risk exists |

GebiFi's model is different because:
- No credit score needed — employment and salary are the qualification
- Repayment is automatic via payroll deduction — worker cannot default
- Access is from day one of the cycle — money available when it is needed
- Fee is flat, transparent, and charged once per cycle on total accessed

---

## 2. The Product

### Core Concept

Earned Wage Access (EWA): Workers access a portion of salary they have **already earned** before the official payday. This is not a loan. It is early access to their own money. The system tracks daily accrual — every day the worker earns, their available balance grows.

### The Protected Net Calculation

GebiFi does not advance against stated net take-home. It advances against **protected net**, calculated internally from gross salary:

```
Gross salary (captured at onboarding)
- Income tax   (Ethiopian progressive tax brackets, GebiFi calculates)
- Pension (7%) (employee contribution, GebiFi calculates)
= Protected net
```

GebiFi calculates income tax and pension itself from the gross figure. HR never needs to enter these numbers. All voluntary deductions (credit union loans, employer advances, court garnishments) sit outside the protected net and below GebiFi in the deduction priority order.

**Why protected net and not stated net take-home:**
Stated net take-home changes month to month due to voluntary deductions that GebiFi cannot see in real time. Protected net is derived from gross salary which is stable and verifiable. By advancing against protected net only, GebiFi builds in a structural buffer against the voluntary deductions it cannot monitor.

### Daily Accrual Model

```
Daily rate = Protected net / 30

Day 1:  Worker can access 1 day of accrued earnings
Day 5:  Worker can access 5 days of accrued earnings
Day 10: Worker can access 10 days of accrued earnings
Day 15: Worker hits the 50% cap — balance stops growing
Day 15+: Cap remains at 50% of protected net regardless
```

The balance grows every day. Workers can claim at any point. Multiple claims in one cycle are allowed — the fee is calculated once at end of cycle on the total amount accessed, not per claim.

### Eligibility Rules

| Rule | Value | Reason |
|------|-------|--------|
| Minimum gross salary | ~15,000 birr/month | Ensures protected net is large enough to offer economically viable advances |
| Minimum employment duration | 6 months | Past probation, demonstrated stability, lower resignation risk |
| Maximum advance per cycle | 50% of protected net | Hard cap — worker must have enough remaining after repayment |
| Claims per cycle | Unlimited | Worker can access multiple times; one fee at end of cycle on total |
| Salary basis | Protected net (gross minus tax and pension) | Stable, GebiFi-calculable floor |
| Allowances and overtime | Excluded from Phase 1 | Base salary only — allowances vary and are excluded until Phase 2 |

### Fee Structure (Phase 1)

| Access Type | Fee | Timing | Cap |
|-------------|-----|--------|-----|
| Standard | 3.3% of total accessed that cycle | Charged once on payday | 50% of protected net |

**Instant access tier is deferred to Phase 2.** It will be introduced after 6 months of live repayment data confirms the model works. Adding it at launch increases complexity, raises the fraud surface, and complicates the MFI partner risk conversation.

**Critical language rules:**
- Always call it a **service fee** or **access fee**
- Never call it interest, APR, or rate
- Never express as annualized percentage — flat fee only
- The fee is charged on payday as part of the payroll deduction — never upfront

### Worker Balance States

The worker app shows three balance states at all times:

| State | Description | Display |
|-------|-------------|---------|
| Available | Accrued and not yet requested | "Available: X birr" — grows daily until cap |
| Pending | Requested, disbursement in progress | "Pending: X birr" — shown during processing |
| Received | Disbursed and confirmed this cycle | "Received: X birr" — confirmed by Telebirr webhook |

Remaining cap = 50% of protected net − received − pending

### The Growing Balance UI

The core UX mechanic. Worker opens the app and sees a growing number every day:

```
Day 1:   Available: 433 birr  (1 day accrued on 13,000 birr protected net)
Day 5:   Available: 2,167 birr
Day 10:  Available: 4,333 birr
Day 15:  Available: 6,500 birr  (50% cap reached — stops growing)
Day 16+: Available: 6,500 birr  (capped)
```

This is psychologically powerful — it feels like checking your own money, not applying for a loan. This framing is intentional and critical for both user experience and regulatory positioning. The worker is withdrawing earned wages. GebiFi never frames it any other way.

### Repayment Flow

Repayment never touches the worker's hands:
1. Worker accesses advance(s) during the month — one or multiple claims
2. Payday arrives
3. Employer deducts total accessed + 3.3% service fee from worker's salary
4. GebiFi deduction happens before all voluntary deductions (after tax and pension only)
5. Employer sends one bank transfer to GebiFi covering all employees who accessed
6. GebiFi backend automatically splits: MFI float restored + MFI fee + GebiFi fee
7. New cycle opens — balance resets to day 1 accrual

This payroll deduction mechanism, combined with deduction priority, makes default structurally near-impossible.

---

## 3. Market

### NGO Landscape in Ethiopia

- **4,500+ registered NGOs/CSOs** since ACSO reorganization in 2019 (2,455 new domestic + 214 foreign + 1,899 re-registered)
- **300–500 active mid-size NGOs** in Addis Ababa with 50–300 formal salaried employees — the realistic addressable market for Phase 1
- International NGOs: World Vision, IRC, FHI 360, Save the Children, Action Aid, One Acre Fund
- UN agencies: UNDP, UNICEF, WFP, UNHCR — staff paid in USD

### Salary Tiers at Ethiopian NGOs

| Tier | Role Examples | Monthly Salary | Advance Eligibility |
|------|--------------|----------------|---------------------|
| Tier 1 — Junior | Field officers, admin, drivers, data collectors | 11,000–18,000 birr | ~3,500–5,800 birr |
| Tier 2 — Mid | Program officers, accountants, HR, logistics | 18,000–35,000 birr | ~5,800–11,000 birr |
| Tier 3 — Senior | Program managers, finance managers, coordinators | 35,000–70,000 birr | ~11,000–22,000 birr |
| Tier 4 — Leadership | Country directors, deputies | 70,000–150,000+ birr | Rarely advances |
| UN/INGO USD staff | G-5 to G-6 and above | $1,540–$1,833+/month (246k–293k birr equiv.) | Very high eligibility |

*Advance eligibility shown as 50% of approximate protected net.*

### Staff Distribution in Typical 100-Employee NGO

| Tier | Count | Advance Rate | Advances/Month |
|------|-------|-------------|----------------|
| Tier 1 | 55 | 80% | 44 |
| Tier 2 | 30 | 70% | 21 |
| Tier 3 | 12 | 50% | 6 |
| Tier 4 | 3 | 0% | 0 |
| **Total** | **100** | — | **71–89** |

### Competitive Landscape

| Competitor | Model | Weakness vs GebiFi |
|------------|-------|----------------------|
| Telebirr Tila | AI credit scoring, manual repayment | Default risk, not payroll-deduction based |
| MFI loans | Individual application, collateral | Slow, requires credit history |
| Equb | Rotating savings | Illiquid, not instant |
| Local credit unions | Workplace based | Slow approval, limited amounts |
| No direct EWA competitor exists in Ethiopia yet | — | First mover advantage |

---

## 4. Partnership Model

### MFI Partner (Capital Provider)

GebiFi partners with a licensed Ethiopian MFI to provide float capital and regulatory cover. GebiFi is a technology vendor — the MFI is the financial product provider.

**What MFI provides:**
- NBE microfinance license
- Float capital deposited into dedicated account
- Regulatory cover for disbursement activity
- Telebirr B2C disbursement access (critical bridge during GebiFi's own Telebirr API approval period)

**What GebiFi provides:**
- Technology platform (app, dashboard, backend)
- Employer relationships and contracts
- Payroll deduction mechanism
- Fraud prevention and verification
- Worker onboarding and support

**Revenue split (working assumption — not yet negotiated):**
- MFI: ~27% of transaction fee revenue
- GebiFi: ~73% of transaction fee revenue
- Employer subscription and onboarding fees: 100% to GebiFi
- MFI facility fee: ~1% per month on total float facility — this is a separate fixed cost, not part of the revenue share; negotiate both together

**Float account architecture:**
- MFI opens dedicated account — one time
- GebiFi backend has controlled read/write access via ledger
- Worker requests reduce balance automatically via ledger
- Employer repayments restore balance automatically
- MFI never needs to top up unless GebiFi scales beyond initial facility
- MFI has read-only visibility into all transactions in real time — aggregate only, never individual worker data

**Key contractual protections:**
- Employer relationships belong to GebiFi — MFI cannot approach employers directly
- No exclusivity — GebiFi can partner with multiple MFIs
- 90-day notice period for either party to exit
- MFI fee calculated only on transaction fees — not on subscription or onboarding revenue
- MFI Telebirr access cannot be restricted independently of the full 90-day exit notice

**MFIs to target:**
- Buusaa Gonofaa — more innovative, open to partnerships
- AVFS — smaller, more flexible
- Dynamic MFI — active in Addis
- Avoid large MFIs (ACSI now Tsedey Bank) — too bureaucratic for startup partnership

**MFI contingency:** GebiFi has no existing MFI relationships. The protection is operational, not relational — maintain clean repayment data from day one in a format that can be immediately presented to a new MFI. With documented repayment data, a replacement MFI can be onboarded cold within the 90-day exit window.

### Telebirr API Strategy

Telebirr is the primary disbursement channel (57M+ users, workers already have it). The Telebirr business API uses a webhook/callback architecture — disbursement results are pushed to GebiFi's server automatically, not via polling or manual process.

**Application:** Apply for GebiFi's own Telebirr business API account in the same week as company registration. Do not wait. The developer portal (developerportal.ethiotelebirr.et) has a sandbox for testing while approval is pending.

**Bridge during approval period:** Use the MFI partner's existing Telebirr business credentials for disbursement. Add this explicitly to the MFI contract. This means GebiFi can go live without waiting for its own Telebirr approval.

**Fallback if MFI also lacks Telebirr B2C access:** Bank transfer to worker's registered bank account. Slower but functional. Collect both Telebirr number AND bank account number at worker onboarding for this reason.

**Known Telebirr disbursement failure reasons:**
- Wallet daily/transaction limit exceeded
- Worker's account blocked by SIM provider
- System timeout during peak hours
- Phone number not registered for Telebirr
- Worker KYC tier limit (unverified accounts have lower limits)
- Order timeout (transaction expires if unprocessed for too long)
- Duplicate transaction ID (retry logic must generate new ID each attempt)

### Employer Partner (NGO)

Full employer obligations and contract clauses are documented in `employer-policies.md`. Summary:

**What employer agrees to:**
- Share employee gross salary and full deduction data via signed Excel at onboarding
- Deduct GebiFi advances first after income tax and pension
- Send one bank transfer to GebiFi within 2 days of payday
- Notify GebiFi within 24 hours of any termination, resignation, or suspension
- Notify GebiFi within 24 hours of any salary change (up or down)
- Never give direct salary advances to GebiFi workers without notifying GebiFi
- Give 60 days notice to exit

**What GebiFi commits to:**
- Never advance more than 50% of protected net
- Keep all employee data confidential
- Handle all employee queries directly — never burden HR
- Generate deduction report automatically on payday
- Provide read-only HR dashboard with full deduction management
- Provide director-level aggregate analytics dashboard
- Send monthly statements

**Employer onboarding process:**
1. Meeting with HR director and Country Director/CFO together
2. Demo of app and HR dashboard
3. Sign partnership agreement (includes all clauses in employer-policies.md)
4. Sign data processing agreement
5. Director signs and stamps Excel employee template (gross salaries + full deduction schedule)
6. HR submits signed Excel to GebiFi
7. GebiFi imports data into backend — calculates protected net for each worker
8. GebiFi creates HR login and Director login — handed over in meeting
9. Company-wide SMS sent to all eligible employees
10. Employees self-onboard via app

**Employer verification (preventing HR fraud):**
- TIN cross-checked against Ethiopian Revenue and Customs Authority
- Work email domain must match organization name
- Authorization letter signed by Country Director/CFO (not HR)
- GebiFi independently calls official organization phone to verify
- Director and HR accounts created separately — Director has independent visibility

### Telebirr (Long-term Partner Target)

Telebirr is the preferred long-term infrastructure partner — not an MFI.

**GebiFi's pitch to Telebirr:**
> "Tila uses AI credit scoring with manual repayment — default risk exists. Our model uses employer payroll deduction — default is structurally impossible. We bring the employer channel and repayment guarantee you don't have. You bring infrastructure and float. Together we build the safest salary advance product in Ethiopia."

**Timeline:** Approach Telebirr after 12 months of live operation with clean repayment data. Not before. Need a full year of performance evidence to make the pitch credible.

---

## 5. Data and Verification Architecture

### Employee Data Source

**Primary source:** Employer payroll system (Excel export on partnership day)

**What is collected at onboarding:**
- Full name
- Staff ID
- Gross salary (not net — GebiFi calculates protected net internally)
- Employment start date
- Payday date
- Full deduction schedule (see below)

**What is NOT collected from employer:**
- Net take-home salary (no longer the primary figure — derived from gross)
- Telebirr number (employee provides this themselves at self-onboarding)
- National ID (employee provides this themselves)

**Why gross salary and not net take-home:**
Net take-home changes month to month due to voluntary deductions GebiFi cannot monitor. Gross salary is stable and allows GebiFi to calculate its own floor (protected net) using the predictable mandatory deductions (income tax and pension). This gives GebiFi a stable, internally verifiable advance base that does not depend on the accuracy of any single month's net pay figure.

### The Deduction Schedule

At onboarding, the employer provides a full deduction schedule for each employee. This is captured in the HR portal's deductions section and pre-loaded from the onboarding Excel. All deductions are classified as Above or Below GebiFi:

**Above GebiFi (employer declares these; income tax and pension are auto-calculated):**
| Deduction Type | Notes |
|---------------|-------|
| Income tax | Auto-calculated by GebiFi from gross — HR does not enter |
| Pension (7%) | Auto-calculated by GebiFi from gross — HR does not enter |
| Court-ordered garnishments | HR enters amount; system auto-classifies as Above |

**Below GebiFi (employer declares these):**
| Deduction Type | Notes |
|---------------|-------|
| Credit union loans | HR enters amount and recurring flag |
| Employer salary advances | HR enters if any exist; prohibited for new ones without notification |
| Other voluntary deductions | HR enters with free-text description |

**Protected net calculation (GebiFi internal, never touches above-GebiFi deductions for floor):**
```
Gross - income tax - pension = protected net
Advance cap = 50% of protected net
```

The below-GebiFi deductions are tracked for worker welfare visibility and fraud detection but do not reduce the advance cap. They sit below GebiFi in the payroll waterfall — GebiFi gets paid before they do.

### The Signed Excel Template

On partnership day, HR fills GebiFi's standard Excel template:

| Column | Contents |
|--------|----------|
| Full Name | Employee legal name |
| Staff ID | Organization's internal ID |
| Department | For HR dashboard filtering |
| Job Title | For salary plausibility check |
| Gross Salary | Monthly gross — not net |
| Employment Start Date | For 6-month threshold calculation |
| Payday Date | Fixed date each month |
| Court Garnishments | Amount if any, monthly |
| Credit Union Loans | Amount if any, monthly |
| Employer Advances | Amount if any |
| Other Deductions | Amount and description |

**Verification process:**
1. HR fills template in meeting or brings pre-filled
2. Director reviews all figures
3. Printed and signed by Director + HR + GebiFi representative
4. Stamped with official organization stamp
5. Scanned and uploaded to GebiFi partnership file
6. Physical copy kept by GebiFi
7. Any future salary changes require director approval via the director portal — not a new Excel

**Ongoing updates — via portal, not Excel:**
- All salary changes and deduction updates are submitted through the HR portal
- Every change goes through director approval before taking effect
- The signed Excel is the onboarding baseline; the portal is the living version

### Employee Self-Onboarding Verification

Worker signs up independently — HR is not involved:

1. Worker downloads app or visits web portal
2. Enters Staff ID + full name
3. System cross-checks against payroll DB:
   - Staff ID exists? ✅
   - Name matches? ✅
   - Employment 6+ months? ✅
   - Status active? ✅
   - No existing account? ✅
4. OTP sent to Telebirr number entered by worker
5. Worker verifies OTP — confirms they physically hold that SIM
6. Worker sets 6-digit PIN (forced — cannot skip)
7. Worker enables biometric (optional but encouraged)
8. Worker enters bank account number (fallback disbursement channel)
9. Device fingerprint captured and stored permanently
10. Account locked to that device

**What HR does during employee onboarding:** Nothing. Zero.

### Device and Account Security

**Telebirr number change (self-serve automated):**
- Worker goes to Settings → Update Telebirr Number
- Re-enters PIN
- Enters new Telebirr number
- OTP sent to NEW number — worker enters OTP in app
- Number updated immediately
- SMS sent to both old and new number notifying of the change
- No hold period — if the worker has the new SIM they are the legitimate owner

**Device change (self-serve automated):**
- Worker installs app on new device
- Enters Staff ID + registered Telebirr number
- System detects new device fingerprint
- OTP sent to registered Telebirr number
- Worker enters OTP + current PIN
- New device fingerprint registered; old device deauthorized immediately
- SMS confirmation sent to Telebirr number

**Uninstall and reinstall:**
- Treated as a new device regardless of same hardware
- App token is stored in secure storage; uninstall deletes it
- Worker goes through OTP + PIN flow on reinstall
- This is intentional — if a stolen phone is wiped and reinstalled, the OTP to the registered SIM catches it

**HR and Director login:**
- Created by GebiFi manually on partnership day
- Handed over as printed card with username and temporary PIN
- First login forces immediate PIN change — cannot skip
- Every login after: username + password only — OTP only if new device detected
- New device: access blocked — must call GebiFi to reset (only scenario requiring a call)
- HR cannot access Director credentials; Director cannot access HR credentials — created separately

---

## 6. Fraud Prevention

### HR Ghost Employee Fraud

HR's most likely fraud vector. Nine layers of prevention:

| Layer | What it stops |
|-------|--------------|
| Payroll DB cross-check at signup | Person not in payroll cannot activate |
| Staff ID + name match | Wrong identity rejected immediately |
| OTP to worker's own Telebirr | HR cannot intercept — worker owns the SIM |
| 6-month employment threshold | Newly added ghosts cannot immediately advance |
| Director authorization letter with employee count | HR cannot silently add employees beyond what director approved |
| Independent SMS to every employee at onboarding | "You've been registered — reply STOP if unexpected" |
| Quarterly payroll cross-check | Ghosts not on payroll caught within 3 months |
| Advance cap per employer (30% of total payroll) | Limits maximum damage even if fraud occurs |
| GebiFi independently calls official organization number | Verifies HR identity before activating any account |

**Residual risk:** HR colluding with Director. Both criminally liable. Advance cap limits damage. Quarterly reconciliation catches within 3 months. Signed documents are police evidence.

### Salary Increment Fraud

HR inflating a worker's gross salary to unlock a higher advance cap. Three layers of prevention:

| Layer | What it catches |
|-------|----------------|
| Director portal approval for all salary changes | HR cannot change any salary without director signing off in their own portal login |
| Auto-flag increment > 25% of current salary | Flagged for founder review, not just admin |
| HR cannot change their own salary | Any change to an HR staff member's record must come from director login — hard block |
| Increment submitted within 5 days of cycle end | Timing flag — reviewed before taking effect |
| Bulk increments (multiple same day) | Flagged automatically for manual review |

All salary change approvals are logged with timestamp and approver. Monthly audit report automatically sent to founders showing all approved changes.

### Termination Mid-Cycle with Active Advance

When HR marks an employee as terminated in the portal while they have an active advance:

```
HR marks employee terminated
        ↓
System checks: active advance this cycle?
        ↓
YES → System shows HR:
  "This employee has an active advance of X birr.
   It will be flagged for final settlement deduction."
HR confirms
        ↓
Worker app access frozen immediately (read-only)
Advance status → "Final Settlement Pending"
GebiFi admin notified
Director portal shows flag on that employee
        ↓
HR dashboard shows terminated employee separately:
  "Final Settlement Due — X birr"
        ↓
Employer processes final salary — GebiFi deduction
taken first after tax and pension from final settlement
        ↓
Employer remits within 5 days of termination date
        ↓
Ledger clears — account permanently closed
```

If no transfer arrives within 5 days: GebiFi admin follows up directly. This is a clear contractual breach — the only scenario where active follow-up is justified.

**Employer notification requirement:** Employer must notify GebiFi within 24 hours of any termination. Without this notification, GebiFi discovers it when the payday transfer is short. The contract requires this; breach is grounds for immediate suspension of the employer's account.

### Employer Insolvency Risk

- Target NGOs only at launch — donor-funded, near-zero insolvency risk
- Employer vetting before onboarding — minimum operating history, funding source verified
- Advance cap per employer — total float deployed cannot exceed 30% of monthly payroll
- 60-day exit notice in contract — enough time to recover outstanding advances before employer leaves

### Employee Resignation Risk

- Final salary clause in employer contract: advance deducted from final settlement before any payment to resigned employee
- Worker terms clearly state advance deducted from final salary if employment ends
- Termination notification requirement gives GebiFi advance warning
- Small residual loss priced into fee structure and reserve fund

### Salary Variation Risk

GebiFi has limited visibility into monthly salary changes. Mitigations:

- **Protected net calculation** — advancing against gross minus mandatory deductions, not stated net, provides a stable floor
- **Deduction priority** — GebiFi deducts before voluntary deductions, so salary must drop severely (below protected net) before a shortfall occurs
- **HR deduction section** — mid-cycle salary events reported via portal; director approves all changes; GebiFi adjusts cap for next cycle
- **Reserve fund** — 5% of GebiFi's monthly net revenue set aside each month into a separate account to absorb the rare shortfall that slips through all other layers
- **Shortfall carry rule** — if actual payroll is short, employer deducts what is available, remainder carries to next cycle automatically; worker's advance access frozen until gap is cleared

### Salary Delay Risk

- System automatically learns each employer's real payday pattern from historical data
- After 2–3 months, system adjusts float return expectation per employer automatically
- 20% float buffer always held in reserve — never fully deploy entire facility
- No late fee charges at startup stage — float buffer absorbs delays

---

## 7. Financial Model

### Float Account Structure

```
MFI deposits float facility once (e.g., 2,200,000 birr)
        ↓
GebiFi backend has controlled access via ledger
        ↓
Worker advances reduce ledger balance
        ↓
Employer repayments restore ledger balance
        ↓
Backend automatically splits repayment:
  - Float restored to MFI account
  - MFI ~27% fee sent to MFI
  - GebiFi ~73% fee retained
  - 5% of GebiFi's portion moved to reserve fund
        ↓
Cycle repeats monthly — float never leaves permanently
```

**MFI facility fee:** ~1% per month on total float facility (22,000 birr/month on 2.2M birr facility) — this is a fixed cost separate from the ~27% transaction share. Negotiate both together.

### Reserve Fund

5% of GebiFi's net monthly fee revenue is moved to a dedicated reserve account every cycle. This is internal self-insurance against shortfalls. It is not visible to MFI or employers. At 1,200 employees it builds to approximately 28,500 birr over 6 months — a meaningful buffer for the rare shortfall case.

### Year 1 Monthly Projections (1,200 employees, launched from month 1)

| Month | Advance Rate | Net Profit (est.) |
|-------|-------------|-------------------|
| Jan | 55% | ~56,300 birr |
| Feb | 68% | ~79,700 birr |
| Mar | 75% | ~89,400 birr |
| Apr | 85% (Easter) | ~106,600 birr |
| May | 72% | ~82,600 birr |
| Jun | 78% | ~93,300 birr |
| Jul | 85% (New Year prep) | ~106,600 birr |
| Aug | 89% (Enkutatash) | ~123,024 birr |
| Sep | 73% | ~83,100 birr |
| Oct | 80% | ~97,900 birr |
| Nov | 86% | ~108,200 birr |
| Dec | 89% (Christmas) | ~123,024 birr |
| **Annual** | — | **~1,149,548 birr** |

Ethiopian holidays drive advance rate peaks — Easter, Enkutatash (New Year), Christmas are your highest revenue months. Plan float accordingly.

*Note: These projections are based on the working assumption of ~27% MFI revenue share. Actual projections must be recalculated once MFI terms are negotiated.*

### Cost Structure

| Cost | Monthly Amount |
|------|---------------|
| MFI facility fee (1% of float) | ~22,000 birr |
| MFI ~27% transaction share | Variable |
| Telebirr disbursement fee (~1%) | Variable (largest variable cost) |
| Africa's Talking SMS | ~1,800 birr |
| DigitalOcean hosting | ~8,000 birr |
| Founder salaries | ~30,000 birr combined |
| Misc/legal/support | ~5,000 birr |
| Reserve fund (5% of net) | ~4,750 birr/month at scale |

### Funding Path

1. **Tony Elumelu Foundation** — $5,000 USD grant, no equity, annual application cycle
2. **Seedstars Ethiopia** — startup competition, cash prize
3. **USAID/Mastercard Foundation** — financial inclusion mandate, Ethiopia priority country
4. **GIZ** — very active in Ethiopia, funds fintech infrastructure
5. **MFI partnership** — provides float capital without equity dilution

---

## 8. Regulatory and Legal

### NBE Position

GebiFi has not yet obtained a formal NBE ruling on whether EWA requires a microfinance license.

**Current strategy:** Operate under MFI partner's license as a technology vendor. MFI is the regulated entity. GebiFi is the technology service provider.

**What makes this defensible:**
- GebiFi never holds float — MFI account holds it
- GebiFi never disburses directly — Telebirr disburses under MFI instruction
- GebiFi charges technology service fees — not financial product fees
- All financial product branding is under MFI name
- Every financial screen shows: "Financial services provided by [MFI Name], licensed by the National Bank of Ethiopia"

**MFI license requirements (if ever pursued):**
- Minimum paid-up capital: 75 million birr (increased from 10M in January 2023)
- This is a Year 7–10 target at earliest, if ever
- More realistic: Payment System Operator license (lower capital requirement) in Year 3–4

**Forbidden language (anywhere in app, website, contracts, marketing):**
- Loan, borrow, credit, interest, repay, lend, interest-free, advance against salary

**Required language:**
- Access, service fee, earned wages, salary deduction, early wage access, your money

### Data Privacy

Ethiopian Computer Crime Proclamation and emerging data protection laws apply.

- Salary data encrypted at rest (AES-256)
- All transmission over HTTPS only
- Worker data never shared with MFI at individual level — aggregate only
- HR data never visible to other employers
- Worker data never visible to colleagues
- Privacy policy must state exactly what is collected and why
- Explicit worker consent required at onboarding
- GebiFi never collects: location, contacts, call logs, photos beyond ID upload

### Key Contracts Needed

1. **MFI Partnership Agreement** — technology vendor relationship, float facility, revenue split, no exclusivity, 90-day exit notice, employer relationships belong to GebiFi, MFI Telebirr access terms
2. **Employer Partnership Agreement** — all clauses documented in employer-policies.md
3. **Employee Terms of Service** — fee disclosure, salary deduction consent, one device policy, final salary clause, daily accrual explanation
4. **Data Processing Agreement** — with each employer, covering employee data handling and the deduction schedule data
5. **Authorization Letter Template** — director signs at onboarding, specifies employee count and gross salary authorization

All contracts must be reviewed by an Ethiopian lawyer before launch — specifically for lending language, enforceability of signed Excel as a binding data document, deduction priority enforceability, and data privacy compliance.

---

## 9. Go-to-Market Strategy

### Pre-Launch Waitlist Campaign

**Goal:** Collect employee signups organized by employer name — use as sales lever with HR directors.

**Tactic:** Run targeted Facebook ads by employer name. When 50–100 employees from one NGO join the waitlist, approach that NGO's HR director:
> "87 of your employees have already registered waiting for you to approve this."

**Waitlist form captures:**
- Employee name
- Employer name
- Telebirr number
- Salary range

**Campaign channels:**
- Facebook (target by employer) — 20,000–30,000 birr/month
- Telegram — free, strong in Ethiopia
- LinkedIn — HR directors and NGO managers
- Word of mouth seeding — personal network at NGOs

### First Employer Acquisition

Do not cold-call. Use waitlist data to make warm outreach. Emphasize zero ongoing workload for HR — the product handles everything, HR just needs to do the one-time onboarding Excel.

In the meeting:
- Demo the app live showing the growing balance UI
- Show the HR dashboard and deduction report auto-generation
- Get director and HR in the same room
- Leave with signed partnership agreement or next meeting scheduled

### Employee Activation (Post-Partnership)

HR sends one company-wide announcement (GebiFi provides template).
GebiFi sends direct SMS to every eligible employee from payroll data.
Word of mouth takes over after first successful disbursements.

**Critical:** First disbursement must be flawless. Under 2 minutes. No errors. That moment is the entire marketing strategy.

---

## 10. Phase 2 Plans (Not Yet Scheduled)

- **Instant access tier** — 5% fee, available from day 1, lower cap; introduce after 6 months of live repayment data
- **Employer guarantee clause** — require employers to cover shortfall gaps; possible once GebiFi has revenue track record and negotiating leverage
- **ERPNext payroll digitization** — white-label ERPNext configured for Ethiopian tax/pension; embed advance deduction as payroll component
- **iOS optimization** — React Native covers both at launch; dedicated iOS optimization in Phase 2
- **Telebirr full partnership** — replace MFI partner with Telebirr infrastructure after 12 months of live data
- **Factory and industrial park expansion** — Hawassa Industrial Park (25,000+ workers)
- **Bank employee expansion** — CBE (34,879 employees), Dashen, Awash
- **Multi-MFI architecture** — multiple MFI partners for float capacity scaling
- **Own float** — gradually deploy profit as own float, reduce MFI dependency
- **Director analytics expansion** — staff retention correlation, financial wellness scoring (deferred from MVP)
- **Allowances and overtime in advance calculation** — Phase 1 uses base salary only; Phase 2 evaluates inclusion
- **Monthly net confirmation** — optional employer monthly confirmation of current net salaries for higher-accuracy advance caps
