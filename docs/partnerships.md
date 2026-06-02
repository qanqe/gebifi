# partnerships.md — Partnership Model, Regulatory Position, and Contracts

Read context.md first.

---

## 1. MFI Partner (Capital Provider)

GebiFi partners with a licensed Ethiopian MFI to provide float capital and regulatory cover. GebiFi is a technology vendor — the MFI is the financial product provider.

**What MFI provides:**
- NBE microfinance license
- Float capital (Phase 1: 1,200,000 birr — see financials.md for calculation)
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
- MFI facility fee: ~1% per month on total float facility — separate fixed cost, not part of revenue share; negotiate both together

**Float account architecture:**
- MFI opens dedicated Telebirr business wallet as float account — one time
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

**Why approach MFIs only after system is built:** MFIs will ask detailed product, technical, and financial questions. GebiFi approaches only when the system, app, and documentation are complete enough to answer everything in the room. A half-built pitch to an MFI wastes the relationship.

---

## 2. Telebirr Partnership Strategy

Telebirr is the primary disbursement channel (57M+ users, workers already have it).

### Phase 1 — API Access

**⚠️ OPEN AND BLOCKING — see open-questions.md**

The exact API path for B2C disbursement (GebiFi sending money to individual Telebirr wallets) is unconfirmed. Physical visit to Ethio Telecom business center required before disbursement architecture can be finalized.

**During approval period:** Use the MFI partner's existing Telebirr business credentials. Add this explicitly to the MFI contract.

**Fallback if MFI also lacks Telebirr B2C access:** Bank transfer to worker's registered bank account. Slower but functional. Collect both Telebirr number AND bank account number at worker onboarding for this reason.

### Phase 2 — Full Partnership (12 months post-launch)

Telebirr is the preferred long-term infrastructure partner — potentially replacing the MFI arrangement entirely.

**GebiFi's pitch to Telebirr:**
> "Tila uses AI credit scoring with manual repayment — default risk exists. Our model uses employer payroll deduction — default is structurally impossible. We bring the employer channel and repayment guarantee you don't have. You bring infrastructure and float. Together we build the safest salary advance product in Ethiopia."

**Timeline:** Approach Telebirr after 12 months of live operation with clean repayment data. Need a full year of performance evidence to make the pitch credible.

---

## 3. Regulatory Position

GebiFi operates as a **technology vendor** under the MFI partner's NBE license.

**What makes this defensible:**
- GebiFi never holds float — MFI account holds it
- GebiFi never disburses directly — Telebirr disburses under MFI instruction
- GebiFi charges technology service fees — not financial product fees
- All financial product branding is under MFI name
- Every financial screen shows: "Financial services provided by [MFI Name], licensed by the National Bank of Ethiopia"

**Forbidden language (anywhere in app, website, contracts, marketing):**
- Loan, borrow, credit, interest, repay, lend, interest-free, advance against salary

**Required language:**
- Access, service fee, earned wages, salary deduction, early wage access, your money

**MFI license requirements (if ever pursued directly):**
- Minimum paid-up capital: 75 million birr (increased from 10M in January 2023)
- This is a Year 7–10 target at earliest, if ever
- More realistic path: Payment System Operator license (lower capital requirement) in Year 3–4

**Data privacy:**
- Ethiopian Computer Crime Proclamation and emerging data protection laws apply
- Salary data encrypted at rest (AES-256)
- All transmission over HTTPS only
- Worker data never shared with MFI at individual level — aggregate only
- HR data never visible to other employers
- Explicit worker consent required at onboarding
- GebiFi never collects: location, contacts, call logs, photos beyond ID upload

---

## 4. Key Contracts Needed

1. **MFI Partnership Agreement** — technology vendor relationship, float facility, revenue split, no exclusivity, 90-day exit notice, employer relationships belong to GebiFi, MFI Telebirr access terms
2. **Employer Partnership Agreement** — all clauses documented in employer-policies.md
3. **Employee Terms of Service** — fee disclosure, salary deduction consent, one device policy, final salary clause, daily accrual explanation
4. **Data Processing Agreement** — with each employer, covering employee data handling and deduction schedule data
5. **Authorization Letter Template** — director signs at onboarding, specifies employee count and gross salary authorization

---

## 5. Lawyer Review Checklist

All contracts must be reviewed by a qualified Ethiopian lawyer before any employer or MFI agreement is signed.

- [ ] Enforceability of deduction priority clause under Ethiopian Labor Law
- [ ] Enforceability of director-signed Excel as a binding data agreement
- [ ] Final salary deduction clause legality under Ethiopian Labor Law termination provisions
- [ ] Data Processing Agreement compliance with Ethiopian Computer Crime Proclamation
- [ ] Lending language audit — confirm no clause inadvertently classifies GebiFi as a lender
- [ ] MFI partnership agreement — technology vendor vs financial product provider distinction

**Legal review must happen before onboarding employer #2.** Employer #1 (pilot) may proceed on best-effort basis with the understanding that the agreement will be refined. All subsequent employers sign the lawyer-reviewed version.
