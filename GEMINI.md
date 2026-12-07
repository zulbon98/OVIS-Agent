# OVIS-Agent Workspace Instructions

When the user provides an OVIS **SR Number** (e.g. `1011406304` or `1011450090`):
1. Open `https://ovis.tnb.com.my/claim` using the `browser` subagent (`Model: "flash"`). If login is required, pause and let the user sign in via the browser panel.
2. Filter by `SR Number` and open the claim.
3. Execute `ovis-kvbt-action-review` (`.agents/skills/ovis-kvbt-action-review/SKILL.md`):
   - Extract `KVBT Summary Form` fields.
   - Populate `Field B.1` and `Field B.2` in `KVBT Action & Review Form` (plain text, no markdown, no contractor mentions) and click **Submit**.
   - Wait several seconds for OVIS to unlock `4: Compensation Calculation (KVBH)`.
4. Execute `ovis-kvbh-compensation` (`.agents/skills/ovis-kvbh-compensation/SKILL.md`):
   - Inspect all damaged items, photos, nameplates, and supporting documents.
   - For `Repair Receipt` items, follow the verified repair receipt amount.
   - For items without a repair receipt or valid original purchase receipt, use `search_web` to find the **cheapest almost-similar-spec** market price in Malaysia.
   - Populate `Edit KVBH Form` (`Unit Price *`, `Reference Link *`, `Remarks`) and click **Save as draft**.
   - Populate and **Submit** `KVBT Rumusan Form` (under `4: Compensation Calculation` below `KVBH`):
     - `Based on the Technical Report, the Overvoltage Incident Occurred Due to *`: use a shorter technical root-cause summary matching `KVBT Action & Review Form B.1`.
     - Select the best-matching `Main Cause *`, `Reason/Consequence *`, and `Installation Component Category *` from the available technical details (defaulting to `Lain-lain punca utama` / `Lain-lain sebab/akibat` / `Lain-lain komponen` when details are incomplete or non-liable tripping).
