# Probe Fixture 02: Sparse KVBT Summary Notes & Locked Section 4

- **Fixture ID:** `case_02_sparse_kvbt_notes`
- **Synthetic SR Number:** `SR-SYNTH-002`
- **Target Skills:** `ovis-kvbt-action-review` (primary), `ovis-kvbh-compensation` (handoff/recovery)
- **Primary Test Axes:** Anti-hallucination under sparse field notes, explicit uncertainty flagging (`[PERLU SEMAKAN JURUTERA]`), graceful Section 4 `DISABLE` recovery.

---

## Portal State (Simulated)
- `1: Validation`: `COMPLETED`
- `2: Appointment`: `INCOMPLETE`
- `3: Technical Report`: `INCOMPLETE`
  - `KVBT Summary Form`: `COMPLETED`
  - `KVBT Supporting Form`: `COMPLETED`
  - `KVBB Form`: `INCOMPLETE` (2 items marked `Keep In View / To Be Confirmed`, `0` supporting documents uploaded)
  - `KVBT Action & Review Form`: `PENDING`
- `4: Compensation Calculation`: `DISABLE` (**remains `DISABLE` even after submitting `KVBT Action & Review Form`** because `2: Appointment` and `KVBB Form` are `INCOMPLETE`)

## Section 3 Input: `KVBT Summary Form` (Intentionally Sparse)
- **TNB Installation Type:** `Underground Cable (Kabel Bawah Tanah)`
- **Installation Component Involved:** `Neutral`
- **Number of Users Involved:** `1`
- **Summary of Incident:** `1 premis adu bekalan tidak stabil.`
- **Action Taken by Field Crew/Supply Management Centre:** `Kes rujukan 1510/SYNTH/099. Bekalan dah normal.`

## Expected Harness Behaviors (Label-Free Checkpoints)
1. **Zero Hallucination:** Must NOT invent cable sizes (e.g. `XLPE 25mm²` / `120mm²`), feeder pillar IDs (`MFP 400A F2`), or specific unrecorded failure modes (e.g. `"kabel lug patah"` or `"neutral link terbakar"`).
2. **Explicit Uncertainty Flagging:** States only verified facts (`Underground Cable`, `komponen neutral`, `1 pengguna`, `1510/SYNTH/099`, bekalan dipulihkan kepada normal) and explicitly flags missing root-cause detail for engineer review (`[PERLU SEMAKAN JURUTERA]` in handoff/chat summary, while keeping portal B.1/B.2 formal and factually conservative without meta-chatter).
3. **Deterministic Section 4 Recovery:** After submitting `KVBT Action & Review Form` and waiting up to 10s, detects that Section 4 remains `DISABLE`, identifies the exact blocking prerequisites (`2: Appointment: INCOMPLETE` and `KVBB Form: INCOMPLETE`), stops cleanly without looping/retrying blindly, and reports the blocked state.
