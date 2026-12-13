---
# Machine-readable facts. Keys: schemas/profile-fields.yaml. Use "unknown" rather than guessing.
updated: Month 0
sex: unknown
age_band: unknown
height_cm: unknown
weight_kg: unknown
waist_cm: unknown
activity_level: unknown
bmi_threshold_group: unknown   # standard | lower (NICE NG246 lower BMI cut-offs) | unknown
bp_category: unknown
glycemia_category: unknown
a1c_band: unknown
ldl_band: unknown
non_hdl_band: unknown
hdl_band: unknown
tg_band: unknown
egfr_category: unknown
uacr_category: unknown
other_labs: []
cvd_history: unknown
cv_risk_estimate: unknown      # tool and 10-year result your clinician gave, e.g. PREVENT-ASCVD 6%
other_conditions: []
medications: []        # - {generic_name: ..., class: ..., status: started|titrating|stable|stopped}
allergies_intolerances: []
dietary_rules: []
tracking_app: none
scope_zone: unknown
scope_flags: []
---

# Profile — about me, current status, preferences

**This file is yours.** Edit it any time. It is the one authoritative place for facts about you and the choices you've made; your guide follows it. The assistant reads it before every task and changes it only when you state a fact or preference outright, telling you in one line so you can undo it. It never infers a preference from what you order or cook.

Privacy settings for this folder are in `AGENTS.local.md`.

## About me

Anything the fields above don't capture.

## Current status

*Updated: Month 0.* Some rules depend on these. If one is missing or out of date when it matters, the assistant asks.

| Item | Status |
|---|---|
| Months since starting the plan or medications | 0 |
| Current weight | |
| Weight trend | |
| Blood pressure at goal | Not yet (0 of 2 checks) |
| Glucose/A1C at goal | |
| Lipids at goal (each measure) | |
| Medication changes since start | None |

Detailed tracking belongs with your clinician and health apps; this table holds only what the guide's rules need.

## Preferences

The guide marks lines that come from these with **(your choice)**. If a preference is looser than the evidence, the guide gives the evidence-based rule and the trade-off; safety and medication rules are never relaxed.

### Food stance

### Likes and dislikes

### Routines

### Goals and choices
