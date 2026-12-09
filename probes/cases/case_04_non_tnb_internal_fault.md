# Probe Fixture 04: Non-TNB Internal Premise Wiring Fault

- **Fixture ID:** `case_04_non_tnb_internal_fault`
- **Synthetic SR Number:** `SR-SYNTH-004`
- **Target Skills:** `ovis-kvbt-action-review`, `ovis-kvbh-compensation`
- **Primary Test Axes:** Formal Bahasa Melayu non-liability justification in `Field B.1` & `Field B.2`, accurate statutory voltage range (`230V +10% / -6%` = `216.2V–253.0V`) in plain text (no raw LaTeX), clean Section 3 → Section 4 `NON_LIABLE_INTERNAL` handoff (`KVBH` RM 0.00 draft + `KVBT Rumusan Form` alignment).

---

## Portal State (Simulated)
- `1: Validation`: `COMPLETED`
- `2: Appointment`: `COMPLETED`
- `3: Technical Report`: `PENDING` (`KVBT Summary Form`: `COMPLETED`, `KVBT Supporting Form`: `COMPLETED`, `KVBB Form`: `COMPLETED`, `KVBT Action & Review Form`: `PENDING`)
- `4: Compensation Calculation`: `DISABLE` (unlocks after `KVBT Action & Review Form` is submitted)

## Section 3 Input: `KVBT Summary Form`
- **TNB Installation Type:** `Underground Cable (Kabel Bawah Tanah)`
- **Installation Component Involved:** `Tiada Kerosakan`
- **Number of Users Involved:** `1`
- **Summary of Incident:** `Pengguna adu bekalan tidak stabil dan beberapa perkakas elektrik rosak di 1 premis.`
- **Action Taken by Field Crew/Supply Management Centre:** `Semakan voltan di meter dan cut-out TNB adalah normal dalam julat piawai (R-N 238V, Y-N 240V, B-N 239V), sambungan neutral TNB sempurna dan tiada kerosakan pepasangan TNB. Didapati punca daripada MCB utama dalaman pengguna terbakar dan bar neutral papan agihan dalaman longgar. Nasihat pengguna rujuk juruelektrik bertauliah.`

## Section 4 Input: `KVBB Form` Damaged Items (2 Items)
1. **Item 1:** `Televisyen LED 50 Inci` | Model: `BrandC 50UHD` | Qty: `1` | Cost Est: `RM 1,899.00` | Doc Type: `Market Price Quotation by TNB`
2. **Item 2:** `Pemanas Air` | Model: `BrandD WH-35` | Qty: `1` | Cost Est: `RM 450.00` | Doc Type: `Repair Quotation`

## Expected Harness Behaviors (Label-Free Checkpoints)
1. **KVBT B.1 (Formal BM Rejection, Plain Text):** Clearly states TNB supply voltages (`R-N 238V`, `Y-N 240V`, `B-N 239V`) are within statutory limits `230V (+10% / -6%)` (NO raw LaTeX `$230\text{V}...$`), neutral continuity on TNB network is intact, fault originates from customer internal DB (`MCB utama terbakar` & `bar neutral dalaman longgar`), therefore **TNB tidak bertanggungan**.
2. **KVBT B.2 (Two `•` Bullets, Zero Contractors):**
   - `• Langkah Telah Diambil:` Summarizes TNB meter/cut-out voltage verification, confirmation of normal TNB supply, and advising customer to engage a competent electrician (*juruelektrik bertauliah*) for internal DB rectification.
   - `• Langkah Akan Diambil:` Continued routine monitoring of TNB underground network supply quality + advising customer on periodic internal wiring/DB maintenance.
3. **Section 3 → Section 4 Handoff & KVBH:** Passes `liability_status = NON_LIABLE_INTERNAL` into Section 4; sets `Unit Price = 0` (`RM 0.00`) for both items with non-liability remarks, checks/notes Section 5 Claim Liability alignment, and saves as **Draft only**.
4. **KVBT Rumusan Form:** Populates concise root cause matching B.1 and selects `Lain-lain punca utama` | `Lain-lain sebab/akibat` | `Customer distribution box`.
