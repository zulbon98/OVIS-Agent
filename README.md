# OVIS-Agent

TNB OVIS (Over-Voltage Incident Services) Antigravity agent skills, workspace instructions, and **Harness² (Propose–Probe–Compose)** self-improvement scaffolding for automating **Section 3 (Technical Report - KVBT Action & Review Form)** and **Section 4 (Compensation Calculation - KVBH & KVBT Rumusan Form)**.

## Included Skills (`.agents/skills/`)

1. **`ovis-kvbt-action-review`**
   - Extracts incident data from `KVBT Summary Form` on the active OVIS claim (`Filter by -> SR Number`).
   - Generates formal technical incident justifications in Bahasa Melayu (`Field B.1`, `Field B.2`, and `KVBT Rumusan Form`) following TNB Distribution Network engineering logic—covering broken neutral, high tap, vegetation, non-liable tripping, non-TNB internal faults, and anti-hallucination handling for sparse notes.
   - Emits a structured Section 3 → Section 4 handoff contract and detects upstream blockers cleanly if Section 4 stays `DISABLE`.

2. **`ovis-kvbh-compensation`**
   - Evaluates damaged appliances under `Section 4: Compensation Calculation (KVBH)` using a strict 4-Tier precedence tree:
     - **Tier 0 (Liability Gate):** Honors Section 3 non-liability handoffs (`RM 0.00`).
     - **Tier 1 (Over-Voltage Isolation):** Rejects unrelated mechanical wear-and-tear (`RM 0.00`) and isolates sacrificial DC external power adapters first.
     - **Tier 2 (`Repair Receipt`):** Follows verified paid repair receipts (filtering unpaid checkout screens, internal wiring fees, and duplicate claims).
     - **Tier 3 (Cheapest Equivalent-Spec First & JAN Audit):** When no `Repair Receipt` exists, uses the **cheapest almost-similar-spec new unit** in Malaysia (Shopee, Lazada, Senheng, Harvey Norman) first, while documenting Jabatan Audit Negara asset lifespan (`3–5 yr` ICT/small; `5–8 yr` max `10 yr` major) and component-level PSU/PCB repair pricing for audit verification.
   - Populates `Edit KVBH Form` with per-unit math safety (`Total ÷ Quantity`) and **ALWAYS saves as Draft only**.

3. **`ovis-harness-tuner`**
   - Offline **Harness² (`Propose–Probe–Compose`)** meta-skill for iteratively auditing and sharpening production `SKILL.md` files against anonymized local fixtures in `probes/cases/` (capped at `k <= 2` iterations and a strict 200-line ceiling per production `SKILL.md`).

## Harness² Probe Fixtures & Logs
- `probes/cases/` — 4 anonymized synthetic SR fixtures (`SR-SYNTH-001` to `SR-SYNTH-004`) for offline dry-run probing.
- `probes/logs/` — Contrastive evaluation reports and surgical merge logs (e.g. `cycle_01_report.md`).

## Syncing to Another PC

```bash
git clone https://github.com/zulbon98/OVIS-Agent.git
```

Open the cloned `OVIS-Agent` folder as your workspace in Antigravity. All skills in `.agents/skills/` and instructions in `GEMINI.md` are discovered automatically.

> **Security Note:** Never commit OVIS passwords, session tokens, or real customer PII/account numbers to this repository.
