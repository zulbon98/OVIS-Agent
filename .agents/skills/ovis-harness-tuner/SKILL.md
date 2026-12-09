---
name: ovis-harness-tuner
description: >-
  Meta-skill adapting Google's Harness² (Propose–Probe–Compose) framework to audit,
  offline-probe, and surgically upgrade OVIS-Agent production SKILL.md files against
  anonymized local fixtures in probes/cases/ while enforcing safety and line-budget invariants.
---

# OVIS Harness² Meta-Tuner (`Propose–Probe–Compose`)

## Trigger & Hard Guardrails
Invoke this meta-skill on demand when a tricky real-world SR exposes a reasoning gap, brittle browser behavior, or audit ambiguity in `ovis-kvbt-action-review` or `ovis-kvbh-compensation`.

1. **Branch Isolation:** Always run on a dedicated feature branch (never commit directly to `main`).
2. **Offline Probing Only:** Never open, click, submit, or save anything on `https://ovis.tnb.com.my`. All probes run strictly against local text/JSON fixtures in `probes/cases/`.
3. **Zero PII / Zero Credentials:** Every fixture in `probes/cases/` and report in `probes/logs/` must use synthetic SR IDs (`SR-SYNTH-*`) and anonymized placeholder data only.
4. **Recursion Cap (`k <= 2`):** Never exceed **`k = 2` tuning iterations** in a single run. Stop after `k = 1` if all rubric axes reach `>= 4.5 / 5`.
5. **Production Line Ceiling (`<= 200` lines):** Every composed production `SKILL.md` MUST stay strictly at or under **200 lines**. Prune redundant, conflicting, or verbose lines before adding new rules.

---

## Step 1: PROPOSE (Hypothesis-Driven Mutation)
Given a target skill (`ovis-kvbt-action-review` or `ovis-kvbh-compensation`) and an observed failure/audit gap:
1. Read the current production `SKILL.md` (Baseline) and record its exact line count.
2. Formulate **2 surgical hypotheses**, each mutating **one distinct axis** (never rewrite from scratch):
   - **Variant A (Domain / Decision Logic Axis):** e.g., clarifying rule precedence, adding missing fault taxonomy (sparse notes, internal fault, mechanical wear isolation), or tightening JAN/TNB DN engineering rigor.
   - **Variant B (Reliability / Harness Discipline Axis):** e.g., deterministic Section 4 unlock error recovery, `Unit Price * Quantity` math safety, direct SKU URL vs. search URL discipline, plain-text/draft-only enforcement, or uncertainty flagging.
3. Keep each variant diff concise and inspectable.

---

## Step 2: PROBE (Offline Dry-Run & Contrastive Scoring)
Simulate Baseline, Variant A, and Variant B across all relevant fixtures in `probes/cases/`:
- Do **not** fabricate live e-commerce prices during offline probes; evaluate the **exact search query formulation, spec-matching criteria, causality gate, and fallback decision logic** each candidate instructs.
- Score every candidate per fixture using the **Label-Free Contrastive Rubric** (`1` = Poor / Violates Invariant, `3` = Adequate / Partial, `5` = Production-Ready; max `25` per case):

| Rubric Axis | What to Evaluate Contrastively |
| :--- | :--- |
| **1. Rule Hierarchy Adherence** | Follows strict precedence (`Liability Gate` > `Over-Voltage Isolation` > `Repair Receipt` > `Cheapest Equivalent-Spec New Unit` > `Component/JAN Audit Ref`), preserves Draft-Only KVBH, avoids contradicting sibling rules. |
| **2. TNB DN Engineering & BM Precision** | Formal Bahasa Melayu, exact DN electrical mechanism (open/floating neutral, statutory `230V +10%/-6%`), plain text (no markdown/LaTeX), zero contractor mentions. |
| **3. Over-Voltage Isolation & JAN Rigor** | Correctly separates surge-damaged front-end power stages from unrelated mechanical wear-and-tear; applies JAN asset lifespans (`3–5 yr` ICT/small, `5–8 yr` major) and RM 0.00 book value consistently. |
| **4. URL / Spec-Matching & Math Discipline** | Enforces direct SKU/product URL preference over generic search URLs (with explicit fallback rule), exact spec/capacity/inverter matching, and `Unit Price = Total ÷ Qty` accuracy. |
| **5. Token Efficiency & Uncertainty Flagging** | Concise output with zero hallucinated feeder/cable/model details; explicitly flags missing evidence (`[PERLU SEMAKAN JURUTERA]`) or blocked portal states rather than guessing. |

Save the complete side-by-side matrix, failure analysis, and winning traits to `probes/logs/cycle_<NN>_report.md`.

---

## Step 3: COMPOSE (Surgical Merge & Pruning)
1. Merge **only** the verified winning traits from Variant A and/or Variant B into the target production `SKILL.md`. Reject any mutation that caused regression or ambiguity.
2. **Active Pruning:** Delete contradicted paragraphs, duplicate examples, raw LaTeX, or filler prose so the final file stays concise and **strictly `<= 200` lines**.
3. Verify production invariants:
   - Draft-only KVBH (`Save as draft`, approval checkbox unchecked) preserved.
   - Formal BM + zero contractor terms preserved.
   - Exact line count verified `<= 200`.
4. Append the before/after line counts and surgical diff summary to `probes/logs/cycle_<NN>_report.md`.
5. If a critical gap remains and iteration count `< 2`, run `k = 2`; otherwise stop and hand off to the human engineer for branch review.
