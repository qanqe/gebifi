# open-questions.md — Unresolved and Blocked Decisions

This file is the first thing any new Claude session or developer should read. Nothing in this file is decided. Do not build anything that depends on an unresolved item here without first resolving it.

---

## 🔴 BLOCKING — Cannot build or launch without these

### OQ-1: Telebirr B2C Disbursement Agreement
**Status:** Open. Physical visit to Ethio Telecom business center required.

**The question:** What API and agreement type does GebiFi use to send money from a business wallet to individual Telebirr wallets on demand?

**Context:** The public developer portal (developer.ethiotelecom.et) has no explicit B2C disbursement API. The Subscription Payment section has a `CreateDisburseOrder` endpoint but its direction (B2B pull vs B2C push) is ambiguous. Ethio Telecom's website lists a "Bulk Payment" enterprise service for salary disbursement — this may be the correct path but requires a business agreement, not a developer portal API key.

**Question to ask at Ethio Telecom business center:**
> "We need to send money from our business wallet to individual Telebirr wallets on demand, triggered by employee requests. Do we use the Bulk Payment enterprise agreement or a separate B2C API agreement? What is the pricing structure?"

**What depends on this answer:**
- OQ-2 (mandate system)
- OQ-3 (mandate expiry monitoring)
- OQ-4 (mandate signing in onboarding)
- OQ-5 (cancel mandate on termination)
- OQ-6 (auth token expiry handling)
- OQ-7 (merch_order_id idempotency)
- The entire disbursement architecture section of architecture.md

---

### OQ-2: Does GebiFi Use the Mandate/Subscription System?
**Status:** Paused pending OQ-1.

**The question:** The `CreateDisburseOrder` API requires a `mandate_contract_id`. If this is the disbursement path, every worker must sign a mandate at onboarding. If a different B2C API exists, the mandate system may be irrelevant.

**Depends on:** OQ-1 resolution.

---

### OQ-3: Mandate Expiry Monitoring and Renewal
**Status:** Paused pending OQ-1 and OQ-2.

**The question:** Telebirr mandate contracts have an `expiry_date`. When it expires, disbursements silently fail for that worker. GebiFi needs a monitoring and renewal flow.

**Proposed design (pending confirmation):**
- Backend monitors mandate expiry dates for all workers
- 30 days before expiry: in-app notification + SMS prompting worker to renew inside Telebirr app
- If not renewed before expiry: account goes read-only until mandate is re-signed
- HR is never involved — purely worker-facing

**Depends on:** OQ-1 and OQ-2 resolution.

---

### OQ-4: Mandate Signing Step in Worker Onboarding
**Status:** Paused pending OQ-1 and OQ-2.

**The question:** The Step 1 mandate signing API requires the worker to be inside the Telebirr app (`window.consumerapp`). If the mandate system is GebiFi's disbursement path, worker onboarding must include a deep-link step to Telebirr for mandate signing. Worker must have Telebirr installed before completing GebiFi onboarding.

**Proposed onboarding addition (pending confirmation):**
```
Worker verifies OTP
        ↓
GebiFi deep-links worker to Telebirr app
        ↓
Worker signs mandate inside Telebirr
        ↓
Callback returns mandate_contract_id to GebiFi
GebiFi stores mandate_contract_id permanently
        ↓
Device fingerprint captured → Account active
```

**Depends on:** OQ-1 and OQ-2 resolution.

---

### OQ-5: Cancel Mandate on Worker Termination
**Status:** Paused pending OQ-1 and OQ-2.

**The question:** If mandate system is used, the termination flow must include a cancel mandate API call after freezing the worker's account. Currently architecture.md termination flow does not include this.

**Depends on:** OQ-1 and OQ-2 resolution.

---

### OQ-6: Telebirr Auth Token Expiry Handling
**Status:** Paused pending OQ-1.

**The question:** The Telebirr Fabric Token expires after 1 hour. GebiFi's Laravel backend must cache the token and refresh it automatically before expiry. If a different API path is used, token handling may differ.

**Proposed design (pending confirmation):**
- Token fetched and cached in Redis on backend
- Before every disbursement API call: check token expiry
- If within 5 minutes of expiry: refresh before proceeding
- appSecret stored as environment variable, never in code or version control

**Depends on:** OQ-1 resolution.

---

### OQ-7: merch_order_id as Idempotency Anchor
**Status:** Paused pending OQ-1.

**The question:** If `CreateDisburseOrder` is the disbursement path, `merch_order_id` is the idempotency anchor — it must be stored on every disbursement record and used for deduplication. If a different API is used, the idempotency mechanism may differ.

**Depends on:** OQ-1 resolution.

---

### OQ-8: Employer Repayment Channel
**Status:** Partially open.

**The question:** Can NGO finance departments send monthly repayments via Telebirr business transfer, or do they require bank transfer?

**Context:** If employers can pay via Telebirr, the entire system is Telebirr-native on both sides. If not, GebiFi needs one bank account to receive employer repayments. This affects the float account architecture.

**Preferred direction:** Confirm with one finance contact at a target NGO before finalizing architecture.

---

## 🟡 OPEN — Needs decision before relevant build phase

### OQ-9: Africa's Talking SMS Delivery Rates
**Status:** Open. Verify before building any SMS-dependent flow.

Actual delivery rates on Ethiopian numbers must be tested. If unreliable, evaluate Infobip as alternative.

---

### OQ-10: React Native Biometric Library on Ethiopian Devices
**Status:** Open. Test before Phase 4 mobile build.

Test on Tecno, Infinix, Samsung Galaxy A series specifically — biometric behavior varies across manufacturers common in Ethiopia.

---

### OQ-11: Enforceability of Director-Signed Excel
**Status:** Open. Requires Ethiopian lawyer review.

Get legal opinion on whether the director-signed and stamped Excel constitutes a legally binding data agreement under Ethiopian law. Required before onboarding employer #2.

---

### OQ-12: Multi-MFI Ledger Architecture
**Status:** Deferred. Do not build yet.

Current design assumes one MFI partner. When second MFI is added, the ledger must account for multiple float sources. Plan for this in Phase 2 architecture but do not build in Phase 1.

---

## 🟢 DECIDED THIS SESSION — Documented, not open

| Item | Decision |
|------|----------|
| Telebirr webhook — 5 states | Completed→confirm; Pending/Paying→hold; Failure→reverse+retry; Expired→auto-retry (3 attempts, new transaction ID each); after 3 failures→reverse+notify worker |
| Phase 1 float facility size | 1,200,000 birr (300 employees, 80% advance rate, 50% of cap average, 20% reserve buffer) |
| Worker balance states | Available / Pending / Received — three states in app |
| Fee disclosure timing | Shown before worker confirms withdrawal, not after |
| Instant access tier | Phase 2 only. Removed from Phase 1 entirely |
| Company registration type | PLC — registered as technology services company |
| Float account location | Preferred: Telebirr business wallet (Telebirr-native). Bank account only if employer repayment cannot go via Telebirr — confirm with target NGO finance contact (OQ-8) |
| Disbursement model | Instant per-request (not daily batch) — worker requests, backend validates, Telebirr API called immediately |
| Daily accrual calculation | Server-side only — no money movement until worker requests |
