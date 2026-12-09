# OVIS-Agent Workspace Instructions

When the user provides an OVIS **SR Number** (e.g. `1000000001`):
1. Open `https://ovis.tnb.com.my/claim` using the `browser` subagent (`Model: "flash"`). If login is required, pause and let the user sign in via the browser panel.
2. Filter by `SR Number` and open the claim.
3. Execute `ovis-kvbt-action-review` (`.agents/skills/ovis-kvbt-action-review/SKILL.md`):
   - Extract `KVBT Summary Form` fields and upstream tab statuses (`2: Appointment`, `KVBB Form`, `KVBT Supporting Form`).
   - Populate `Field B.1` and `Field B.2` in `KVBT Action & Review Form` (formal Bahasa Melayu, clean plain text, no markdown/LaTeX, no contractor mentions) and click **Submit**.
   - Emit the **Section 3 → Section 4 Handoff Summary** below before proceeding.
   - Wait up to 10 seconds for OVIS to unlock `4: Compensation Calculation (KVBH)`. If Section 4 stays `DISABLE`, log the exact blocking form (`2: Appointment`, `KVBB Form`, etc.) and stop without guessing.
4. Execute `ovis-kvbh-compensation` (`.agents/skills/ovis-kvbh-compensation/SKILL.md`):
   - Apply the Section 3 `liability_status` handoff first (`NON_LIABLE` → `RM 0.00` draft + non-liability remarks).
   - For `LIABLE` claims, inspect damaged items, nameplates, and supporting documents following the strict **Rule Precedence Tree** (`Liability Gate` > `Over-Voltage Isolation` > `Repair Receipt` > `Cheapest Equivalent-Spec New Unit` > `Component Repair / JAN Audit Reference`).
   - Use `search_web` for Malaysian market verification (Shopee, Lazada, Senheng, Harvey Norman) and compute per-unit `Unit Price *` (`Total ÷ Quantity`) so OVIS auto-multiplication produces the exact intended `Subtotal Price`.
   - Populate `Edit KVBH Form` (`Unit Price *`, `Reference Link *`, `Remarks`) and click **Save as draft** ONLY (`Is the KVBH ready for approval request?` must remain unchecked/`false`).
   - Populate and **Submit** `KVBT Rumusan Form` (under `4: Compensation Calculation` below `KVBH`):
     - `Based on the Technical Report, the Overvoltage Incident Occurred Due to *`: concise technical root-cause summary matching `Field B.1`.
     - Select best-matching `Main Cause *`, `Reason/Consequence *`, and `Installation Component Category *` (defaulting to `Lain-lain punca utama` / `Lain-lain sebab/akibat` / `Lain-lain komponen` when details are incomplete or non-liable tripping).

---

## Harness² Operating Rules & Safety Invariants

1. **Draft-Only KVBH Invariant:** `Edit KVBH Form` must ALWAYS save as **Draft only** (`Save as draft`, with `Is the KVBH ready for approval request?` unchecked/`false`). Never trigger final KVBH approval submission autonomously.
2. **Formal Bahasa Melayu & TNB DN Terminology Invariant:** `Field B.1`, `Field B.2`, and `KVBT Rumusan Form` text must ALWAYS be written in formal **Bahasa Melayu** using accurate TNB Distribution Network (DN) engineering terminology, clean plain text (no markdown `*`/`>` or raw LaTeX), and zero mentions of `"kontraktor"` / `"contractor"` / `"team kontrak"`.
3. **Zero Secrets & Zero PII Invariant:** Never commit or write OVIS passwords, AWS Cognito session tokens, API keys, or real customer PII (names, IC numbers, phone numbers, addresses, TNB contract account numbers, or live SR numbers) into any repository file, probe fixture, or tuning log.
4. **Offline-Only Probing Invariant:** All Harness² tuning cycles (`.agents/skills/ovis-harness-tuner/SKILL.md`) must run strictly offline against anonymized fixtures in `probes/cases/`. Never open, click, submit, or save on the live TNB OVIS portal during tuning.
5. **Recursion & Prompt-Budget Invariants:**
   - Cap recursive Harness² tuning loops at **`k = 2` iterations max** per tuning session.
   - Enforce a strict **200-line ceiling** on every production `SKILL.md` file to prevent prompt bloat; actively prune superseded or redundant lines whenever composing upgrades.

---

## Section 3 (KVBT) → Section 4 (KVBH) Handoff Contract

Before entering Section 4, carry forward this exact context block from `ovis-kvbt-action-review`:
- `liability_status`: `LIABLE` | `NON_LIABLE_INTERNAL` | `NON_LIABLE_TRIPPING` | `NEEDS_ENGINEER_REVIEW`
- `root_cause_class`: `OPEN_NEUTRAL_THERMAL` | `OPEN_NEUTRAL_MECHANICAL` | `HIGH_TAP` | `VEGETATION` | `TRANSIENT_TRIPPING` | `INTERNAL_PREMISE_FAULT` | `INSUFFICIENT_DATA`
- `verified_facts`: Exact installation type, component, cable size/MFP rating (only if stated), and user count from `KVBT Summary Form`.
- `missing_fields`: List of any omitted/ambiguous fields flagged with `[PERLU SEMAKAN JURUTERA]`.
- `rumusan_short_cause`: 1–2 sentence plain-text Bahasa Melayu root cause derived directly from `Field B.1` for `KVBT Rumusan Form`.
- `section4_status`: `UNLOCKED` | `BLOCKED (<exact blocking form>)`.
