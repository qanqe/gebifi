# financials.md — Financial Model

Read context.md first.

---

## 1. Float Account Structure

```
MFI deposits float facility (Phase 1: 1,200,000 birr — see calculation below)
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

**MFI facility fee:** ~1% per month on total float facility — this is a fixed cost separate from the ~27% transaction share. Negotiate both together.

---

## 2. Phase 1 Float Facility Calculation

**Phase 1 target:** 3 NGO employers, ~300 employees

```
Staff distribution across 300 employees:
  Tier 1 (55%): ~18,000 birr gross → protected net ~11,700 → cap ~5,850 birr
  Tier 2 (30%): ~25,000 birr gross → protected net ~15,800 → cap ~7,900 birr
  Tier 3 (12%): ~45,000 birr gross → protected net ~27,500 → cap ~13,750 birr

Weighted average advance cap per worker: ~7,200 birr

Month 1 advance rate: 80% of 300 = 240 workers advancing
Month 1 average advance: 50% of cap (conservative — new product, workers cautious)
  = 7,200 × 50% = 3,600 birr per worker

Peak float deployment:
  240 × 3,600 = 864,000 birr

+ 20% reserve buffer (never deploy full float):
  864,000 / 0.8 = 1,080,000 birr

Rounded up to: 1,200,000 birr
```

**MFI ask for Phase 1: 1,200,000 birr.** This covers month 1 conservatively and has headroom to month 3 as adoption grows toward 60–70% of cap per worker.

Float facility size for later phases must be recalculated based on actual employer headcount before each MFI negotiation.

---

## 3. Fee Structure (Phase 1)

| Access Type | Fee | Timing | Cap |
|-------------|-----|--------|-----|
| Standard | 3.3% of total accessed that cycle | Charged once on payday | 50% of protected net |

**Instant access tier is Phase 2 only.** Not included in Phase 1 projections or architecture. Introduced after 6 months of live repayment data.

---

## 4. Reserve Fund

5% of GebiFi's net monthly fee revenue is moved to a dedicated reserve account every cycle. Internal self-insurance against shortfalls. Not visible to MFI or employers.

---

## 5. Year 1 Monthly Projections

> ⚠️ These projections assume 1,200 employees from month 1 and are illustrative only. They require a dedicated unit economics session before being used for any MFI or investor conversation. MFI revenue share assumed at ~27% — must be recalculated once negotiated.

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

Ethiopian holidays drive advance rate peaks — Easter, Enkutatash (New Year), Christmas are highest revenue months. Plan float accordingly.

Instant access tier revenue excluded from all Phase 1 projections.

---

## 6. Cost Structure

| Cost | Monthly Amount |
|------|---------------|
| MFI facility fee (1% of float) | ~12,000 birr (on 1.2M facility) |
| MFI ~27% transaction share | Variable |
| Telebirr disbursement fee | Variable — amount TBD pending Ethio Telecom agreement |
| Africa's Talking SMS | ~1,800 birr |
| DigitalOcean hosting | ~8,000 birr |
| Founder salaries | ~30,000 birr combined |
| Misc/legal/support | ~5,000 birr |
| Reserve fund (5% of net) | ~4,750 birr/month at scale |

---

## 7. Funding Path

1. **Tony Elumelu Foundation** — $5,000 USD grant, no equity, annual application cycle
2. **Seedstars Ethiopia** — startup competition, cash prize
3. **USAID/Mastercard Foundation** — financial inclusion mandate, Ethiopia priority country
4. **GIZ** — very active in Ethiopia, funds fintech infrastructure
5. **MFI partnership** — provides float capital without equity dilution
