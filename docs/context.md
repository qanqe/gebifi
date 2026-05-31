# context.md — Full Business Context

This document contains everything an AI assistant or contributor needs to understand the EarnEarly business model, market, regulations, partnerships, and product decisions. Read this before touching anything.

---

## 1. The Problem in Depth

### Ethiopian Salaried Worker Reality

Ethiopian formal salaried workers — NGO staff, bank employees, factory workers, government employees — receive their salary once a month. Between paydays, many run out of money and resort to:

- **Equb** — rotating savings clubs where members pool salaries monthly and one person receives the lump sum. Trusted but illiquid and relationship-dependent.
- **Informal moneylenders** — effective rates of 20–60% per cycle. Expensive and exploitative.
- **Borrowing from family and colleagues** — socially costly and unreliable.
- **Credit unions at their workplace** — formal but slow, collateral-required, long approval cycles.

Only **0.28% of Ethiopians** have access to formal bank credit. Ethiopia has **nearly 20% annual inflation** as of 2025, compressing real purchasing power every month. Workers are squeezed harder every cycle.

The equb culture is direct behavioral evidence that workers need mid-month liquidity. They have already built informal systems to solve this problem. EarnEarly formalizes and digitizes that behavior — making it cheaper, faster, and safer.

### Why Existing Solutions Fail

| Solution | Problem |
|----------|---------|
| Bank loans | Require collateral, long approval, most workers ineligible |
| MFI loans | Better but still slow, individual application, collateral often needed |
| Credit unions | Workplace-based but slow approval, limited amounts |
| Equb | Illiquid — you only get the lump sum once in the rotation |
| Informal lenders | 20–60% per cycle — predatory |
| Telebirr Tila | Credit score based, manual repayment, default risk exists |

EarnEarly's model is different because:
- No credit score needed — employment and salary are the qualification
- Repayment is automatic via payroll deduction — worker cannot default
- Access is instant — 2 minutes from request to Telebirr
- Fee is flat and transparent — no compound interest

---

## 2. The Product

### Core Concept

Earned Wage Access (EWA): Workers access a portion of salary they have **already earned** before the official payday. This is not a loan. It is early access to their own money.

### Eligibility Rules

| Rule | Value | Reason |
|------|-------|--------|
| Minimum net take-home salary | 11,000 birr/month | Below this, advance amounts are too small to be economically viable |
| Minimum employment duration | 6 months | Past probation period, demonstrated employment stability, lower resignation risk |
| Maximum advance per cycle | 50% of net take-home salary | Worker must have enough remaining salary to live on after repayment deduction |
| Advances per cycle | 1 only | Prevents dependency stacking |
| Salary basis | Net take-home only | Not gross — net accounts for tax, pension, existing deductions |

### Fee Structure

| Access Type | Fee | When Available | Cap |
|-------------|-----|---------------|-----|
| Standard | 3.3% of advance amount | From day 5 of pay cycle | 50% of net take-home |
| Instant | 5% of advance amount | From day 1 of pay cycle | 40% of monthly salary |

**Critical language rules:**
- Always call it a **service fee** or **access fee**
- Never call it interest, APR, or rate
- Never express as annualized percentage — flat fee only

### The Countdown UI

The core UX mechanic. Worker opens the app and sees a growing number:

```
Day 1:  Available to access — 367 birr (standard) / 4,400 birr (instant)
Day 7:  Available to access — 2,567 birr
Day 15: Available to access — 5,500 birr (full standard eligibility)
```

The number grows daily as the worker earns more. This is psychologically powerful — it feels like checking your own money, not applying for a loan. This framing is intentional and important for both user experience and regulatory positioning.

### Repayment Flow

Repayment never touches the worker's hands:
1. Worker takes advance mid-month
2. Payday arrives
3. Employer deducts advance + fee from worker's salary automatically
4. Employer sends one bank transfer to EarnEarly (covering all employees who advanced)
5. EarnEarly backend automatically splits: MFI float restored + MFI fee + EarnEarly fee
6. New cycle opens

This payroll deduction mechanism is the core risk mitigation. Default is structurally near-impossible.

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
| Tier 1 — Junior | Field officers, admin, drivers, data collectors | 11,000–18,000 birr | 5,500–9,000 birr |
| Tier 2 — Mid | Program officers, accountants, HR, logistics | 18,000–35,000 birr | 9,000–17,500 birr |
| Tier 3 — Senior | Program managers, finance managers, coordinators | 35,000–70,000 birr | 17,500–35,000 birr |
| Tier 4 — Leadership | Country directors, deputies | 70,000–150,000+ birr | Rarely advances |
| UN/INGO USD staff | G-5 to G-6 and above | $1,540–$1,833+/month (246k–293k birr equiv.) | Very high eligibility |

### Staff Distribution in Typical 100-Employee NGO

| Tier | Count | Advance Rate | Advances/Month |
|------|-------|-------------|----------------|
| Tier 1 | 55 | 80% | 44 |
| Tier 2 | 30 | 70% | 21 |
| Tier 3 | 12 | 50% | 6 |
| Tier 4 | 3 | 0% | 0 |
| **Total** | **100** | — | **71–89** |

### Competitive Landscape

| Competitor | Model | Weakness vs EarnEarly |
|------------|-------|----------------------|
| Telebirr Tila | AI credit scoring, manual repayment | Default risk, not payroll-deduction based |
| MFI loans | Individual application, collateral | Slow, requires credit history |
| Equb | Rotating savings | Illiquid, not instant |
| Local credit unions | Workplace based | Slow approval, limited amounts |
| No direct EWA competitor exists in Ethiopia yet | — | First mover advantage |

---

## 4. Partnership Model

### MFI Partner (Capital Provider)

EarnEarly partners with a licensed Ethiopian MFI to provide float capital and regulatory cover. EarnEarly is a technology vendor — the MFI is the financial product provider.

**What MFI provides:**
- NBE microfinance license
- Float capital deposited into dedicated account
- Regulatory cover for disbursement activity

**What EarnEarly provides:**
- Technology platform (app, dashboard, backend)
- Employer relationships and contracts
- Payroll deduction mechanism
- Fraud prevention and verification
- Worker onboarding and support

**Revenue split:**
- MFI: 27% of transaction fee revenue
- EarnEarly: 73% of transaction fee revenue
- Employer subscription: 100% to EarnEarly

**Float account architecture:**
- MFI opens dedicated account — one time
- EarnEarly backend has controlled read/write access
- Worker requests reduce balance automatically via ledger
- Employer repayments restore balance automatically
- MFI never needs to top up unless EarnEarly scales beyond initial facility
- MFI has read-only visibility into all transactions in real time

**Key contractual protections:**
- Employer relationships belong to EarnEarly — MFI cannot approach employers directly
- No exclusivity — EarnEarly can partner with multiple MFIs
- 90-day notice period for either party to exit
- MFI fee calculated only on transaction fees — not on subscription revenue

**MFIs to target:**
- Buusaa Gonofaa — more innovative, open to partnerships
- AVFS — smaller, more flexible
- Dynamic MFI — active in Addis
- Avoid large MFIs (ACSI now Tsedey Bank) — too bureaucratic for startup partnership

### Employer Partner (NGO)

**What employer agrees to:**
- Share employee list via signed Excel template (director signed and stamped)
- Notify all staff of the platform at launch
- Deduct advances from salary on payday
- Send one bank transfer to EarnEarly within 2 days of payday
- Notify EarnEarly immediately of any resignations
- Provide updated employee net take-home data when it changes
- Give 60 days notice to exit

**What EarnEarly commits to:**
- Never advance more than 50% of net take-home
- Keep all employee data confidential
- Handle all employee queries directly — never burden HR
- Generate deduction report automatically on payday
- Provide read-only HR dashboard
- Provide director-level aggregate analytics dashboard
- Send monthly statements

**Employer onboarding process:**
1. Meeting with HR director and Country Director/CFO together
2. Demo of app and HR dashboard
3. Sign partnership agreement
4. Sign data processing agreement
5. Director signs and stamps Excel employee template
6. HR submits signed Excel to EarnEarly
7. EarnEarly imports data into backend
8. EarnEarly creates HR login and Director login — handed over in meeting
9. Company-wide SMS sent to all eligible employees
10. Employees self-onboard via app

**Employer verification (preventing HR fraud):**
- TIN cross-checked against Ethiopian Revenue and Customs Authority
- Work email domain must match organization name
- Authorization letter signed by Country Director/CFO (not HR)
- EarnEarly independently calls official organization phone to verify
- Director and HR accounts created separately — Director has independent visibility

### Telebirr (Long-term Partner Target)

Telebirr is the preferred long-term infrastructure partner — not an MFI.

**Why Telebirr:**
- 57.59 million users — national distribution
- Already disburses via Telebirr — our primary channel anyway
- Already does salary loans (Tila product with Awash Bank) — understands the market
- Government-owned — NBE will never shut them down
- Mastercard partnership — international credibility
- Payment system operator license already held

**EarnEarly's pitch to Telebirr:**
> "Tila uses AI credit scoring with manual repayment — default risk exists. Our model uses employer payroll deduction — default is structurally impossible. We bring the employer channel and repayment guarantee you don't have. You bring infrastructure and float. Together we build the safest salary advance product in Ethiopia."

**Timeline:** Approach Telebirr after 3 months of live operation with clean repayment data. Not before.

---

## 5. Data and Verification Architecture

### Employee Data Source

**Primary source:** Employer payroll system (Excel export or direct system pull)

**What is collected:**
- Full name
- Staff ID
- Net take-home salary (not gross — net only)
- Employment start date
- Payday date

**What is NOT collected from employer:**
- Telebirr number (employee provides this themselves)
- National ID (employee provides this themselves)
- Individual deduction breakdown (not needed — net take-home figure is sufficient)

**Why net take-home not gross:**
Gross salary includes allowances that vary month to month. Net take-home is the actual amount the worker receives after all deductions (tax, pension, loans, credit union). Advancing against net take-home protects the worker from being left with nothing after repayment deduction.

### The Signed Excel Template

On partnership day, HR fills EarnEarly's standard Excel template:

| Column | Contents |
|--------|----------|
| Full Name | Employee legal name |
| Staff ID | Organization's internal ID |
| Department | For HR dashboard filtering |
| Job Title | For salary plausibility check |
| Net Take-Home Salary | Monthly net — what they actually receive |
| Employment Start Date | For 6-month threshold calculation |
| Payday Date | Fixed date each month |

**Verification process:**
1. HR fills template in meeting or brings pre-filled
2. Director reviews all figures
3. Printed and signed by Director + HR + EarnEarly representative
4. Stamped with official organization stamp
5. Scanned and uploaded to EarnEarly partnership file
6. Physical copy kept by EarnEarly
7. Any future changes require new signed document — not phone calls or emails

**Monthly refresh:**
- HR sends updated rows only (changed employees) — not full list
- Every update requires director signature
- EarnEarly updates only those specific records

### Employee Self-Onboarding Verification

Worker signs up independently — HR is not involved:

1. Worker downloads app or visits web portal
2. Enters Staff ID + full name
3. System cross-checks against payroll DB:
   - Staff ID exists? ✅
   - Name matches? ✅
   - Employment 6+ months? ✅
   - Status active? ✅
4. OTP sent to Telebirr number entered by worker
5. Worker verifies OTP — confirms they physically hold that SIM
6. Worker sets 6-digit PIN (forced change from system-generated code)
7. Worker enables biometric (optional but encouraged)
8. Account locked to that device permanently

**What HR does during employee onboarding:** Nothing. Zero.

### Device Security

- One device per account — enforced server-side
- Device fingerprint captured at first login
- All subsequent logins silently check fingerprint
- New device attempt → access blocked → worker calls EarnEarly support → manual verification → device reset by admin only
- No self-serve device change ever

### HR and Director Login

**Created by:** EarnEarly manually, on partnership day
**Handed over:** Printed card with username and temporary PIN in the meeting
**First login forces:** Immediate PIN change — cannot skip
**Every login after:** Username + password only — no OTP unless new device detected
**New device:** Permanently blocked — must call EarnEarly to reset

**HR sees:** All employees, deduction report, payday transfer confirmation, monthly statements
**Director sees:** Aggregate analytics only — no individual employee data

---

## 6. Fraud Prevention

### HR Ghost Employee Fraud

HR's most likely fraud vector. Seven layers of prevention:

| Layer | What it stops |
|-------|--------------|
| Payroll DB cross-check | Anyone not in payroll cannot sign up |
| Staff ID + name match | Wrong identity rejected immediately |
| OTP to worker's Telebirr | HR cannot intercept — worker owns SIM |
| 6-month threshold | Newly added ghosts cannot immediately advance |
| Director authorization with employee count | HR cannot silently add employees beyond authorized count |
| Independent employee SMS notification | "You have been registered — reply STOP if unexpected" |
| Quarterly payroll reconciliation | Ghosts not on payroll caught within 3 months |
| Advance cap per employer | Maximum 30% of total payroll — limits catastrophic fraud |
| Director independent phone verification | EarnEarly calls official number to verify HR identity |

**Residual risk:** HR colluding with Director. Both criminally liable. Advance cap limits damage. Quarterly reconciliation catches within 3 months. Signed documents are police evidence.

### Employer Insolvency Risk

- Target NGOs only at launch — donor-funded, near-zero insolvency risk
- Employer vetting before onboarding — minimum operating history, funding source verified
- Advance cap per employer — total float deployed cannot exceed 30% of monthly payroll
- 60-day exit notice in contract — enough time to recover outstanding advances before employer leaves

### Employee Resignation Risk

- Final salary clause in employer contract: advance deducted from final settlement before any payment to resigned employee
- Worker terms clearly state advance deducted from final salary if employment ends
- Small residual loss priced into fee structure — acceptable at scale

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
EarnEarly backend has controlled access via ledger
        ↓
Worker advances reduce ledger balance
        ↓
Employer repayments restore ledger balance
        ↓
Backend automatically splits repayment:
  - Float restored to MFI account
  - MFI 27% fee sent to MFI
  - EarnEarly 73% fee retained
        ↓
Cycle repeats monthly — float never leaves permanently
```

**MFI facility fee:** ~1% per month on total float facility (22,000 birr/month on 2.2M birr facility) — this is a fixed cost separate from the 27% transaction share.

### Year 1 Monthly Projections (1,200 employees, launched from month 1)

| Month | Advance Rate | Net Profit |
|-------|-------------|------------|
| Jan | 55% | 56,300 birr |
| Feb | 68% | 79,700 birr |
| Mar | 75% | 89,400 birr |
| Apr | 85% (Easter) | 106,600 birr |
| May | 72% | 82,600 birr |
| Jun | 78% | 93,300 birr |
| Jul | 85% (New Year prep) | 106,600 birr |
| Aug | 89% (Enkutatash) | 123,024 birr |
| Sep | 73% | 83,100 birr |
| Oct | 80% | 97,900 birr |
| Nov | 86% | 108,200 birr |
| Dec | 89% (Christmas) | 123,024 birr |
| **Annual** | — | **~1,149,548 birr** |

Ethiopian holidays drive advance rate peaks — Easter, Enkutatash (New Year), Christmas are your highest revenue months. Model accordingly.

### Cost Structure

| Cost | Monthly Amount |
|------|---------------|
| MFI facility fee (1% of float) | ~22,000 birr |
| MFI 27% transaction share | Variable |
| Telebirr 1% disbursement fee | Variable (largest variable cost) |
| Africa's Talking SMS | ~1,800 birr |
| DigitalOcean hosting | ~8,000 birr |
| Founder salaries | ~30,000 birr combined |
| Misc/legal/support | ~5,000 birr |

**Note:** Telebirr 1% disbursement fee is your biggest variable cost. At scale, negotiate this down — at 1,200 employees you have leverage.

### Pre-Launch Campaign Budget

| Item | Cost |
|------|------|
| Facebook ads (30 days, targeted by employer) | 20,000–30,000 birr |
| Website/landing page build | 5,000–10,000 birr or self-built |
| Telegram promotion | Free |
| LinkedIn organic outreach | Free |
| **Total** | **25,000–40,000 birr** |

### Funding Path

1. **Tony Elumelu Foundation** — $5,000 USD grant, no equity, annual application cycle
2. **Seedstars Ethiopia** — startup competition, cash prize
3. **USAID/Mastercard Foundation** — financial inclusion mandate, Ethiopia priority country
4. **GIZ** — very active in Ethiopia, funds fintech infrastructure
5. **MFI partnership** — provides float capital without equity dilution

---

## 8. Regulatory and Legal

### NBE Position

EarnEarly has not yet obtained a formal NBE ruling on whether EWA requires a microfinance license.

**Current strategy:** Operate under MFI partner's license as a technology vendor. MFI is the regulated entity. EarnEarly is the technology service provider.

**What makes this defensible:**
- EarnEarly never holds float — MFI account holds it
- EarnEarly never disburses directly — Telebirr disburses under MFI instruction
- EarnEarly charges technology service fees — not financial product fees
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
- EarnEarly never collects: location, contacts, call logs, photos beyond ID upload

### Key Contracts Needed

1. **MFI Partnership Agreement** — technology vendor relationship, float facility, revenue split, no exclusivity, 90-day exit notice, employer relationships belong to EarnEarly
2. **Employer Partnership Agreement** — deduction obligation, data sharing scope, liability, exit terms
3. **Employee Terms of Service** — fee disclosure, salary deduction consent, one device policy, final salary clause
4. **Data Processing Agreement** — with each employer, covering employee data handling
5. **Authorization Letter Template** — director signs at onboarding, specifies employee count

All contracts must be reviewed by an Ethiopian lawyer before launch — specifically for lending language, enforceability of signed Excel, and data privacy compliance.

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

**Employer interest form captures:**
- Organization name
- Contact person + title
- Email
- Number of employees

**Campaign channels:**
- Facebook (target by employer) — 20,000–30,000 birr/month
- Telegram — free, strong in Ethiopia
- LinkedIn — HR directors and NGO managers
- Word of mouth seeding — personal network at NGOs

### First Employer Acquisition

Do not cold-call. Use waitlist data to make warm outreach:
> "We have X employees from your organization on our waitlist. Can we have 20 minutes?"

Then in meeting:
- Demo the app live
- Show the HR dashboard
- Emphasize zero workload for HR
- Show the deduction report auto-generation
- Get director and HR in the same room
- Leave with signed partnership agreement or next meeting scheduled

### Employee Activation (Post-Partnership)

HR sends one company-wide announcement (EarnEarly provides template).
EarnEarly sends direct SMS to every eligible employee from payroll data.
Word of mouth takes over after first successful disbursements.

**Critical:** First disbursement must be flawless. Under 2 minutes. No errors. That moment is the entire marketing strategy.

---

## 10. Phase 2 Plans (Not Yet Scheduled)

- **ERPNext payroll digitization** — white-label ERPNext configured for Ethiopian tax/pension, charge subscription, embed advance deduction as payroll component
- **iOS app** — React Native covers both at launch, but dedicated iOS optimization
- **Telebirr full partnership** — replace MFI partner with Telebirr infrastructure
- **Factory and industrial park expansion** — Hawassa Industrial Park (25,000+ workers)
- **Bank employee expansion** — CBE (34,879 employees), Dashen, Awash
- **Multi-MFI architecture** — multiple MFI partners for float capacity scaling
- **Own float** — gradually deploy profit as own float, reduce MFI dependency
- **Director analytics expansion** — staff retention correlation, financial wellness scoring
