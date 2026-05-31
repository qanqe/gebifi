# architecture.md — Technical Architecture

This document covers only what has been explicitly discussed and decided by the founding team. No implementation details, database schemas, or code have been decided yet — those are left to the development team. Read context.md and README.md first.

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
| SMS and OTP gateway | Africa's Talking | Strong Ethiopia coverage. Simple API. Reliable delivery. Verify delivery rates before building. |
| Disbursement | Telebirr API | Primary payment rail in Ethiopia. 57M+ users. Workers already have it. |
| Queue system | Laravel Queues (Redis backend) | Every advance request must go through a queue — never hit the float account directly. Prevents race conditions, double requests, and data corruption. |

---

## 2. Who Uses What Platform

This determines what gets built and in what priority.

| User | Platform | Why |
|------|----------|-----|
| Worker/Employee | Mobile app only | Everything they need fits on mobile. Checking balance, requesting advance, viewing history — all mobile actions. A mobile web fallback exists for workers without smartphones. |
| HR Manager | Web dashboard only | HR sits at a desk. Reports, deduction downloads, payday confirmation — these are desktop actions. |
| Director/CFO | Web dashboard only | Same reasoning as HR. Analytics and reports are desktop work. |
| EarnEarly Admin (founders) | Internal web admin panel | Full visibility into all employers, employees, float, flags, and reconciliation. |
| MFI Partner | Read-only web portal | They see float account balance, transaction logs, and repayment confirmations in aggregate. No individual employee data. |

---

## 3. System Layers — How Everything Connects

```
Worker opens mobile app
        ↓
App sends request to Laravel backend API (HTTPS only)
        ↓
Backend validates request (authentication, device, eligibility)
        ↓
Request enters queue — never processed directly
        ↓
Queue validates against ledger
        ↓
If approved — Telebirr API called for disbursement
        ↓
Telebirr confirms — ledger updated — worker notified via SMS
        ↓
MFI float account balance reduced automatically

On payday:
Employer sends bank transfer
        ↓
Backend receives and reconciles automatically
        ↓
Splits: MFI float restored + MFI fee + EarnEarly fee
        ↓
New cycle opens
```

Everything flows through the backend. No platform talks to the float account directly except the backend — and even then only through the queue and ledger buffer.

---

## 4. The Ledger and Buffer Layer

This is the most critical architectural decision in the entire system. It was explicitly discussed and must never be changed.

### The Problem It Solves

The float account holds real money. If anything touches it directly — a bug, a double tap, a bad API call, a network timeout — money could be lost or duplicated. This cannot happen.

### The Solution

A ledger layer sits between every user action and the float account. The float account never receives direct instructions from a button, a user, or an API call. Only the ledger engine can instruct the float account, and only after multiple validations pass.

```
Worker taps "Request Advance"
        ↓
Request enters queue (not processed immediately)
        ↓
Queue checks ledger:
  - Is worker eligible?
  - Is amount within limit?
  - Does this employer's ledger have sufficient float?
  - Does worker already have an advance this cycle?
        ↓
All pass → ledger records the debit atomically
        ↓
Only then → Telebirr API called
        ↓
Telebirr confirms receipt → ledger marked complete
        ↓
If Telebirr fails → ledger debit reversed automatically → worker notified to retry
        ↓
Float account balance updated to reflect ledger
```

### Why the Queue Matters

Without a queue, two requests arriving at the same millisecond could both pass eligibility checks and both disburse — giving one worker two advances. The queue processes one request at a time per worker. The second request sees the first is processing and rejects immediately.

### Float Account Is a Vault

The float account should be thought of as a vault. The ledger is the vault manager. Workers, HR, and even the admin dashboard never open the vault directly. They submit requests to the manager. The manager decides.

### Telebirr Failure Handling

If Telebirr times out or fails:
- The ledger debit is reversed
- Transaction is marked failed
- Worker sees a retry message
- The float account is never touched
- No money is lost

Retry logic runs automatically — 3 attempts, spaced 5 minutes apart. After 3 failures, the transaction is permanently failed and the worker must request again manually.

---

## 5. Security Layers — What Was Decided

These were explicitly discussed. Every layer has a reason.

### Worker App Security

| Layer | What it does | Why |
|-------|-------------|-----|
| 6-digit PIN | Required on every login and every advance request | Stolen phone alone cannot access account or request money |
| Biometric | Optional on login, optional on advance | Convenience layer on top of PIN — never replaces it |
| Device lock | One account locked to one device permanently | HR cannot control ghost accounts from their own phone |
| New device = blocked | Access denied from any unregistered device | No self-serve device change — must call EarnEarly support |
| OTP on onboarding | Sent to Telebirr number during signup | Confirms worker physically holds that SIM card |
| Session timeout | Auto-logout after inactivity | Prevents someone picking up an unlocked phone |

### Worker Advance Request Security

Every advance request checks in this order before anything happens:
1. Device fingerprint matches registered device
2. PIN or biometric verified
3. Worker is active status
4. Worker has no existing advance this cycle
5. Amount is within eligibility
6. Employer ledger has sufficient float
7. Idempotency key checked — duplicate requests from double-tap rejected

All 7 must pass. Any single failure stops the request.

### HR and Director Web Security

| Layer | What it does |
|-------|-------------|
| Username + password | Standard login — no phone number required |
| One device per account | Permanent device lock — same as worker |
| New device = blocked | Must call EarnEarly to reset — no self-serve |
| Forced password change | First login forces new password — cannot skip |
| Session timeout | Auto-logout after inactivity |
| HR cannot see Director credentials | Created separately by EarnEarly — independent access |
| Director cannot see individual data | Aggregate only — no individual employee advances visible |

### Data Security

- All sensitive data encrypted at rest — salary figures, Telebirr numbers, personal details
- All API communication over HTTPS only — no exceptions
- Salary data never shared with MFI at individual level — aggregate reporting only
- HR at one employer cannot see any data from another employer
- Workers cannot see any colleague's data — own account only
- Every sensitive action logged in audit trail with timestamp and actor

---

## 6. All User Flows — What Was Decided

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
If any check fails → "We could not verify your employment. Contact support."
If all pass → continue
        ↓
Worker enters their Telebirr number
        ↓
OTP sent to that Telebirr number
        ↓
Worker enters OTP (confirms they hold the SIM)
        ↓
Forced PIN setup — cannot skip or proceed without setting PIN
        ↓
Optional biometric setup
        ↓
Device fingerprint captured and stored permanently
        ↓
Account active — home dashboard loads
```

HR is involved in zero steps of this flow.

### Worker Login Flow (Every Time After)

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
Home screen — worker sees growing earned balance
        ↓
Taps "Request Advance"
        ↓
Chooses: Standard (3.3% fee) or Instant (5% fee)
        ↓
Selects amount within their eligibility
        ↓
Sees clear fee disclosure before confirming:
  "You receive: X birr
   Deducted on payday: Y birr (includes Z birr service fee)"
        ↓
Confirms with PIN or biometric
        ↓
Request enters queue
        ↓
All 7 validations run
        ↓
Success → "X birr sent to your Telebirr"
Failure → "Request failed. Please try again."
```

### Worker — Lost Phone or New Device

```
Worker calls EarnEarly support
        ↓
Support verifies identity:
  - Full name
  - Staff ID
  - Organization name
        ↓
Admin resets device lock in admin panel
        ↓
Worker goes through onboarding flow again on new device
        ↓
OTP confirms they still own registered Telebirr
        ↓
New device locked — old device deauthorized
```

### HR First Login

```
Receives printed credentials from EarnEarly at partnership meeting:
  Username: [assigned]
  Temporary PIN: XXXXXX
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

### HR Payday Flow (Monthly — Only Regular Action)

```
Payday arrives
        ↓
HR receives automatic SMS summary from EarnEarly:
  "Total to deduct this month: X birr. Verify at [portal link]."
        ↓
HR logs into dashboard
        ↓
Sees read-only deduction table:
  Each employee who advanced + amount + fee + total to deduct
  Grand total at bottom
        ↓
Downloads deduction report (Excel or PDF) — one click
        ↓
HR processes payroll using their existing system — deductions already calculated
        ↓
HR sends one bank transfer to EarnEarly account
        ↓
HR confirms transfer in dashboard — enters reference number
        ↓
EarnEarly backend reconciles automatically:
  Float restored to MFI account
  MFI fee sent
  EarnEarly fee retained
  New cycle opens
  HR receives confirmation
  Workers receive repayment confirmation SMS
```

This is HR's only monthly action. Everything else is automated.

### Employee Onboarding Triggered Automatically

```
EarnEarly imports signed Excel from HR
        ↓
System checks each employee:
  Employed 6+ months → SMS sent immediately to activate
  Under 6 months → eligibility date calculated, SMS sent on that date automatically
        ↓
Worker receives:
  "[NGO Name] has partnered with EarnEarly.
   You are eligible to access your earned salary early.
   Download here: [link]
   Use your Staff ID to register."
        ↓
Worker self-onboards — HR does nothing
```

---

## 7. HR Dashboard — What It Shows

HR sees only what they need to process payroll deductions. Nothing more.

| Section | Contents |
|---------|---------|
| Home overview | Total employees on platform, advances this month, total float deployed, total to deduct on payday, upcoming payday date, any alerts |
| Employee list | All employees — name, department, advance status this month, amount taken if any. Filter by department or advance status. Search by name. |
| Advances screen | All advances this month — employee, amount, fee, total deduction. Auto-generated deduction report. Download button. |
| Payday confirmation | Total to transfer, EarnEarly bank account details, confirm transfer button, upload transfer reference |
| Reports | Monthly statements downloadable, advance history by month, repayment confirmation history |
| Settings | Company profile, payday date, add/remove employees (only those without active advances), change password |

HR cannot see:
- Worker Telebirr numbers
- National ID details
- PIN or any authentication data
- Data from any other employer

---

## 8. Director Dashboard — What It Shows

Director sees aggregate data only. No individual employee information.

| Section | Contents |
|---------|---------|
| Overview | % of staff who advanced this month, trend over past 6 months, total advance exposure, repayment rate |
| Department breakdown | Which departments have highest advance rates — aggregate, no names |
| Wellness score | Staff financial wellness indicator — trending up or down |
| Cost savings | Estimated savings vs informal borrowing for staff |

Director cannot:
- See individual employee advances
- See individual salaries
- Approve or reject anything
- Change any settings
- Access HR dashboard data

---

## 9. Fraud Prevention Architecture — What Was Decided

Full detail is in context.md. Summary of agreed layers:

### HR Ghost Employee Prevention

| Layer | What it catches |
|-------|----------------|
| Payroll DB cross-check at signup | Person not in payroll cannot activate |
| Staff ID + name match | Wrong identity rejected |
| OTP to worker's own Telebirr | HR cannot intercept — worker owns the SIM |
| 6-month employment threshold | Newly added ghosts cannot immediately advance |
| Director authorization letter with employee count | HR cannot silently add employees beyond what director approved |
| Independent SMS to every employee at onboarding | "You've been registered — reply STOP if unexpected" |
| Quarterly payroll cross-check | Ghosts not on payroll caught within 3 months |
| Advance cap per employer — 30% of total payroll | Limits maximum damage even if fraud occurs |
| EarnEarly independently calls official organization number | Verifies HR identity before activating any account |

### Automatic System Flags

The backend automatically flags and pauses new advances when:
- Advance rate for one employer suddenly spikes above 95%
- New employees added and immediately advance in same week
- Multiple employees registered with the same Telebirr number
- Repayment is significantly late beyond learned payday pattern
- Bulk employee additions followed by bulk advance requests
- HR login from unregistered device

Flagged employers are reviewed by EarnEarly admin before new advances resume.

---

## 10. Disbursement Safety Rules — Non-Negotiable

These were discussed explicitly and must never be violated in implementation:

1. **The button never touches the float account directly.** Ever. Full stop.
2. **Every request goes through the queue.** No exceptions.
3. **The ledger is debited before Telebirr is called.** Not after.
4. **If Telebirr fails, the ledger debit is reversed immediately.** Automatically.
5. **A transaction is only marked complete when Telebirr explicitly confirms.** Not when the API call is sent — when confirmation is received.
6. **20% of float is always held in reserve.** Never deploy more than 80% of the total facility. This covers salary delays and unexpected demand spikes.
7. **One advance per worker per cycle.** Enforced at ledger level, not just app level.
8. **Midnight reconciliation runs every night.** Any unresolved transactions older than 2 hours are investigated and cleaned up automatically.

---

## 11. Payday Pattern Learning — What Was Decided

Ethiopian employers don't always pay on the exact contracted payday. The system learns each employer's real behavior automatically.

```
After each payroll cycle closes:
System records: expected payday vs actual payday
After 2-3 months of data: system calculates average delay for that employer
Float return expectation adjusts automatically per employer
Workers shown accurate expected repayment date based on real history
No manual configuration needed
```

New employers default to their contracted payday. Adjustment happens automatically from month 3 onwards.

---

## 12. Build Priority Order — What Was Decided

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
  Ledger engine
  Advance eligibility calculator
  Excel import system
  Payroll DB cross-check

Phase 3 — Web dashboards:
  HR web dashboard
  Director dashboard
  Deduction report generator
  Payday confirmation flow
  Internal admin panel

Phase 4 — Mobile app:
  React Native app
  Countdown UI — growing earned balance
  Advance request flow (standard and instant)
  Transaction history
  PIN and biometric

Phase 5 — Integrations:
  Africa's Talking SMS
  Telebirr API disbursement
  Queue system for disbursement
  Retry and failure handling
  MFI split automation

Phase 6 — Launch preparation:
  End-to-end testing
  External security audit (budget 15,000-25,000 birr)
  UAT with one NGO partner
  Fix issues from UAT
  Launch
```

---

## 13. Open Technical Questions

These have not been decided and must be resolved before or during build:

1. **Telebirr business API** — formal application and approval timeline unknown. Apply immediately after business registration. This could block Phase 5.
2. **Africa's Talking SMS delivery rates in Ethiopia** — verify actual delivery rates before building SMS flows around it. If unreliable, evaluate Infobip as alternative.
3. **React Native biometric library** — test on Ethiopian Android devices specifically (Tecno, Infinix, Samsung Galaxy A series) — biometric behavior varies across manufacturers.
4. **Enforceability of director-signed Excel** — get Ethiopian lawyer opinion on whether this constitutes a legally binding data agreement under Ethiopian law.
5. **Multi-MFI architecture** — current design assumes one MFI partner. When second MFI is added the ledger design needs to account for multiple float sources. Plan for this but do not build yet.
6. **ERPNext payroll digitization (Phase 2)** — deferred entirely. No architecture defined. Do not begin until Phase 1 is live, profitable, and stable.
