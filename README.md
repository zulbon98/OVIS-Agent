# OVIS-Agent

TNB OVIS (Over-Voltage Incident Services) Antigravity agent skills & workspace instructions for automating **Section 3 (Technical Report - KVBT Action & Review Form)** and **Section 4 (Compensation Calculation - KVBH)**.

## Included Skills (`.agents/skills/`)

1. **`ovis-kvbt-action-review`**
   - Extracts incident data from `KVBT Summary Form` on the active OVIS claim (`Filter by -> SR Number`).
   - Generates formal technical incident justifications in Bahasa Melayu (`Field B.1` & `Field B.2`) following TNB Distribution Network engineering logic.
   - Populates and submits `KVBT Action & Review Form`, then waits for Section 4 (`KVBH`) to unlock.

2. **`ovis-kvbh-compensation`**
   - Evaluates damaged appliances under `Section 4: Compensation Calculation (KVBH)` using:
     - **Repair Receipt rule:** Follows the verified `Repair Receipt` amount when the customer has already paid for repair.
     - **Cheapest almost-similar-spec rule:** When no repair receipt or original purchase receipt is available, searches current Malaysian market prices (Shopee, Lazada, Senheng, Harvey Norman) for the cheapest equivalent-spec unit.
     - **Over-Voltage Isolation & Jabatan Audit Negara standards:** Verifies nameplate/era, component-level vs. full-unit claims, and Malaysian market pricing.
   - Populates `Edit KVBH Form` (`Unit Price *`, `Reference Link *`, `Remarks`) and saves as draft.

## Syncing to Another PC

```bash
git clone https://github.com/zulbon98/OVIS-Agent.git
```

Open the cloned `OVIS-Agent` folder as your workspace in Antigravity. All skills in `.agents/skills/` and instructions in `GEMINI.md` are discovered automatically.

> **Security Note:** Never commit OVIS passwords, session tokens, or personal credentials to this repository.
