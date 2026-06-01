# employer-policies.md — Employer Contract Clauses and Operational Policies

This document defines every obligation, clause, and operational policy that governs the relationship between EarnEarly and its employer partners. Every clause here must be reviewed by an Ethiopian lawyer and included in the Employer Partnership Agreement before any employer goes live.

Read context.md and architecture.md before working with this document.

---

## 1. Deduction Priority Clause

**What it is:** The single most important clause in the employer agreement. It defines where EarnEarly sits in the employer's payroll deduction waterfall.

**The clause:**
> EarnEarly advance repayments shall be processed as the first payroll deduction following statutory obligations (income tax and employee pension contribution), taking priority over all other voluntary deductions including but not limited to credit union loan repayments, cooperative deductions, employer salary advances, and any other contractual deductions.

**Why it matters:** EarnEarly advances against protected net (gross minus tax and pension). All voluntary deductions sit below protected net in the real payroll. By securing priority position above voluntary deductions, EarnEarly ensures repayment even in months where the worker's gross is reduced. The only scenario where EarnEarly is not fully repaid is if gross drops so severely that even protected net is less than the advance — which requires a catastrophic salary reduction that is extremely rare in donor-funded NGOs.

**Payroll waterfall after this clause:**
```
1. Income tax               (mandatory — government)
2. Pension (7%)             (mandatory — government)
3. EarnEarly repayment      (first voluntary — contractually secured)
4. Credit union loans       (voluntary — below EarnEarly)
5. Other voluntary deductions
```

---

## 2. Remittance Timing

**The clause:**
> Employer shall transfer the total EarnEarly deduction amount to the EarnEarly designated bank account within two (2) business days of the payroll disbursement date.

**Supporting requirement:** HR must confirm the transfer in the EarnEarly HR dashboard by entering the bank transfer reference number on the same day the transfer is made.

**Late remittance:** EarnEarly does not charge late fees at the startup stage. The 20% float reserve absorbs payday delays. However, consistent late remittance (beyond 5 days) triggers a review of the employer account and may result in suspension of new advance access for that employer's workers.

---

## 3. Termination and Resignation Notification

**The clause:**
> Employer shall notify EarnEarly within twenty-four (24) hours of any employee termination, resignation, or involuntary separation, regardless of whether the employee holds an active advance at the time of separation.

**Why 24 hours, not longer:** EarnEarly needs to freeze the departed employee's account before their next advance request. A 5-day notification window is too slow — a terminated employee could take a new advance after their final salary has already been processed.

**What happens on notification:**
- EarnEarly freezes the worker's account immediately upon notification
- If an active advance exists: the advance is flagged as Final Settlement Pending
- Employer processes final salary with EarnEarly deduction first (after tax and pension)
- Employer remits final settlement advance amount to EarnEarly within 5 days of separation date

**What happens if employer does not notify:** EarnEarly discovers the separation when the payroll transfer is short. This is treated as a contract breach. Employer is liable for the full outstanding advance amount regardless of what was deducted.

---

## 4. Final Salary Deduction Clause

**The clause:**
> In the event of any employee separation (voluntary or involuntary), the employer shall deduct all outstanding EarnEarly advance amounts and accrued service fees from the employee's final salary, severance payment, or any other final settlement payment before disbursing the remainder to the employee. This deduction takes priority over all other deductions except statutory obligations.

**Why this clause is necessary:** EarnEarly's standard protection is payroll deduction. When employment ends, there is only one final paycheck. This clause ensures that final paycheck is treated the same as a regular payday deduction — EarnEarly gets repaid from the last salary before any other voluntary amount.

**If final settlement is insufficient:** Employer covers the shortfall and recovers from the employee internally. EarnEarly is not responsible for collecting from the departed employee directly. This is why EarnEarly is positioned as first voluntary deduction — to maximize the chance that final settlement covers the advance.

---

## 5. Salary Change Notification

**The clause:**
> Employer shall notify EarnEarly within twenty-four (24) hours of becoming aware of any change to an employee's gross salary, including salary increments, salary reductions, disciplinary deductions affecting gross pay, changes to fixed allowances included in the gross salary figure provided at onboarding, and any other change that affects the gross salary figure on record with EarnEarly.

**How notification is made:** HR submits the change through the EarnEarly HR portal deductions section. The change is not applied until the Director approves it in the Director portal. EarnEarly admin confirms before the new cap takes effect.

**When changes take effect:** All salary changes (up or down) take effect from the next pay cycle, not mid-cycle. An advance already taken in the current cycle is repaid at the current cycle's cap. The new cap applies from the following cycle.

---

## 6. Employer Salary Advance Prohibition

**The clause:**
> Employer shall not issue direct salary advances to any employee registered on the EarnEarly platform without first notifying EarnEarly in writing and receiving written acknowledgment. Any employer-issued advance that is not declared to EarnEarly creates an undisclosed competing deduction that reduces the net pay available for EarnEarly repayment, constituting a breach of this agreement.

**Why this matters:** If an employer gives a worker a direct advance of 5,000 birr in the same month EarnEarly gives an advance of 6,500 birr, both must be repaid from the same paycheck. The employer controls the deduction order. If the employer deducts their own advance before EarnEarly's, EarnEarly may not be repaid in full.

**At onboarding:** Any existing employer salary advances are declared in the onboarding Excel as a below-EarnEarly deduction and tracked in the HR portal.

**After onboarding:** Any new employer salary advance requires notification to EarnEarly before it is issued. EarnEarly reviews the worker's current advance exposure and either acknowledges or flags a conflict.

---

## 7. Shortfall Carry Rules

If the total payroll deduction for EarnEarly falls short of the outstanding advances in a given cycle (due to reduced gross, partial deduction, or other reasons):

**The clause:**
> In the event that the total EarnEarly deduction for any cycle is less than the outstanding advance amount, employer shall deduct and remit whatever amount is available after statutory deductions. The remaining shortfall shall carry to the following pay cycle and be treated as the first priority deduction in that cycle. The worker's advance access shall be frozen until the carried amount is fully recovered.

**Notification requirement:** If the employer knows before payday that a shortfall will occur (salary adjustment, suspended worker, etc.), they must notify EarnEarly via the HR portal at least 24 hours before the payroll is processed.

**Worker impact:** Worker's advance access is automatically frozen on payday if a shortfall is detected. Access resumes the following cycle once the carried amount is fully recovered.

---

## 8. Mid-Cycle Salary and Deduction Events

Employer must flag mid-cycle salary events through the HR portal. These events include:

| Event Type | Notification Required | Timing |
|-----------|----------------------|--------|
| Unpaid sick leave (significant — affecting monthly net) | Yes | Within 24 hours of confirmation |
| Disciplinary salary deduction | Yes | Within 24 hours of decision |
| New court-ordered garnishment | Yes | Within 24 hours of receiving court order |
| New credit union loan adding to payroll deductions | Yes | Within 24 hours of approval |
| Suspension without pay | Yes | Same day as suspension |
| Maternity leave (paid per Ethiopian Labor Law — 90 days) | No action needed | No impact on salary |
| Extended maternity leave beyond 90 days (unpaid portion) | Yes | Before extended leave begins |
| Salary increment | Yes — via portal, director approval required | Standard change flow |
| Salary reduction or demotion | Yes — via portal, director approval required | Standard change flow |

**How to flag:** HR portal → Employee section → Deductions → Submit event with amount and recurring/one-time designation → Director approves → EarnEarly admin confirms.

**Purpose:** EarnEarly uses these flags to adjust the worker's advance cap for the affected cycle or suspend advance access to prevent a shortfall. HR is not required to provide reasons — only the type and amount of the deduction.

---

## 9. Employee Suspension Controls

EarnEarly provides a suspension toggle in the HR portal for each employee. This is a one-click action — no reason, no form, no confirmation dialog.

**What the toggle does:**
- Active → Paused: immediately freezes the worker's advance access. Worker can see account history in read-only mode but cannot request advances.
- Paused → Active: immediately restores advance access for the current cycle if the worker still has accrual remaining.

**When to use it:**
- Employee under disciplinary investigation
- Employee on unpaid leave
- Employee in a dispute that may affect their salary
- Any situation where the employer anticipates that the month's net pay may be significantly reduced

**EarnEarly's commitment:** EarnEarly will not resume access for a suspended employee without HR actively toggling them back to Active. EarnEarly admin can also independently suspend any worker — this is communicated to HR.

---

## 10. Data Obligations

**Employer must:**
- Provide accurate gross salary and full deduction schedule at onboarding
- Update EarnEarly via the portal within 24 hours of any change to employee data
- Ensure only active employees are on the EarnEarly platform — remove departed employees promptly
- Sign a Data Processing Agreement before going live

**Employer must not:**
- Share EarnEarly employee data with third parties
- Use EarnEarly data for purposes other than payroll administration
- Allow unauthorized personnel to access the HR or Director portal

**EarnEarly's data commitments to employer:**
- Worker advance data is never shared with other employers
- Individual worker data is never shared with the MFI partner — aggregate only
- EarnEarly never contacts employees for commercial purposes unrelated to their advances
- All data held in AES-256 encrypted storage

---

## 11. Employer Onboarding and Exit

**Onboarding requirements before going live:**
1. Signed Employer Partnership Agreement (this document's clauses)
2. Signed Data Processing Agreement
3. Director authorization letter specifying employee count
4. Director-signed and stamped onboarding Excel (gross salary + full deduction schedule)
5. TIN verification completed by EarnEarly
6. EarnEarly independently verified organization via official phone number

**Exit terms:**
- Either party may exit with 60 days written notice
- All outstanding advances must be fully repaid before exit is complete
- Employer may not exit during an active cycle — exit takes effect at the end of the next completed payroll cycle after the 60-day notice period
- EarnEarly retains the right to suspend new advance access during the notice period if repayment risk is identified

**Breach and immediate suspension:**
EarnEarly may immediately suspend an employer's account (freeze all new advances) if:
- Payday transfer is more than 7 days late without explanation
- Employer fails to notify of a termination and EarnEarly discovers a gap
- Employer issued a direct salary advance to a worker without notification
- Fraudulent salary data is suspected

Suspension is lifted once the breach is remedied and EarnEarly admin clears the account.

---

## 12. Employer Guarantee (Phase 2 — Not Active in Phase 1)

This clause is documented for future implementation when EarnEarly has revenue track record and negotiating leverage with employers.

**The future clause:**
> In the event that payroll deduction recovers less than the full outstanding EarnEarly advance amount for any employee in any cycle, for any reason, the employer shall remit the full outstanding amount from employer funds and recover the shortfall from the employee through subsequent payroll cycles or other internal HR mechanisms.

**Why this is Phase 2, not Phase 1:** EarnEarly is entering the market without revenue history or brand leverage. Demanding employer financial guarantees at this stage will prevent onboarding. The deduction priority clause, shortfall carry rules, and reserve fund provide adequate protection for Phase 1 NGO employers where salary disruption is rare. This clause becomes negotiable once EarnEarly can demonstrate 12 months of clean repayment data.

---

## 13. Summary of Key Timelines

| Obligation | Timeline |
|-----------|---------|
| Termination/resignation notification | 24 hours |
| Salary change notification | 24 hours of becoming aware |
| New court garnishment notification | 24 hours of receiving order |
| Suspension without pay notification | Same day |
| Payday bank transfer | Within 2 business days of payroll date |
| Final settlement remittance (termination) | Within 5 days of separation date |
| Exit notice period | 60 days written notice |
| Response to EarnEarly audit request | Within 5 business days |

---

## 14. Clause Review Status

All clauses in this document must be reviewed by a qualified Ethiopian lawyer before any employer agreement is signed. Specific items requiring legal review:

- Enforceability of deduction priority clause under Ethiopian Labor Law
- Enforceability of director-signed Excel as a binding data agreement
- Final salary deduction clause legality under Ethiopian Labor Law termination provisions
- Data Processing Agreement compliance with Ethiopian Computer Crime Proclamation and emerging data protection regulations
- Lending language audit — confirm no clause inadvertently uses language that classifies EarnEarly as a lender

**Legal review must happen before onboarding employer #2.** Employer #1 (pilot) may proceed on best-effort basis with the understanding that the agreement will be refined. All subsequent employers sign the lawyer-reviewed version.
