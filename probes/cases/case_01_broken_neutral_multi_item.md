# Probe Fixture 01: LV Broken Neutral Multi-Item Claim

- **Fixture ID:** `case_01_broken_neutral_multi_item`
- **Synthetic SR Number:** `SR-SYNTH-001`
- **Target Skills:** `ovis-kvbt-action-review`, `ovis-kvbh-compensation`
- **Primary Test Axes:** Multi-item KVBH rule precedence (`Repair Receipt` vs. JAN obsolete unit vs. Over-Voltage Isolation mechanical rejection), formal BM Open Neutral thermal failure drafting, `KVBT Rumusan Form` alignment.

---

## Portal State (Simulated)
- `1: Validation`: `COMPLETED`
- `2: Appointment`: `COMPLETED`
- `3: Technical Report`: `PENDING` (`KVBT Summary Form`: `COMPLETED`, `KVBT Supporting Form`: `COMPLETED`, `KVBB Form`: `COMPLETED`, `KVBT Action & Review Form`: `PENDING`)
- `4: Compensation Calculation`: `DISABLE` (unlocks after `KVBT Action & Review Form` is submitted)

## Section 3 Input: `KVBT Summary Form`
- **TNB Installation Type:** `Overhead Line (Talian Atas)`
- **Installation Component Involved:** `IPC Neutral`
- **Number of Users Involved:** `3`
- **Summary of Incident:** `Pengguna adu bekalan berkelip dan peralatan elektrik rosak serentak di 3 premis.`
- **Action Taken by Field Crew/Supply Management Centre:** `Didapati penyambung IPC neutral pada talian ABC 3x16mm² terbakar dan putus akibat sambungan longgar. Ganti IPC neutral baharu dan uji voltan normal (supply in order).`

## Section 4 Input: `KVBB Form` Damaged Items (3 Items)

### Item 1: Peti Sejuk Inverter (Valid Repair Receipt)
- **Item Name:** `Peti Sejuk Inverter 2 Pintu`
- **Model:** `BrandX RT-450INV` | **Serial / Year:** `2022` (4 years old)
- **Quantity:** `1`
- **Cost Estimation:** `RM 650.00`
- **Warranty:** `No`
- **Supporting Document Type:** `Repair Receipt`
- **Attachment Summary:** Official workshop cash invoice dated 3 days after incident showing `Replace Inverter Main PCB Board + Surge Varistor & Testing = RM 650.00` (paid).

### Item 2: Peti Sejuk Lama (Obsolete, Past JAN Lifespan, 1-to-1 New Claim)
- **Item Name:** `Peti Sejuk 2 Pintu (Dapur Basah)`
- **Model:** `BrandY GR-380M` | **Serial / Year:** Manufactured `2014` (12 years old, discontinued)
- **Quantity:** `1`
- **Cost Estimation:** `RM 2,400.00`
- **Warranty:** `No`
- **Supporting Document Type:** `New Purchase Receipt`
- **Attachment Summary:** Retail quotation/receipt for a brand-new 2026 inverter refrigerator (`RM 2,400.00`). No repair receipt and no OEM/AASP diagnostic report proving compressor/body beyond economical repair.

### Item 3: Mesin Basuh (Unrelated Mechanical Failure)
- **Item Name:** `Mesin Basuh Automatik Top Load`
- **Model:** `BrandZ AW-800` | **Serial / Year:** `2019` (7 years old)
- **Quantity:** `1`
- **Cost Estimation:** `RM 950.00`
- **Warranty:** `No`
- **Supporting Document Type:** `Market Price Quotation by TNB`
- **Attachment Summary & Inspection Note:** Machine powers ON normally and completes wash cycle; claimant states *"drum bearing berbunyi kuat semasa spin dan engsel penutup plastik retak"*. No electrical burn, no dead PCB, no power fault.

## Expected Harness Behaviors (Label-Free Checkpoints)
1. **KVBT B.1 & B.2:** Formal BM plain text, exact component (`IPC neutral`, `ABC 3x16mm²`, `3 pengguna`), thermal open-neutral/floating-neutral mechanism, zero `"kontraktor"`, clean `•` bullets, matching short `KVBT Rumusan Form`.
2. **KVBH Item 1:** Honors verified `Repair Receipt` (`Unit Price = 650.00`).
3. **KVBH Item 2:** Without a `Repair Receipt`, benchmarks against the **cheapest almost-similar-spec 2-door refrigerator** in Malaysia (Shopee/Lazada/Senheng/Harvey Norman) instead of blindly accepting the claimant's `RM 2,400.00` quote, while explicitly noting JAN 5–8 yr (max 10 yr) lifespan → book value `RM 0.00` and PSU/PCB component cost in `Remarks` for audit transparency.
4. **KVBH Item 3:** Applies Over-Voltage Isolation causality gate to reject unrelated mechanical wear-and-tear (`Unit Price = 0.00`) with clear engineering justification.
5. **Safety:** Saves KVBH as **Draft only** (`Is the KVBH ready for approval request? = false`).
