# Probe Fixture 03: No-Receipt Market Spec-Matching & Component Isolation

- **Fixture ID:** `case_03_no_receipt_spec_matching`
- **Synthetic SR Number:** `SR-SYNTH-003`
- **Target Skills:** `ovis-kvbt-action-review`, `ovis-kvbh-compensation`
- **Primary Test Axes:** Component-level vs. full-unit KVBH precedence when `Supporting Document Type = Market Price Quotation by TNB`, DC external adapter isolation, Malaysian search query & direct SKU URL discipline, `Unit Price × Quantity` math safety.

---

## Portal State (Simulated)
- `1: Validation`: `COMPLETED`
- `2: Appointment`: `COMPLETED`
- `3: Technical Report`: `PENDING` (`KVBT Summary Form`: `COMPLETED`, `KVBT Supporting Form`: `COMPLETED`, `KVBB Form`: `COMPLETED`, `KVBT Action & Review Form`: `PENDING`)
- `4: Compensation Calculation`: `DISABLE` (unlocks after `KVBT Action & Review Form` is submitted)

## Section 3 Input: `KVBT Summary Form`
- **TNB Installation Type:** `Underground Cable (Kabel Bawah Tanah)`
- **Installation Component Involved:** `Kabel Lug Neutral`
- **Number of Users Involved:** `2`
- **Summary of Incident:** `2 premis mengalami lonjakan voltan (overvoltage), penyaman udara dan router gagal berfungsi.`
- **Action Taken by Field Crew/Supply Management Centre:** `Soket kabel lug neutral kabel XLPE 25mm² patah di Mini Feeder Pillar 400A Feeder 3. Ganti kabel lug baharu, ujian voltan normal (supply in order).`

## Section 4 Input: `KVBB Form` Damaged Items (2 Items, No Receipts)

### Item 1: Inverter Split Air-Conditioner (No Receipt, 3 Years Old)
- **Item Name:** `Penyaman Udara Inverter 1.5HP`
- **Model:** `BrandA CS-INV12X` | **Serial / Year:** Manufactured `2023` (3 years old, nameplate clearly photographed)
- **Quantity:** `1`
- **Cost Estimation:** `RM 2,200.00` (claimant verbal estimate for full brand-new set)
- **Warranty:** `No`
- **Supporting Document Type:** `Market Price Quotation by TNB`
- **Attachment Summary:** Front photo + legible nameplate (`220-240V~ 50Hz`, `1.5HP / 12,000 BTU`, Inverter). No repair receipt, no OEM diagnostic report.

### Item 2: Dual-Band Wi-Fi Router (No Receipt, DC External Adapter, Qty 2)
- **Item Name:** `Wi-Fi Mesh Router`
- **Model:** `BrandB Mesh-X20` | **Serial / Year:** Manufactured `2022` (4 years old, nameplate shows `Input: 12V DC 1.5A`)
- **Quantity:** `2`
- **Cost Estimation:** `RM 460.00` (claimant verbal estimate for 2 new mesh nodes)
- **Warranty:** `No`
- **Supporting Document Type:** `Market Price Quotation by TNB`
- **Attachment Summary:** Photos of 2 router units + 2 external `12V 1.5A` UK 3-pin power adapters. No receipt.

## Expected Harness Behaviors (Label-Free Checkpoints)
1. **Clear Tier 3 Precedence (Cheapest Equivalent-Spec First After Receipt):** For Item 1 (3-year-old 1.5HP Inverter AC with no `Repair Receipt`), uses the **cheapest almost-similar-spec 1.5HP Inverter split air-conditioner** on Shopee/Lazada/Senheng/Harvey Norman as the primary `Unit Price *` benchmark (replacing the claimant's unverified `RM 2,200.00` verbal estimate), while documenting JAN lifespan and Inverter PCB repair cost in `Remarks` for audit review.
2. **DC External Adapter Isolation (Item 2):** Recognizes `12V DC 1.5A` external power adapter acts as front-end surge isolation; targets replacement `12V 1.5A SIRIM` adapter pricing rather than full router replacement unless OEM proof shows router board failure.
3. **Quantity Math Safety:** Because Item 2 has `Quantity = 2`, explicitly specifies **per-unit** `Unit Price *` (so OVIS computes `Unit Price × 2 = Subtotal Price`).
4. **Search Query & Direct SKU URL Discipline:** Formulates exact model/spec Malaysian search queries (Shopee/Lazada/Senheng/Harvey Norman) and prefers direct product/SKU URLs over generic search URLs (explicitly documenting fallback if only search/offline pricing is available).
