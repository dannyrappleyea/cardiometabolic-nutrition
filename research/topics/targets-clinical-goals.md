---
id: targets-clinical-goals
title: The numbers diet is trying to move, and how to measure them
description: The BP, glucose, lipid, body-size and kidney goals, how to measure them, and when to recheck
status: draft
version: 1
confidence: moderate
reviewed: 2026-12
next_check: 2027-06
human_review: not-yet
depends_on: []
refers_to: [nutrient-sodium, nutrient-potassium-salt-substitutes, weight-loss-and-maintenance, beverage-alcohol, medication-blood-pressure-interactions, medication-glucose-lowering-interactions, medication-lipid-lowering-interactions, supplement-vitamins-minerals, condition-kidney-function-diet]
personalization_inputs: [sex, age_band, height_cm, weight_kg, waist_cm, activity_level, bmi_threshold_group, bp_category, bp_at_goal, glycemia_category, a1c_band, ldl_band, non_hdl_band, tg_band, lipids_at_goal, egfr_category, uacr_category, cvd_history, cv_risk_estimate, other_conditions, medications, months_since_start, weight_trend]
sources_decisive:
  - esc-elevated-bp-hypertension-guideline-2024
  - nice-hypertension-ng136-2026
  - hypertension-canada-primary-care-guideline-2025
  - ada-standards-diagnosis-classification-2026
  - ada-standards-glycemic-goals-2026
  - nice-type-2-diabetes-ng28-2026
  - ada-standards-cvd-risk-management-2026
  - esc-eas-dyslipidaemias-guideline-2019
  - nice-cvd-risk-lipid-modification-ng238-2023
  - esc-cvd-prevention-guideline-2021
  - nice-overweight-obesity-management-ng246-2025
  - kdigo-ckd-guideline-2024
  - nasem-dri-energy-2023
  - nasem-dri-sodium-potassium-2019
  - fda-label-zestril-lisinopril-2025
sources_background:
  - aha-acc-high-blood-pressure-guideline-2025
  - aha-hbp-guideline-top-things-2025
  - aha-high-bp-top-10-2025
  - ama-new-bp-guideline-five-things-2025
  - aha-prevent-bp-risk-assessment-news-2025
  - aha-acc-dyslipidemia-guideline-2026
  - uic-dig-dyslipidemia-guideline-faq-2026
  - sabouret-acc-aha-dyslipidemia-transatlantic-review-2026
  - esc-eas-dyslipidaemias-focused-update-2025
  - esc-dyslipidaemia-update-cardiopractice-2025
  - khan-prevent-equations-2024
  - nordestgaard-nonfasting-lipids-consensus-2016
  - huang-sodium-dose-duration-bp-meta-analysis-2020
  - roerecke-alcohol-reduction-bp-meta-analysis-2017
  - ada-standards-prevention-delay-diabetes-2026
  - ada-standards-positive-health-behaviors-2026
  - ada-standards-ckd-risk-management-2026
  - nice-type-2-diabetes-prevention-ph38-2017
  - fda-label-aldactone-spironolactone-2025
  - fda-label-cozaar-losartan-2026
  - fda-label-kerendia-finerenone-2026
  - fda-label-hydrochlorothiazide-tablets-2026
  - fda-label-fortamet-metformin-er-2026
  - fda-label-jardiance-empagliflozin-boehringer-2026
  - fda-label-lipitor-atorvastatin-2024
  - acc-dyslipidemia-guideline-journal-scan-2026
  - anderson-primary-prevention-statin-2026-guideline-2026
---

# The numbers diet is trying to move, and how to measure them

> Educational research for the cohort in `SCOPE.md`, not medical advice.

## Bottom line

| Rule | What the evidence supports | Confidence | Applies when |
|---|---|---|---|
| `targets-clinical-goals.1` | Judge blood pressure (BP) by an average of properly taken readings, confirmed outside the clinic. A home average of 135/85 mmHg or more corresponds to a clinic reading of 140/90. For home checks: a validated upper-arm cuff, two readings 1–2 minutes apart, morning and evening, for 4–7 days, averaged (NICE drops day 1). Don't rely on cuffless devices or smartwatches | high | Everyone in the cohort |
| `targets-clinical-goals.2` | For most treated adults in the cohort the BP goal is a clinic systolic below 130 mmHg (US and Canada: below 130/80; ESC: 120–129). NICE sets below 140/90 clinic, below 135/85 at home. Which goal applies is the clinician's call | moderate | Core cohort under 80; see cautions |
| `targets-clinical-goals.3` | Prediabetes is an A1C of 5.7–6.4% in US criteria (6.0–6.4% in NICE). In type 2 diabetes without medicines that cause low blood sugar, the usual A1C goal is below 7%, and about 6.5% when it can be reached without hypoglycemia | high | People with prediabetes or type 2 diabetes |
| `targets-clinical-goals.4` | If A1C may be misleading (anemia, recent blood loss or transfusion, kidney failure, some hemoglobin variants, G6PD deficiency), judge glucose by plasma glucose, fructosamine or continuous glucose readings instead | high | Anyone with these conditions |
| `targets-clinical-goals.5` | LDL cholesterol (LDL-C) goals depend on estimated risk. Lower-risk primary prevention: below about 100 mg/dL (2.6 mmol/L). Higher risk, including many people with diabetes: below 70 mg/dL (1.8 mmol/L). The non-HDL-C goal is about 30 mg/dL above the LDL-C goal. NICE instead aims for a fall of over 40% in non-HDL-C on a statin | moderate | Primary prevention; see hooks for risk |
| `targets-clinical-goals.6` | A non-fasting lipid panel is fine for routine checks. Triglycerides below 150 mg/dL fasting (175 non-fasting) mark lower risk. A fasting repeat is used when triglycerides are very high, and 500 mg/dL or more needs a different approach (SCOPE §5) | high | Everyone with a lipid panel |
| `targets-clinical-goals.7` | Risk tools (PREVENT in the US, SCORE2 in Europe, QRISK3 in the UK) decide which BP and LDL-C goal applies, not what to eat. Diabetes, chronic kidney disease (CKD) or established cardiovascular disease usually put a person in a higher-risk group without a calculator | moderate | Primary prevention |
| `targets-clinical-goals.8` | Body size: BMI 25–29.9 is overweight and 30 or more obesity, with cut-offs 2.5 units lower (23 and 27.5) for the groups NICE lists. Keep waist below half of height (waist-to-height ratio under 0.5). In the cohort, losing 5–10% of body weight is the usual first goal | high | Core cohort |
| `targets-clinical-goals.9` | Expect modest changes from each diet lever. About 1 mmHg lower BP per kg lost. About 1 mmHg systolic per 1.15 g/day less sodium, more at higher BP. 5–10% lower LDL-C per major lipid measure. 5–7% weight loss cut diabetes onset by more than half in prevention trials. Several levers together add up | moderate | Core cohort |
| `targets-clinical-goals.10` | Recheck after a diet change at about these points. Home BP: after several weeks, with a decision at 3–6 months. Lipids: after 4–12 weeks (NICE: 2–3 months). A1C: about every 3 months until stable, then every 6 months. Prediabetes: test yearly | moderate | Core cohort |
| `targets-clinical-goals.11` | Some cohort medicines need blood tests that diet can affect. ACE inhibitors, ARBs, spironolactone and finerenone: potassium and kidney function (eGFR) after starting and periodically. Thiazides: electrolytes. Metformin: eGFR at least yearly, vitamin B12 every 2–3 years. In type 2 diabetes, eGFR and urine albumin (UACR) at least yearly | high | People taking these medicines; see medication topics |
| `targets-clinical-goals.12` | Energy needs fall with age, rise with height, weight and activity, and vary widely between people. Treat a predicted figure as a starting estimate and use the weight trend as the real check. Reference intakes the nutrient topics build on: sodium below 2,300 mg/day (adequate intake 1,500 mg); potassium adequate intake 3,400 mg (men) and 2,600 mg (women) from food | moderate | Core cohort; potassium cautions in rule .11 |

Measure well (.1, .4, .6), know which goal applies (.2, .3, .5, .7, .8), expect realistic changes (.9), recheck on schedule (.10) and keep medicine-related tests in view (.11). Rule .12 anchors the nutrient topics.

## In plain terms

Diet for this cohort aims at a handful of numbers. **Blood pressure** is written as systolic over diastolic in mmHg. **A1C** is the share of hemoglobin carrying glucose, which reflects average blood sugar. **Lipids** include LDL cholesterol (LDL-C), HDL cholesterol, **non-HDL cholesterol** (total minus HDL, covering all the cholesterol-carrying particles that build plaque) and triglycerides. **Body size** is measured as BMI (weight in kg divided by height in metres squared) and waist size. Kidney health uses **eGFR**, an estimate of filtering capacity, and **UACR**, the urine albumin-to-creatinine ratio, which shows protein leaking into urine.

The same reading can carry a different category and goal under US, European and UK guidelines. That is convention, not a disagreement that lower numbers help. **Primary prevention** means preventing a first heart attack or stroke.

## What the evidence shows

### Categories and goals, and where guidelines differ

**Blood pressure.** The US 2025 AHA/ACC guideline, as summarized by its issuing bodies, keeps four categories: normal below 120/80, elevated 120–129 with diastolic below 80, stage 1 at 130–139 or 80–89, and stage 2 at 140 or 90 or more [@aha-hbp-guideline-top-things-2025]. Its goal is below 130/80 for all adults [@aha-hbp-guideline-top-things-2025]. Hypertension Canada also defines hypertension from 130/80 and aims for a systolic below 130 [@hypertension-canada-primary-care-guideline-2025]. The ESC 2024 guideline calls 120–139/70–89 "elevated" and starts hypertension at 140/90 [@esc-elevated-bp-hypertension-guideline-2024]. Its treated systolic target is 120–129 for most adults (Class I) [@esc-elevated-bp-hypertension-guideline-2024]. NICE uses 140/90 in clinic and aims for below 140/90 under age 80 [@nice-hypertension-ng136-2026]. In diabetes, ADA sets the goal below 130/80 and encourages a systolic below 120 at high cardiovascular or kidney risk [@ada-standards-cvd-risk-management-2026]. The full text of the US 2025 guideline could not be opened, so its US positions come from summaries by the issuing bodies [@aha-acc-high-blood-pressure-guideline-2025].

**Glucose.** ADA defines prediabetes as an A1C of 5.7–6.4%, fasting glucose of 100–125 mg/dL or a 2-hour glucose tolerance result of 140–199 mg/dL. Diabetes starts at an A1C of 6.5% or fasting glucose of 126 [@ada-standards-diagnosis-classification-2026]. NICE uses a narrower high-risk band of 6.0–6.4% [@nice-type-2-diabetes-prevention-ph38-2017]. For treated type 2 diabetes, ADA suggests below 7% for many adults and below 6.5% for some when it's safe [@ada-standards-glycemic-goals-2026]. NICE aims for 6.5% (48 mmol/mol) on diet or medicines that don't cause hypoglycemia, and 7.0% with medicines that do [@nice-type-2-diabetes-ng28-2026].

**Lipids.** The ESC/EAS goals by risk are LDL-C below 116 mg/dL (low), 100 (moderate), 70 with a 50% cut (high) and 55 with a 50% cut (very high). The matching secondary goals for non-HDL-C are 130, 100 and 85, and there is no triglyceride goal [@esc-eas-dyslipidaemias-guideline-2019]. The 2025 ESC/EAS update keeps these goals [@esc-eas-dyslipidaemias-focused-update-2025]. Secondary reports of the 2026 US guideline give goals of LDL-C below 100 and non-HDL-C below 130 below 10% risk, and below 70 and 100 at 10% or more [@uic-dig-dyslipidemia-guideline-faq-2026] [@sabouret-acc-aha-dyslipidemia-transatlantic-review-2026]. The guideline text itself was unreachable [@aha-acc-dyslipidemia-guideline-2026]. ADA sets LDL-C below 70 for adults 40–75 with diabetes at higher risk [@ada-standards-cvd-risk-management-2026]. NICE sets no absolute primary-prevention goal; on a statin it aims for a non-HDL-C fall of over 40% [@nice-cvd-risk-lipid-modification-ng238-2023]. ADA treats triglycerides of 150 or more (fasting), or over 175 non-fasting, as raised; at 500 or more it seeks causes and medicine to lower pancreatitis risk [@ada-standards-cvd-risk-management-2026].

**Body size.** NICE classes BMI 25–29.9 as overweight and 30 or more as obesity. For people of South Asian, Chinese, other Asian, Middle Eastern, Black African or African-Caribbean family background, the cut-offs are 23 and 27.5 [@nice-overweight-obesity-management-ng246-2025]. NICE rates a waist-to-height ratio of 0.5–0.59 as increased and 0.6 or more as high [@nice-overweight-obesity-management-ng246-2025]. ESC suggests a waist under 94 cm (men) or 80 cm (women) and a BMI of about 20–25 [@esc-elevated-bp-hypertension-guideline-2024].

**Kidneys.** KDIGO groups eGFR as G1 (90+) to G5 (under 15) and albuminuria as A1 (UACR under 30 mg/g), A2 (30–300) and A3 (over 300) [@kdigo-ckd-guideline-2024].

### How risk tools change which goal applies

PREVENT estimates 10-year risk for US adults 30–79 from age, sex, BP, cholesterol, smoking, diabetes and eGFR [@khan-prevent-equations-2024]. The US BP guideline starts medicine at 130/80 when 10-year PREVENT total cardiovascular risk is 7.5% or more, or when a person has diabetes, CKD or cardiovascular disease. Others first get a 3–6 month lifestyle trial [@aha-hbp-guideline-top-things-2025]. The 2026 US lipid guideline is reported to use a different PREVENT model (ASCVD only) with bands at 3, 5 and 10% [@uic-dig-dyslipidemia-guideline-faq-2026] [@anderson-primary-prevention-statin-2026-guideline-2026]. In Europe, SCORE2 bands depend on age. For example, "high risk" is 5 to under 10% at age 50–69 and 2.5 to under 7.5% under 50 [@esc-cvd-prevention-guideline-2021]. Diabetes has its own risk categories [@esc-cvd-prevention-guideline-2021]. NICE uses QRISK3 and offers a statin at 10% or more. It treats CKD as raised risk without a tool [@nice-cvd-risk-lipid-modification-ng238-2023]. NICE also uses 10% risk when discussing BP medicines for stage 1 hypertension [@nice-hypertension-ng136-2026]. Across systems, the estimated risk changes the goal and whether medicine is offered. The diet advice stays the same.

### How much diet and weight change move each number

**BP.** ESC reports about 4.4/3.6 mmHg lower BP per 5 kg lost and suggests a 5–10% weight loss [@esc-elevated-bp-hypertension-guideline-2024]. Hypertension Canada cites about 4.5/3.2 mmHg from weight-loss diets [@hypertension-canada-primary-care-guideline-2025]. A meta-analysis of 133 trials found about 1.1 mmHg lower systolic BP per 50 mmol (1.15 g) less sodium a day. Effects were larger with older age and higher BP, and about twice as large in trials longer than two weeks [@huang-sodium-dose-duration-bp-meta-analysis-2020]. Cutting alcohol lowered systolic BP by about 5.5 mmHg in people drinking 6 or more drinks a day, with no measurable effect at 2 or fewer [@roerecke-alcohol-reduction-bp-meta-analysis-2017].

**Lipids.** ESC/EAS rates avoiding trans fat, cutting saturated fat, more fiber, plant-sterol foods and losing excess weight as each lowering LDL-C by about 5–10% [@esc-eas-dyslipidaemias-guideline-2019]. Cutting alcohol lowers triglycerides most (over 10%), followed by weight loss, activity and fewer sugars [@esc-eas-dyslipidaemias-guideline-2019]. A 5–10% weight loss improves lipids [@esc-eas-dyslipidaemias-guideline-2019]. By comparison, ADA puts LDL-C lowering from statins at 30–49% (moderate) or 50% or more (high intensity) [@ada-standards-cvd-risk-management-2026], so diet alone rarely closes a large gap.

**Glucose.** ADA asks for at least 5–7% weight loss in prediabetes or diabetes with overweight. It notes that at least 5% is needed for metabolic benefit and up to 15% may be appropriate [@ada-standards-positive-health-behaviors-2026]. In the Diabetes Prevention Program, a lifestyle program cut diabetes onset by 58% over 3 years, and each kilogram lost cut risk by about 16% [@ada-standards-prevention-delay-diabetes-2026].

### Measuring well

**BP.** Standardized clinic readings use 5 minutes of seated rest, a correctly sized cuff and several averaged readings. Routine non-standardized readings run 5–10 mmHg higher [@hypertension-canada-primary-care-guideline-2025] [@esc-elevated-bp-hypertension-guideline-2024]. All three non-US guidelines confirm raised clinic readings with home or ambulatory monitoring [@esc-elevated-bp-hypertension-guideline-2024] [@nice-hypertension-ng136-2026] [@hypertension-canada-primary-care-guideline-2025]. This catches white-coat and masked hypertension [@hypertension-canada-primary-care-guideline-2025]. ESC sets home 135/85 as equal to clinic 140/90 [@esc-elevated-bp-hypertension-guideline-2024]. NICE sets home thresholds and targets 5 mmHg below clinic ones [@nice-hypertension-ng136-2026]. The home protocol is the same in substance everywhere. ESC: two readings 1–2 minutes apart, morning (before breakfast and medicines) and evening, for 3–7 days [@esc-elevated-bp-hypertension-guideline-2024]. NICE: at least 4 and ideally 7 days, dropping day 1 [@nice-hypertension-ng136-2026]. Canada: twice daily for a week [@hypertension-canada-primary-care-guideline-2025]. ESC says validation standards for cuffless devices are still lacking [@esc-elevated-bp-hypertension-guideline-2024], and the US summary advises against relying on smartwatches [@aha-hbp-guideline-top-things-2025].

**A1C.** A1C can mislead in hemolytic and other anemias, G6PD deficiency, recent transfusion, kidney failure, with erythropoiesis-stimulating drugs and with some hemoglobin variants. A1C that disagrees with glucose readings should be investigated [@ada-standards-glycemic-goals-2026] [@ada-standards-diagnosis-classification-2026]. NICE uses plasma glucose profiles or fructosamine in these cases. It notes that a low A1C can reflect falling kidney function or sudden weight loss [@nice-type-2-diabetes-ng28-2026].

**Lipids.** ESC/EAS and NICE accept non-fasting samples [@esc-eas-dyslipidaemias-guideline-2019] [@nice-cvd-risk-lipid-modification-ng238-2023]. A usual meal raises triglycerides by at most about 26 mg/dL and lowers LDL-C by about 8 mg/dL [@nordestgaard-nonfasting-lipids-consensus-2016]. The calculated (Friedewald) LDL-C is not valid above 400 mg/dL triglycerides and underestimates LDL-C from about 177 mg/dL [@esc-eas-dyslipidaemias-guideline-2019]. Non-HDL-C and apoB are therefore advised with high triglycerides, diabetes or obesity [@esc-eas-dyslipidaemias-guideline-2019]. NICE repeats a fasting triglyceride test at 10–20 mmol/L (about 880–1,770 mg/dL) [@nice-cvd-risk-lipid-modification-ng238-2023].

**Kidneys.** A raised UACR is confirmed on a later sample, because exercise, infection, fever and menstruation can raise it temporarily [@kdigo-ckd-guideline-2024]. Creatinine-based eGFR is skewed by muscle mass, high- or low-protein diets and creatine supplements [@kdigo-ckd-guideline-2024].

### When to recheck after a diet change

Sodium cuts take several weeks to show their full BP effect [@huang-sodium-dose-duration-bp-meta-analysis-2020]. The US guideline allows a 3–6 month lifestyle trial for lower-risk stage 1 hypertension [@aha-hbp-guideline-top-things-2025]. Canada reassesses systolic 130–139 at low risk within 3–6 months, then every 6–12 months [@hypertension-canada-primary-care-guideline-2025]. ESC repeats BP and risk within a year for elevated BP not yet needing drugs, and at least yearly once controlled [@esc-elevated-bp-hypertension-guideline-2024]. NICE reviews people with hypertension yearly [@nice-hypertension-ng136-2026]. ADA rechecks lipids 4–12 weeks after starting or changing a statin, then yearly [@ada-standards-cvd-risk-management-2026]. NICE does so after 2–3 months [@nice-cvd-risk-lipid-modification-ng238-2023]. ADA tests A1C at least twice a year, and about every 3 months when not at goal or after a change [@ada-standards-glycemic-goals-2026]. NICE tests every 3–6 months until stable, then every 6 months [@nice-type-2-diabetes-ng28-2026]. People with prediabetes are retested yearly [@ada-standards-diagnosis-classification-2026]. No guideline sets intervals for a diet change alone, so rule .10 applies these by judgment.

### Numbers to monitor because of medicines

ACE inhibitors and ARBs: periodic potassium and kidney-function checks [@fda-label-zestril-lisinopril-2025] [@fda-label-cozaar-losartan-2026]. KDIGO checks BP, creatinine and potassium within 2–4 weeks of starting or raising the dose. It continues the drug unless creatinine rises more than 30% [@kdigo-ckd-guideline-2024]. ADA monitors potassium and eGFR with ACE inhibitors, ARBs and mineralocorticoid receptor antagonists [@ada-standards-cvd-risk-management-2026]. Spironolactone: potassium within a week of starting or a dose change [@fda-label-aldactone-spironolactone-2025]. Finerenone: potassium at about 4 weeks [@fda-label-kerendia-finerenone-2026]. Thiazides can lower potassium and sodium and raise glucose and uric acid, so electrolytes are checked periodically [@fda-label-hydrochlorothiazide-tablets-2026]. Metformin: eGFR at least yearly, blood counts yearly and vitamin B12 every 2–3 years [@fda-label-fortamet-metformin-er-2026]. SGLT2 inhibitors cause an early, stable eGFR dip of up to about 9 units that isn't a reason to stop [@fda-label-jardiance-empagliflozin-boehringer-2026] [@kdigo-ckd-guideline-2024]. People with type 2 diabetes have UACR and eGFR checked at least yearly [@ada-standards-ckd-risk-management-2026]. KDIGO assesses both at least yearly once CKD is present [@kdigo-ckd-guideline-2024]. Statins can raise A1C and fasting glucose [@fda-label-lipitor-atorvastatin-2024].

### Energy needs and reference intakes

NASEM's 2023 energy report sets an Estimated Energy Requirement (EER) from sex, age, height, weight and one of four activity levels. Predicted needs fall by about 11 kcal/day (men) or 7 kcal/day (women) per year of age [@nasem-dri-energy-2023]. Individual needs scatter about 250–340 kcal/day around the prediction. Stable weight is the practical sign that intake matches need [@nasem-dri-energy-2023]. For sodium, NASEM sets a Chronic Disease Risk Reduction Intake of 2,300 mg/day and an Adequate Intake of 1,500 mg. For potassium, it sets Adequate Intakes of 3,400 mg (men) and 2,600 mg (women), with no upper limit, and urges caution with potassium supplements in reduced kidney function [@nasem-dri-sodium-potassium-2019]. ESC advises about 2 g sodium a day [@esc-elevated-bp-hypertension-guideline-2024]. Canada advises sodium below 2 g and potassium above 3.5 g from fruit and vegetables [@hypertension-canada-primary-care-guideline-2025]. The sodium and potassium topics set the working targets (see nutrient-sodium and nutrient-potassium-salt-substitutes).

## How sure are we

**High** (.1, .3, .4, .6, .8, .11): independent bodies agree, and these are measurement conventions or label requirements. **Moderate**: .2 (bodies set different BP numbers; US text unread), .5 (US 2026 numbers come from secondary reports; NICE differs), .7 (each tool fits its own population), .9 (wide individual variation), .10 (treatment intervals applied to diet changes) and .12 (only NASEM quantifies energy, with wide error).

## Where authorities agree and differ

| Authority | Jurisdiction | Year | Position | Source |
|---|---|---|---|---|
| AHA/ACC (BP) | US | 2025 | Stage 1 from 130/80; goal below 130/80; PREVENT 7.5% for early drugs (via summaries) | [@aha-hbp-guideline-top-things-2025] |
| Hypertension Canada | Canada | 2025 | Hypertension from 130/80; systolic below 130; out-of-office confirmation | [@hypertension-canada-primary-care-guideline-2025] |
| ESC | Europe | 2024 | Hypertension from 140/90 (home 135/85); systolic 120–129 | [@esc-elevated-bp-hypertension-guideline-2024] |
| NICE | UK | 2026 | Clinic 140/90 (home 135/85); below 140/90 under 80 | [@nice-hypertension-ng136-2026] |
| ADA | US | 2026 | A1C below 7% for many, below 6.5% if safe; BP below 130/80; LDL-C below 70 at higher risk | [@ada-standards-glycemic-goals-2026] [@ada-standards-cvd-risk-management-2026] |
| NICE | UK | 2026 | A1C 6.5% (no hypoglycemic drugs) or 7.0%; test every 3–6 months | [@nice-type-2-diabetes-ng28-2026] |
| ESC/EAS | Europe | 2019/2025 | LDL-C goals 116/100/70/55 by risk; SCORE2; non-fasting OK | [@esc-eas-dyslipidaemias-guideline-2019] [@esc-cvd-prevention-guideline-2021] |
| AHA/ACC (lipids) | US | 2026 | LDL-C below 100 or 70 by PREVENT-ASCVD band (via secondary reports) | [@uic-dig-dyslipidemia-guideline-faq-2026] |
| NICE | UK | 2023 | QRISK3 10%; over 40% non-HDL-C fall, no absolute goal | [@nice-cvd-risk-lipid-modification-ng238-2023] |

## Putting it into practice

- **Home BP:** sit quietly for 5 minutes with back and arm supported and the cuff at heart level, after 30 minutes without caffeine, exercise or smoking [@esc-elevated-bp-hypertension-guideline-2024]. Take two readings morning and evening for a week and average them without day 1 [@nice-hypertension-ng136-2026].
- **Keep a dated log** of home BP averages, weight and lab results. Trends matter more than single readings.
- **Lipid tests** don't need fasting unless a clinician asks [@nice-cvd-risk-lipid-modification-ng238-2023].
- **Know your risk number** and which tool produced it. It sets which goal applies.

## Medication interactions

Food–drug interactions belong to the medication topics. This topic lists required tests (rule .11), some of which diet can move. A diet high in potassium, or potassium-containing salt substitutes, can raise blood potassium with spironolactone and similar drugs [@fda-label-aldactone-spironolactone-2025]. Diets and creatine supplements can shift creatinine-based eGFR [@kdigo-ckd-guideline-2024]. The labels named above were searched for monitoring statements. Nothing here is dose advice.

## Personalization hooks

| Profile field | Condition | Effect on rules |
|---|---|---|
| `bp_category`, `bp_at_goal` | Stage 1 or 2, or not at goal | Apply .1 home protocol and .10 recheck timing |
| `glycemia_category`, `a1c_band` | Prediabetes | Yearly testing (.10); A1C goal (.3) does not apply |
| `glycemia_category`, `a1c_band` | Type 2 diabetes | A1C goal per .3; 3-monthly A1C until stable |
| `other_conditions` | Anemia, hemoglobin variant, kidney failure | Use .4 alternatives to A1C |
| `ldl_band`, `non_hdl_band`, `tg_band`, `lipids_at_goal` | Any | Compare with the goal set by `cv_risk_estimate` (.5, .6) |
| `cv_risk_estimate` | Unknown | Ask the clinician for a risk estimate; show both goals in .5 |
| `cv_risk_estimate`, `cvd_history`, `glycemia_category`, `egfr_category`, `uacr_category` | Diabetes, CKD or established CVD | Use the higher-risk goals in .2 and .5 |
| `tg_band` | 500 mg/dL or more | Out of scope (SCOPE §5); refer |
| `sex`, `height_cm`, `waist_cm`, `bmi_threshold_group` | Any | BMI and waist classification (.8); lower cut-offs for `lower` group |
| `sex`, `age_band`, `height_cm`, `weight_kg`, `activity_level`, `weight_trend` | Any | Energy estimate (.12); weight trend overrides the estimate |
| `medications` | ACE inhibitor, ARB, spironolactone, finerenone, thiazide, metformin, SGLT2 inhibitor | List the tests in .11 |
| `months_since_start` | Under 3 | Don't judge A1C or lipids yet (.10) |

## Adjacent cohort cautions

- **Established cardiovascular disease:** LDL-C goals are stricter (below 55 mg/dL with a 50% cut in ESC and ADA) [@esc-eas-dyslipidaemias-guideline-2019] [@ada-standards-cvd-risk-management-2026]. Ask the clinician which goal applies.
- **eGFR 45–59 or UACR 30–300:** this counts as CKD, with more frequent eGFR and UACR checks and closer potassium monitoring on RAS blockers [@kdigo-ckd-guideline-2024]. See condition-kidney-function-diet.
- **LDL-C 190 mg/dL or more:** this suggests familial hypercholesterolemia and places the person at least at high risk [@esc-eas-dyslipidaemias-guideline-2019].
- **Resistant hypertension:** confirm readings out of office before concluding treatment is failing [@esc-elevated-bp-hypertension-guideline-2024].
- **Age 76–79:** NICE relaxes BP targets from age 80; ESC relaxes them at 85 or with frailty [@nice-hypertension-ng136-2026] [@esc-elevated-bp-hypertension-guideline-2024].
- **Severe readings:** a home or clinic reading above 180/120 (ESC: 180/110) needs prompt medical attention, and same-day help if there are symptoms [@aha-hbp-guideline-top-things-2025] [@aha-high-bp-top-10-2025] [@esc-elevated-bp-hypertension-guideline-2024].

## Open questions and watch list

- Full texts of the US 2025 BP and 2026 dyslipidemia guidelines were not reachable. Their home-BP equivalents, follow-up intervals, lifestyle effect table and apoB goals are unverified (secondary reports disagree on apoB).
- ADA Standards of Care 2027 (expected around December 2026) may change A1C and lipid recommendations.
- The US BP and lipid guidelines use different PREVENT models and cut-offs.

## Re-check when

- ADA Standards of Care 2027 are published.
- The full text of the 2025 AHA/ACC BP guideline or the 2026 AHA/ACC dyslipidemia guideline becomes readable.
- The ESC publishes a new hypertension or dyslipidaemia guideline (the CVD prevention guideline is scheduled for 2028).
- NICE updates NG136, NG28, NG238 or NG246.
- Monitoring sections of the ACE inhibitor, ARB, spironolactone, finerenone, metformin or SGLT2 inhibitor labels change.

## References

**Decisive**
- [@esc-elevated-bp-hypertension-guideline-2024] — BP categories, home thresholds, measurement, targets
- [@nice-hypertension-ng136-2026] — Home protocol, UK thresholds and targets
- [@hypertension-canada-primary-care-guideline-2025] — 130/80, confirmation, lifestyle effects, recheck
- [@ada-standards-diagnosis-classification-2026] — Prediabetes and diabetes criteria; A1C limits
- [@ada-standards-glycemic-goals-2026] — A1C goals and testing frequency
- [@nice-type-2-diabetes-ng28-2026] — UK A1C targets and testing interval
- [@ada-standards-cvd-risk-management-2026] — BP and lipid goals in diabetes; lipid rechecks
- [@esc-eas-dyslipidaemias-guideline-2019] — LDL-C goals, measurement, diet effects
- [@nice-cvd-risk-lipid-modification-ng238-2023] — QRISK3, non-HDL-C reduction, monitoring
- [@esc-cvd-prevention-guideline-2021] — SCORE2 age-specific risk bands
- [@nice-overweight-obesity-management-ng246-2025] — BMI classes, lower cut-offs, waist-to-height
- [@kdigo-ckd-guideline-2024] — eGFR/UACR categories and monitoring
- [@nasem-dri-energy-2023] — Energy requirement equations and their error
- [@nasem-dri-sodium-potassium-2019] — Sodium and potassium reference intakes
- [@fda-label-zestril-lisinopril-2025] — Potassium and kidney monitoring on ACE inhibitors

**Background** (reviewed, not decisive; don't re-research)
- [@aha-acc-high-blood-pressure-guideline-2025] [@aha-hbp-guideline-top-things-2025] [@aha-high-bp-top-10-2025] [@ama-new-bp-guideline-five-things-2025] [@aha-prevent-bp-risk-assessment-news-2025]
- [@aha-acc-dyslipidemia-guideline-2026] [@uic-dig-dyslipidemia-guideline-faq-2026] [@sabouret-acc-aha-dyslipidemia-transatlantic-review-2026] [@acc-dyslipidemia-guideline-journal-scan-2026] [@anderson-primary-prevention-statin-2026-guideline-2026]
- [@esc-eas-dyslipidaemias-focused-update-2025] [@esc-dyslipidaemia-update-cardiopractice-2025] [@khan-prevent-equations-2024] [@nordestgaard-nonfasting-lipids-consensus-2016]
- [@huang-sodium-dose-duration-bp-meta-analysis-2020] [@roerecke-alcohol-reduction-bp-meta-analysis-2017]
- [@ada-standards-prevention-delay-diabetes-2026] [@ada-standards-positive-health-behaviors-2026] [@ada-standards-ckd-risk-management-2026] [@nice-type-2-diabetes-prevention-ph38-2017]
- [@fda-label-aldactone-spironolactone-2025] [@fda-label-cozaar-losartan-2026] [@fda-label-kerendia-finerenone-2026] [@fda-label-hydrochlorothiazide-tablets-2026] [@fda-label-fortamet-metformin-er-2026] [@fda-label-jardiance-empagliflozin-boehringer-2026] [@fda-label-lipitor-atorvastatin-2024]

## Reviewer notes

_Written by the human reviewer. Agents never edit or delete this section; respond to each note in the next update and log it in `research/changelog.md`._
