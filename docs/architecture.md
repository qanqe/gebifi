# architecture.md — Technical Architecture

This document covers all technical architecture decisions made by the founding team. Read context.md and README.md first. Do not change any decision documented here without founder approval — every choice has a reason rooted in the Ethiopian context.

---

## 1. Tech Stack

Every technology choice below was deliberately decided. Do not change without founder approval.

| Layer | Technology | Why |
|-------|-----------|-----|
| Mobile app | React Native | Single codebase for Android and iOS. Ethiopia is Android dominant but iOS cannot be ignored for senior NGO staff. React Native covers both without building twice. |
| HR + Director web dashboard | Next.js | Same JavaScript language as mobile. Server-side rendering. Clean for dashboards and report downloads. |
| Marketing website + waitlist | Next.js | Unified language across all web surfaces. One team can touch everything. |
| Backend API | Laravel PHP | Team is familiar with PHP. Laravel has built-in queues, scheduling, encryption, and ORM — all needed for this product. Battle tested for financial applications. |
| Database | PostgreSQL | Chosen for ACID compliance — critical for financial ledger accuracy. Every birr movement must be transactionally safe. |
| Cloud hosting | DigitalOcean | Simpler than AWS at early stage. Cheaper. Laravel deploys easily. Upgrade to AWS when volume justifies it. |
| SMS and OTP gateway | Africa's Talking | Strong Ethiopia coverage. Simple API. Verify delivery rates before building — Infobip is the fallback if AT is unreliable. |
| Primary disbursement | Telebirr API (via MFI bridge initially) | Primary payment rail in Ethiopia. 57M+ users. Workers already have it. |
| Fallback disbursement | Bank transfer | Collected at worker onboarding. Used if Telebirr disbursement fails or during API approval period. |
| Queue system | Laravel Queues (Redis backend) | Every advance request must go through a queue — never hit the float account directly. Prevents race conditions and double disbursements. |

---

## 2. Who Uses What Platform

| User | Platform | Why |
|------|----------|-----|
| Worker/Employee | Mobile app only | Everything they need fits on mobile. A mobile web fallback exists for workers without smartphones. |
| HR Manager | Web dashboard only | HR sits at a desk. Reports, deduction management, payday confirmation — desktop actions. |
| Director/CFO | Web dashboard only | Analytics and reports are desktop work. Separate login from HR with different data access. |
| EarnEarly Admin (founders) | Internal web admin panel | Full visibility into all employers, employees, float, flags, and reconciliation. |
| MFI Partner | Read-only web portal | Float account balance, transaction logs, repayment confirmations in aggregate. No individual employee data ever. |

---

## 3. System Layers — How Everything Connects

```
Worker opens mobile app
        ↓
App sends request to Laravel backend API (HTTPS only)
        ↓
Backend validates request (authentication, device fingerprint, eligibility)
        ↓
Request enters queue — never processed directly
        ↓
Queue calculates protected net and daily accrual for that worker
Queue validates against ledger (eligibility, float availability, daily accrual cap)
        ↓
If approved — Telebirr API called for disbursement
        ↓
Telebirr webhook confirms receipt — ledger updated — worker notified via SMS
        ↓
MFI float account balance reduced automatically

On payday:
Employer sends bank transfer
        ↓
Backend receives and reconciles automatically
        ↓
Splits: MFI float restored + MFI fee + EarnEarly fee + reserve fund contribution
        ↓
New cycle opens — all worker balances reset to day 1 accrual
```

Everything flows through the backend. No platform talks to the float account directly except the backend — and even then only through the queue and ledger buffer.

---

## 4. The Protected Net Calculation and Daily Accrual

### Protected Net

EarnEarly calculates protected net internally for every worker from their gross salary. This calculation happens at onboarding and is recalculated whenever gross salary changes:

```
Gross salary (from onboarding Excel)
- Income tax   (Ethiopian progressive tax brackets)
- Pension (7%) (employee contribution, fixed formula)
= Protected net
```

HR never enters income tax or pension amounts. EarnEarly computes them from gross. The system stores both gross and calculated protected net per worker.

**Ethiopian income tax brackets used for calculation:**
- 0–600 birr: 0%
- 601–1,650 birr: 10%
- 1,651–3,200 birr: 15%
- 3,201–5,250 birr: 20%
- 5,251–7,800 birr: 25%
- 7,801–10,900 birr: 30%
- Above 10,900 birr: 35%
- Pension: 7% of gross (flat)

### Daily Accrual

```
Daily rate = Protected net / 30
Advance cap = 50% of protected net

Day N available balance = min(daily_rate × N, advance_cap)
```

The worker's available balance grows every day until it hits the cap. After the cap is reached the number stops growing. Multiple claims in a cycle are allowed — the fee is calculated once at cycle end on total amount accessed.

### Fee Calculation

```
Total accessed this cycle = sum of all claims
Service fee = 3.3% of total accessed
Total deducted on payday = total accessed + service fee
```

The fee disclosure in the app always shows the running total:
```
Accessed so far:     3,500 birr
Service fee (3.3%):    115 birr
Total on payday:     3,615 birr
```

---

## 5. The Ledger and Buffer Layer

This is the most critical architectural decision in the entire system. It must never be changed.

### The Problem It Solves

The float account holds real money. If anything touches it directly — a bug, a double tap, a bad API call, a network timeout — money could be lost or duplicated. This cannot happen.

### The Solution

A ledger layer sits between every user action and the float account. The float account never receives direct instructions from a button, a user, or an API call. Only the ledger engine can instruct the float account, and only after multiple validations pass.

```
Worker taps "Access Wages"
        ↓
Request enters queue (not processed immediately)
        ↓
Queue checks ledger:
  - Is worker eligible (active, 6+ months, no existing advance this cycle over cap)?
  - Is requested amount within daily accrual for today?
  - Is total accessed this cycle (including this request) within 50% protected net cap?
  - Does this employer's ledger have sufficient float?
  - Is idempotency key unique (no duplicate request)?
        ↓
All pass → ledger records the debit atomically
        ↓
Only then → Telebirr API called
        ↓
Telebirr webhook confirms receipt → ledger marked complete
        ↓
If Telebirr fails → ledger debit reversed automatically → worker notified
        ↓
Float account balance updated to reflect ledger
```

### Why the Queue Matters

Without a queue, two requests arriving at the same millisecond could both pass eligibility checks and both disburse — giving one worker two advances. The queue processes one request at a time per worker. The second request sees the first is processing and rejects immediately.

### Float Account Is a Vault

The float account is a vault. The ledger is the vault manager. Workers, HR, and even the admin dashboard never open the vault directly. They submit requests to the manager. The manager decides.

### Telebirr Failure Handling

If Telebirr times out or fails:
- The ledger debit is reversed atomically
- Transaction is marked failed
- Worker sees a retry message
- The float account is never touched
- No money is lost

Retry logic: 3 attempts, spaced 5 minutes apart. Each retry uses a NEW transaction ID — never reuse the failed one or Telebirr rejects as duplicate. After 3 failures the transaction is permanently failed and the worker must request again manually.

---

## 6. Security Layers

### Worker App Security

| Layer | What it does | Why |
|-------|-------------|-----|
| 6-digit PIN | Required on every login and every access request | Stolen phone alone cannot access account or request money |
| Biometric | Optional on login and access | Convenience layer on top of PIN — never replaces it |
| Device lock | One account locked to one device | HR cannot control ghost accounts from their own phone |
| Automated device change | OTP to registered Telebirr + PIN — no support call needed | See device change flow below |
| OTP on onboarding | Sent to Telebirr number during signup | Confirms worker physically holds that SIM card |
| Session timeout | Auto-logout after inactivity | Prevents someone picking up an unlocked phone |

### Worker Advance Request Security

Every access request checks in this order before anything happens:
1. Device fingerprint matches registered device
2. PIN or biometric verified
3. Worker is active status (not suspended, not terminated)
4. Requested amount is within today's accrued balance
5. Total accessed this cycle does not exceed 50% of protected net
6. Employer ledger has sufficient float
7. Idempotency key checked — duplicate requests from double-tap rejected immediately

All 7 must pass. Any single failure stops the request.

### Advance Request Button Behavior (Network Degradation)

The advance button disables immediately on first tap. It does not re-enable until a definitive response (success or failure) is received. This prevents double-taps during network lag.

If no response is received after 10 seconds (connection dropped):
- Button stays disabled
- Spinner stops
- App shows: "Your request is being processed. You will receive an SMS when your money is sent. Do not request again."
- App stores the pending transaction reference locally
- When connectivity restores, app polls backend silently for that transaction status and updates the screen

SMS is the safety net: Telebirr sends an SMS when money arrives. EarnEarly sends an SMS on disbursement confirmation. Even if the app never updates, the worker knows the outcome via SMS. Ethiopia's SMS delivery is more reliable than data connectivity.

### HR and Director Web Security

| Layer | What it does |
|-------|-------------|
| Username + password | Standard login |
| One device per account | Device lock — same as worker |
| New device = blocked | Must call EarnEarly to reset — no self-serve for web portal |
| Forced password change | First login forces new password — cannot skip |
| Session timeout | Auto-logout after inactivity |
| HR cannot see Director credentials | Created separately by EarnEarly — independent access |
| Director cannot see individual employee data | Aggregate only |
| HR cannot modify own salary record | Director login required for any change affecting HR's own record |

### Data Security

- All sensitive data encrypted at rest (AES-256) — salary figures, Telebirr numbers, personal details
- All API communication over HTTPS only — no exceptions
- Salary data never shared with MFI at individual level — aggregate reporting only
- HR at one employer cannot see any data from another employer
- Workers cannot see any colleague's data — own account only
- Every sensitive action logged in audit trail with timestamp and actor

---

## 7. All User Flows

### Worker Onboarding Flow

```
Worker downloads app
        ↓
Enters Staff ID + Full Name
        ↓
Backend cross-checks against payroll database:
  - Staff ID exists?
  - Name matches?
  - Employed 6+ months?
  - Status active?
  - No existing account?
        ↓
Any check fails → "We could not verify your employment. Contact support."
All pass → continue
        ↓
Worker enters their Telebirr number
        ↓
OTP sent to that Telebirr number
        ↓
Worker enters OTP (confirms they hold the SIM)
        ↓
Forced PIN setup — 6 digits — cannot skip
        ↓
Optional biometric setup
        ↓
Worker enters bank account number (fallback disbursement channel)
        ↓
Device fingerprint captured and stored permanently
        ↓
Account active — home dashboard loads showing day 1 accrued balance
```

### Worker Login Flow

```
Open app
        ↓
Enter Telebirr number (or pre-filled from device)
        ↓
Enter 6-digit PIN or biometric
        ↓
Device fingerprint checked silently in background
        ↓
Match → dashboard loads
No match → "Device not recognized. Contact support."
```

### Worker Advance Request Flow

```
Home screen — worker sees growing daily balance
        ↓
Taps "Access Wages"
        ↓
Selects amount within their accrued eligibility today
        ↓
Sees clear fee disclosure before confirming:
  "You receive: X birr
   Service fee on payday: Y birr (3.3% of total accessed this cycle)
   Total deducted on payday so far: Z birr"
        ↓
Confirms with PIN or biometric
        ↓
Button disables immediately
        ↓
Request enters queue
        ↓
All 7 validations run
        ↓
Success → "X birr sent to your Telebirr" + SMS sent
Failure → "Request failed. Please try again." → button re-enables
No response (network drop) → "Processing — you will receive an SMS" → button stays disabled
```

### Worker Telebirr Number Change Flow (Self-Serve)

```
Worker goes to Settings → Update Telebirr Number
        ↓
Re-enters current PIN (re-authentication)
        ↓
Enters new Telebirr number
        ↓
OTP sent to NEW number
        ↓
Worker enters OTP in app
        ↓
Number updated immediately in backend
        ↓
SMS sent to BOTH old and new number:
  "Your EarnEarly Telebirr number was changed. If this wasn't you, call [support]."
```

### Worker Device Change Flow (Self-Serve)

```
Worker installs app on new device
        ↓
Enters Staff ID + registered Telebirr number
        ↓
System detects: new device fingerprint, existing account
        ↓
OTP sent to registered Telebirr number
        ↓
Worker enters OTP + current PIN
        ↓
New device fingerprint registered
Old device deauthorized immediately
        ↓
SMS confirmation: "Your EarnEarly account has been moved to a new device."
```

**Uninstall and reinstall:** Treated as a new device regardless of same hardware. App token stored in secure storage (Keystore/Keychain) is deleted on uninstall. Reinstall triggers the device change flow above.

### Worker — Account Support (Only Remaining Manual Scenario)

The only scenario requiring a support call is when a worker is locked out and cannot receive an OTP (lost both phone and SIM):

```
Worker calls EarnEarly support
        ↓
Support verifies identity: full name + Staff ID + organization name
        ↓
Admin resets device lock and Telebirr number in admin panel
        ↓
Worker goes through full onboarding flow on new device with new number
```

### HR First Login

```
Receives printed credentials at partnership meeting
        ↓
Visits HR web portal
        ↓
Enters username + temporary PIN
        ↓
Forced password change — cannot skip
        ↓
Device fingerprint captured
        ↓
Dashboard loads
```

### HR Payday Flow (Monthly)

```
Payday arrives
        ↓
HR receives automatic SMS:
  "Total to deduct this month: X birr. Confirm at [portal link]."
        ↓
HR logs into dashboard
        ↓
Sees read-only deduction table:
  Each employee who accessed + amount + fee + total deduction
  Grand total at bottom
        ↓
Downloads deduction report (Excel or PDF) — one click
        ↓
HR processes payroll using their system — deductions already calculated
EarnEarly deduction applied first after tax and pension
        ↓
HR sends one bank transfer to EarnEarly
        ↓
HR confirms transfer in dashboard — enters reference number
        ↓
Backend reconciles automatically:
  Float restored to MFI account
  MFI fee sent
  EarnEarly fee retained
  Reserve fund contribution moved
  New cycle opens
  HR receives confirmation
  Workers receive repayment confirmation SMS
```

### Employee Auto-Onboarding After Employer Import

```
EarnEarly imports signed Excel from HR
        ↓
System checks each employee:
  Employed 6+ months → SMS sent immediately to activate
  Under 6 months → eligibility date calculated, SMS scheduled automatically
        ↓
Worker receives:
  "[NGO Name] has partnered with EarnEarly.
   You are eligible to access your earned salary early.
   Download here: [link] — Use your Staff ID to register."
        ↓
Worker self-onboards — HR does nothing
```

### Termination Mid-Cycle Flow

```
HR clicks "Mark as Terminated" on employee record
        ↓
System checks: active advance this cycle?
        ↓
YES → System shows:
  "This employee has an active advance of X birr.
   It will be flagged for final settlement deduction. Confirm?"
HR confirms
        ↓
Worker app access frozen immediately (read-only — can see history, cannot request)
Advance status → "Final Settlement Pending"
EarnEarly admin notified automatically
Director portal shows flag on that employee
        ↓
HR dashboard shows terminated employee in "Final Settlement Due" section
Amount shown: advance + service fee
        ↓
Employer processes final salary:
  EarnEarly deduction taken first after tax and pension
  Remaining salary paid to employee
        ↓
Employer remits to EarnEarly within 5 days of termination
        ↓
EarnEarly backend confirms receipt → ledger cleared → account permanently closed

If no transfer in 5 days: EarnEarly admin follows up directly. Contract breach.
```

### Salary Change Flow (HR Portal)

```
HR submits salary change (increment or decrement) in portal
        ↓
System calculates new protected net and new advance cap
        ↓
Change sits in PENDING state — old cap still active for current cycle
        ↓
Director receives notification in their portal:
  "HR submitted salary change for [Employee Name]
   Old gross: X birr → New gross: Y birr
   Old advance cap: A birr → New advance cap: B birr
   Approve or Reject?"
        ↓
Director approves → EarnEarly admin sees director-approved request
Admin reviews and confirms
        ↓
Change takes effect from NEXT cycle — not mid-cycle
Director rejected → HR notified, change dropped, old cap stays
```

**Auto-flags that go to founder (not just admin):**
- Increment > 25% of current salary
- Salary change submitted within last 5 days of cycle
- HR submitting change for their own record (hard block — director login required)
- Multiple employees incremented same day (bulk flag)

Every approval and rejection logged with timestamp and approver name. Monthly audit report auto-sent to founders.

---

## 8. HR Dashboard — What It Shows

| Section | Contents |
|---------|---------:|
| Home overview | Total employees, advances this cycle, total float deployed, total to deduct on payday, upcoming payday date, alerts |
| Employee list | All employees — name, department, advance status this cycle, amount accessed. Filter by department or advance status. Search by name. |
| Deductions section | Per employee: all deductions listed above and below EarnEarly priority line. Dropdown type selector (system auto-classifies Above/Below for known types). HR enters amount and recurring flag. Director approves all changes. |
| Advances screen | All accesses this cycle — employee, amount accessed, service fee, total deduction. Auto-generated deduction report. Download button. |
| Payday confirmation | Total to transfer, EarnEarly bank account details, confirm transfer button, upload transfer reference |
| Reports | Monthly statements downloadable, advance history by month, repayment confirmation history |
| Suspension controls | One-click Active/Paused toggle per employee — no reason required, no form. Immediate effect. |
| Settings | Company profile, payday date, password change |

**Deduction section dropdown types:**
| Type | Auto-Classification |
|------|-------------------|
| Court Garnishment | Above EarnEarly |
| Credit Union Loan | Below EarnEarly |
| Employer Advance | Below EarnEarly |
| Other (specify) | HR classifies manually |

Income tax and pension are not in the deduction section — they are auto-calculated by EarnEarly from gross and shown as read-only.

HR cannot see:
- Worker Telebirr numbers
- National ID details
- PIN or any authentication data
- Data from any other employer

---

## 9. Director Dashboard — What It Shows

| Section | Contents |
|---------|---------:|
| Overview | % of staff who accessed this cycle, trend over past 6 months, total advance exposure, repayment rate |
| Department breakdown | Which departments have highest access rates — aggregate, no names |
| Cost savings | Estimated savings vs informal borrowing for staff |
| Pending approvals | Salary change requests from HR awaiting director approval |

**Wellness score feature: REMOVED from MVP.** Will be defined and added in Phase 2 once real advance pattern data exists to calibrate a meaningful formula.

Director cannot:
- See individual employee advances or salaries
- Approve or reject anything except salary changes
- Change any settings
- Access HR dashboard data

---

## 10. Fraud Prevention Architecture

Full detail is in context.md. Summary of key system-level decisions:

### HR Ghost Employee Prevention

| Layer | What it catches |
|-------|----------------|
| Payroll DB cross-check at signup | Person not in payroll cannot activate |
| Staff ID + name match | Wrong identity rejected |
| OTP to worker's own Telebirr | HR cannot intercept — worker owns the SIM |
| 6-month employment threshold | Newly added ghosts cannot immediately advance |
| Director authorization letter with employee count | HR cannot silently add employees |
| Independent SMS to every employee at onboarding | "You've been registered — reply STOP if unexpected" |
| Quarterly payroll cross-check | Ghosts not on payroll caught within 3 months |
| Advance cap per employer — 30% of total payroll | Limits maximum damage |
| EarnEarly independently calls official organization number | Verifies HR identity |

### Salary Increment Fraud Prevention

| Layer | What it catches |
|-------|----------------|
| Director portal approval required | HR cannot change salary without director action in their own portal |
| Auto-flag > 25% increment | Goes to founder review, not just admin |
| HR cannot change their own record | Hard system block — director login required |
| Timing flag (last 5 days of cycle) | Suspicious timing reviewed before taking effect |
| Bulk increment flag | Multiple same-day changes reviewed manually |
| Monthly audit report to founders | Passive oversight of all approved changes |

### Automatic System Flags

The backend automatically flags and pauses new advances when:
- Advance rate for one employer suddenly spikes above 95%
- New employees added and immediately advance in same week
- Multiple employees registered with the same Telebirr number
- Repayment is significantly late beyond learned payday pattern
- Bulk employee additions followed by bulk advance requests
- HR login from unregistered device
- Salary increment > 25% approved and worker immediately requests max advance

Flagged employers are reviewed by EarnEarly admin before new advances resume.

---

## 11. Disbursement Safety Rules — Non-Negotiable

1. **The button never touches the float account directly.** Ever.
2. **Every request goes through the queue.** No exceptions.
3. **The ledger is debited before Telebirr is called.** Not after.
4. **If Telebirr fails, the ledger debit is reversed immediately.** Automatically.
5. **A transaction is only marked complete when Telebirr webhook explicitly confirms.** Not when the API call is sent.
6. **20% of float is always held in reserve.** Never deploy more than 80% of the total facility.
7. **One cycle cap per worker.** Total accessed cannot exceed 50% of protected net per cycle. Enforced at ledger level, not just app level.
8. **Midnight reconciliation runs every night.** Any unresolved transactions older than 2 hours are investigated and cleaned up automatically.
9. **Retry logic generates a new transaction ID every attempt.** Never reuse a failed transaction ID — Telebirr will reject as duplicate.
10. **Advance button disables on first tap.** Re-enables only on confirmed success or confirmed failure. Never during processing or unknown state.

---

## 12. Telebirr Integration Notes

### API Architecture

Telebirr Fabric Payment Gateway uses webhook callbacks. When EarnEarly initiates a disbursement, Telebirr calls back EarnEarly's notifyUrl endpoint with the transaction result. This is near-instant — seconds, not minutes.

EarnEarly must maintain a publicly accessible notifyUrl endpoint at all times. Downtime on this endpoint means transaction results are not received and transactions stay in pending state.

### Transaction Status

Every disbursement logs permanently:
- Telebirr transaction ID
- Amount disbursed
- Telebirr number it was sent to
- Timestamp and API response code

The transaction ID is the reference for all dispute resolution. Without it, no investigation is possible with Telebirr business support.

### Disbursement Channel During API Approval Period

Use MFI partner's existing Telebirr business credentials until EarnEarly's own API approval is granted. This is negotiated into the MFI contract. Apply for EarnEarly's own Telebirr business API account in week one of company registration — process in parallel, do not wait.

### Dispute Resolution

Worker reports non-receipt:
1. System queries Telebirr with transaction ID immediately (API call, takes seconds)
2. Telebirr says SUCCESS → worker claim rejected, case closed
3. Telebirr says FAILED → ledger reversed, immediate re-disbursement
4. Telebirr unresponsive → EarnEarly chases Telebirr aggressively; worker account frozen (no new advances until resolved)

**No re-disbursement based solely on worker's word.** Only confirmed Telebirr failure triggers re-disbursement. Worker reporting within 30 minutes gets "please wait and check again" as first response — display lag is common.

Worker dispute claim history is tracked. Repeat reports are flagged as potential fraud.

---

## 13. Payday Pattern Learning

Ethiopian employers don't always pay on the exact contracted payday.

```
After each payroll cycle closes:
System records: expected payday vs actual payday
After 2-3 months: system calculates average delay per employer
Float return expectation adjusts automatically per employer
Workers shown accurate expected repayment date based on real history
No manual configuration needed
```

New employers default to contracted payday. Adjustment happens automatically from month 3 onwards.

---

## 14. Build Priority Order

Do not deviate from this order. Each phase depends on the previous being stable.

```
Phase 1 — First priority:
  Marketing website
  Employee waitlist form
  Employer interest form
  Waitlist aggregation — group signups by employer name

Phase 2 — Core backend:
  Laravel API foundation
  Authentication (worker PIN, HR password)
  Device fingerprinting
  Protected net calculator (Ethiopian tax brackets + pension)
  Ledger engine with daily accrual
  Advance eligibility and cap enforcement
  Excel import system (gross salary + full deduction schedule)
  Payroll DB cross-check

Phase 3 — Web dashboards:
  HR web dashboard
  Deduction section with above/below classification
  Salary change flow with director approval
  Director dashboard (advance rates, trends — no wellness score)
  Deduction report generator
  Payday confirmation flow
  Internal admin panel

Phase 4 — Mobile app:
  React Native app
  Growing daily balance UI
  Advance request flow
  Fee disclosure screen (running total)
  Transaction history
  PIN and biometric
  Telebirr number change flow (self-serve)
  Device change flow (self-serve)
  Network degradation state handling

Phase 5 — Integrations:
  Africa's Talking SMS (verify delivery rates first)
  Telebirr API disbursement (via MFI bridge initially)
  Bank transfer fallback disbursement
  Queue system for disbursement
  Retry logic (new transaction ID each attempt)
  Webhook handler for Telebirr callbacks
  MFI split automation + reserve fund transfer

Phase 6 — Launch preparation:
  End-to-end testing
  Load testing: simulate 100 concurrent advance requests
    - Verify queue processes all within 3 minutes
    - Verify no duplicate disbursements under concurrent load
    - Verify idempotency key correctly rejects double-taps
    - Verify midnight reconciliation handles in-progress vs stuck transactions
    - Run test timed around simulated payday (peak load scenario)
  External security audit (budget 15,000–25,000 birr)
  UAT with one NGO partner
  Fix issues from UAT
  Launch
```

---

## 15. Open Technical Questions

These have not been decided and must be resolved before or during build:

1. **Telebirr B2C disbursement API type** — the public developer portal covers B2B collection (merchants receiving payments) and Mini App integration. B2C disbursement (sending money to individual Telebirr wallets) may require a separate agreement level. Confirm at API application. If separate, MFI bridge is mandatory until resolved.

2. **Telebirr business API approval timeline** — no public SLA documented. Apply immediately at company registration. Use MFI bridge in the interim.

3. **Africa's Talking SMS delivery rates in Ethiopia** — verify actual delivery rates on Ethiopian numbers before building any SMS-dependent flows. If unreliable, evaluate Infobip as alternative.

4. **React Native biometric library** — test on Ethiopian Android devices specifically (Tecno, Infinix, Samsung Galaxy A series) — biometric behavior varies across manufacturers.

5. **Enforceability of director-signed Excel** — get Ethiopian lawyer opinion on whether this constitutes a legally binding data agreement under Ethiopian law. Required before onboarding employer #2.

6. **Multi-MFI architecture** — current design assumes one MFI partner. When second MFI is added the ledger design needs to account for multiple float sources. Plan for this but do not build yet.

7. **ERPNext payroll digitization (Phase 2)** — deferred entirely. No architecture defined. Do not begin until Phase 1 is live, profitable, and stable.
