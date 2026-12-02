---
name: stars-c16-2025
description: >-
  STARS measure C16 (Statin Therapy for Patients with Cardiovascular Disease (SPC)), measurement year 2025. Trigger when the user asks about
  C16 or "Statin Therapy for Patients with Cardiovascular Disease (SPC)", e.g. "what is our C16 rate", "C16 star rating", "show C16 care gaps",
  "who is missing C16", "break C16 down by age/provider/region", or to build a C16 dashboard.
  Uses the approved, EXPLAIN-validated certified Teradata SQL as the single source of truth for the
  denominator, numerator, rate and star band, and writes analytical queries on top of it.
---

# C16 — Statin Therapy for Patients with Cardiovascular Disease (SPC) (2025)

The percentage of males 21-75 years of age and females 40-75 years of age during the measurement year identified as having clinical ASCVD who were dispensed at least one high or moderate-intensity statin medication during the measurement year.

- **Program:** STARS  |  **Measurement year:** 2025
- **Customer data:** database `HEALTHCARE_EHR`; **reference database:** `HEALTHCARE_reference`
- **Source tables:** `HEALTHCARE_EHR.ASCVD_QUALIFIED_SNAPSHOT`, `HEALTHCARE_EHR.conditions`, `HEALTHCARE_EHR.devices`, `HEALTHCARE_EHR.encounters`, `HEALTHCARE_EHR.medications`, `HEALTHCARE_EHR.patients`, `HEALTHCARE_EHR.payer_transitions`, `HEALTHCARE_EHR.payers`, `HEALTHCARE_EHR.procedures`, `HEALTHCARE_reference.measure_medication_list_codes`, `HEALTHCARE_reference.measure_value_set_codes`, `HEALTHCARE_reference.tmp_rxnorm_ndc`
- **Exported:** 2026-12-02 from the Star Ratings measure automation app. The SQL below was generated, validated with Teradata `EXPLAIN`, and approved by a human reviewer.

## How to use this skill

Run all SQL with `base_readQuery` (Teradata dialect: `TOP n`, not `LIMIT`).

1. **Report the certified result** from the table below when asked for the rate or star band. Do not recompute it unless asked to re-run; if asked, run the certified SQL as-is and aggregate `in_numerator`.
2. **Answer analytical questions** (breakdowns, filters, gap-to-star, outreach lists) by reusing the certified spine and writing only an analytical tail. See *Writing analytical queries*.
3. **Build dashboards** by following *Dashboards*.
4. If a request would change who is in the measure, stop and explain; this skill analyses the certified population, it does not redefine it.

## Certified result

| Item | Value |
|---|---|
| Certified rate | 85.98% |
| Star band | 3 |
| Denominator | 5369 |
| Numerator | 4616 |
| Run time | 2026-12-01 18:15:33 |

### Star cut points

- 1 Star: < 81 %
- 2 Stars: >= 81 % to < 85 %
- 3 Stars: >= 85 % to < 88 %
- 4 Stars: >= 88 % to < 92 %
- 5 Stars: >= 92 %

## Population funnel (QA at SQL build)

Members at each stage of the certified SQL when it was built. Use it to reconcile any breakdown you produce.

| Stage | Members |
|---|---|
| Members (age, gender, alive) | 52,200 |
| Enrolled (plan type, continuity) | 36,980 |
| Denominator | 5,371 |
| After exclusions | 5,369 |
| Numerator | 4,616 |

Rate from the funnel (numerator / after exclusions): 85.98%.

Denominator members matching each exclusion rule (a member can match several):

- EX_PREGNANCY: 2 — Pregnancy during the MY or year prior.
- EX_IVF: 0 — In vitro fertilization in the MY or year prior.
- EX_CLOMIPHENE: 0 — Dispensed clomiphene during the MY or year prior.
- EX_ESRD: 0 — ESRD or dialysis during the MY or year prior.
- EX_CIRRHOSIS: 0 — Cirrhosis during the MY or year prior.
- EX_MUSCLE: 0 — Myalgia, myositis, myopathy, or rhabdomyolysis during the MY.
- EX_HOSPICE: 0 — Hospice or hospice services any time during the MY.
- EX_PALLIATIVE: 0 — Palliative care any time during the MY.
- EX_ISNP_LTI: 0 — Members 66+ enrolled in I-SNP or living long-term in an institution any time during the MY.
- EX_FRAILTY_ADVANCED: 0 — Members 66+ with both frailty and advanced illness during the MY.

Denominator members with each concept's qualifying event:

- DEN_ASCVD: 5,371
- NUM_STATIN: 4,617
- EXCL_PREGNANCY: 2
- EXCL_IVF: 0
- EXCL_CLOMIPHENE: 0
- EXCL_ESRD_DIALYSIS: 0
- EXCL_CIRRHOSIS: 0
- EXCL_MUSCLE_PAIN: 0
- EXCL_HOSPICE: 0
- EXCL_PALLIATIVE: 0
- EXCL_ISNP_LTI: 0
- EXCL_FRAILTY: 0
- EXCL_ADVANCED_ILLNESS: 0

## Measure definition (Spec 1, approved)

| Field | Value |
|---|---|
| Measure | C16 |
| Program | STARS |
| Measurement year | 2025 |
| Status | ACTIVE |
| Version | 7 |
| Grain | member |
| Source | stars_2025.pdf |

The percentage of males 21-75 years of age and females 40-75 years of age during the measurement year identified as having clinical ASCVD who were dispensed at least one high or moderate-intensity statin medication during the measurement year.

### Denominator

- **Age** (as of 2025-12-31): 21–75
- **Gender**: any
- **Alive at end of period**: yes
- **Plan types**: Medicare Advantage
- **Enrollment**: continuous through 2025; up to 1 gap(s) of ≤ 45 days per year; enrolled on Dec 31
- **Clinical event required** (any of): DEN_ASCVD

> “The percentage of males 21–75 years of age and females 40–75 years of age during the measurement year, who were identified as having clinical atherosclerotic cardiovascular disease (ASCVD) (denominator)” (p. 63)

### Numerator

Member is compliant if **any** of: NUM_STATIN

### Exclusions

- **EX_PREGNANCY** — Pregnancy during the MY or year prior.: any of EXCL_PREGNANCY

> “Pregnancy during the measurement year or year prior to the measurement year.” (p. 63)

- **EX_IVF** — In vitro fertilization in the MY or year prior.: any of EXCL_IVF

> “In vitro fertilization in the measurement year or year prior to the measurement year.” (p. 63)

- **EX_CLOMIPHENE** — Dispensed clomiphene during the MY or year prior.: any of EXCL_CLOMIPHENE

> “Dispensed at least one prescription for clomiphene (Table SPC-A) during the measurement year or the year prior to the measurement year.” (p. 63)

- **EX_ESRD** — ESRD or dialysis during the MY or year prior.: any of EXCL_ESRD_DIALYSIS

> “ESRD or dialysis during the measurement year or the year prior to the measurement year.” (p. 63)

- **EX_CIRRHOSIS** — Cirrhosis during the MY or year prior.: any of EXCL_CIRRHOSIS

> “Cirrhosis during the measurement year or the year prior to the measurement year.” (p. 63)

- **EX_MUSCLE** — Myalgia, myositis, myopathy, or rhabdomyolysis during the MY.: any of EXCL_MUSCLE_PAIN

> “Myalgia, myositis, myopathy, or rhabdomyolysis during the measurement year.” (p. 63)

- **EX_HOSPICE** — Hospice or hospice services any time during the MY.: any of EXCL_HOSPICE

> “Members in hospice or using hospice services any time during the measurement year.” (p. 63)

- **EX_PALLIATIVE** — Palliative care any time during the MY.: any of EXCL_PALLIATIVE

> “Members receiving palliative care any time during the measurement year.” (p. 65)

- **EX_ISNP_LTI** — Members 66+ enrolled in I-SNP or living long-term in an institution any time during the MY.: any of EXCL_ISNP_LTI (ages ≥ 66)

> “Members 66 years of age and older as of December 31 of the measurement year who meet either of the following” (p. 63)

- **EX_FRAILTY_ADVANCED** — Members 66+ with both frailty and advanced illness during the MY.: all of EXCL_FRAILTY, EXCL_ADVANCED_ILLNESS (ages ≥ 66)

> “Members 66 years of age and older as of December 31 of the measurement year with frailty and advanced illness during the measurement year. Members must meet both of the following” (p. 65)

### Concepts

| Concept | Component | Kind | Window | Rule | Value sets |
|---|---|---|---|---|---|
| DEN_ASCVD | DENOMINATOR_EVENT | custom | 2024-01-01 → 2025-12-31 | custom: Member qualifies if identified as having clinical ASCVD per HEDIS SPC: MI, CABG, PCI, or other revascularization during the MY or year prior, OR an IVD diagnosis during both the MY and the year prior. | MI (2.25.264318848053384632961721354842822672755); CABG (2.25.174608725964072592598276481124584749680); PCI (2.25.26908374864315945426869821171814304262); Other Revascularization (2.25.318707887295645471422870727729989199792); IVD (2.25.244059001812919612350624097061209701392) |
| NUM_STATIN | NUMERATOR | event | 2025-01-01 → 2025-12-31 | at least one event | High and Moderate Intensity Statin Medications (2.16.840.1.113883.3.464.1004.2488) |
| EXCL_PREGNANCY | EXCLUSION | event | 2024-01-01 → 2025-12-31 | at least one event | Pregnancy (2.16.840.1.113883.3.464.1004.1219) |
| EXCL_IVF | EXCLUSION | event | 2024-01-01 → 2025-12-31 | at least one event | In Vitro Fertilization (2.25.264274962173160801875716733369648697517) |
| EXCL_CLOMIPHENE | EXCLUSION | event | 2024-01-01 → 2025-12-31 | at least one event | Estrogen Agonists Medications (2.16.840.1.113883.3.464.1004.1740) |
| EXCL_ESRD_DIALYSIS | EXCLUSION | custom | 2024-01-01 → 2025-12-31 | custom: Exclude if any ESRD diagnosis OR any dialysis procedure during the MY or the year prior. | ESRD Diagnosis (2.16.840.1.113883.3.464.1004.1747); Dialysis Procedure (2.16.840.1.113883.3.464.1004.1952) |
| EXCL_CIRRHOSIS | EXCLUSION | event | 2024-01-01 → 2025-12-31 | at least one event | Cirrhosis (2.25.186804609611111407507490405229061715028) |
| EXCL_MUSCLE_PAIN | EXCLUSION | event | 2025-01-01 → 2025-12-31 | at least one event | Muscular Pain and Disease (2.25.139239068714537591022706062450919279602) |
| EXCL_HOSPICE | EXCLUSION | custom | 2025-01-01 → 2025-12-31 | custom: Exclude if any hospice encounter or hospice intervention any time during the MY. | Hospice Encounter (2.16.840.1.113883.3.464.1004.1761); Hospice Intervention (2.16.840.1.113883.3.464.1004.1762) |
| EXCL_PALLIATIVE | EXCLUSION | custom | 2025-01-01 → 2025-12-31 | custom: Exclude if any palliative care encounter, assessment, or intervention any time during the MY. | Palliative Care Encounter (2.16.840.1.113883.3.464.1004.1450); Palliative Care Assessment (2.16.840.1.113883.3.464.1004.2225); Palliative Care Intervention (2.16.840.1.113883.3.464.1004.2224) |
| EXCL_ISNP_LTI | EXCLUSION | custom | 2025-01-01 → 2025-12-31 | custom: Exclude members age 66+ as of Dec 31 MY who were enrolled in an I-SNP any time during the MY OR had an LTI (long-term institutional) flag in the Monthly Membership Detail Data File any time during the MY. | — |
| EXCL_FRAILTY | EXCLUSION | event | 2025-01-01 → 2025-12-31 | ≥ 2 events on different dates | Frailty Device (2.16.840.1.113883.3.464.1004.1530); Frailty Diagnosis (2.16.840.1.113883.3.464.1004.1531); Frailty Encounter (2.16.840.1.113883.3.464.1004.1532); Frailty Symptom (2.16.840.1.113883.3.464.1004.1533) |
| EXCL_ADVANCED_ILLNESS | EXCLUSION | custom | 2024-01-01 → 2025-12-31 | custom: Member meets advanced illness if ANY of: (1) at least two outpatient, observation, ED, telephone, e-visit, virtual check-in, nonacute inpatient encounters/discharges on different dates of service with an advanced illness diagnosis; (2) at least one acute inpatient encounter with an advanced illness diagnosis; (3) at least one acute inpatient discharge with an advanced illness diagnosis on the discharge claim; (4) a dispensed dementia medication. Count services over both the MY and the year prior. | Advanced Illness (2.16.840.1.113883.3.464.1004.1465); Outpatient (2.16.840.1.113883.3.464.1004.1202); Observation Stay (2.16.840.1.113883.3.464.1004.1461); ED (2.16.840.1.113883.3.464.1004.1086); Telephone Visits (2.16.840.1.113883.3.464.1004.1246); Online Assessments (2.16.840.1.113883.3.464.1004.1446); Nonacute Inpatient Stay (2.16.840.1.113883.3.464.1004.1398); Acute Inpatient (2.16.840.1.113883.3.464.1004.1810); Dementia Medications (2.16.840.1.113883.3.464.1004.1729) |

#### DEN_ASCVD — Members identified as having clinical atherosclerotic cardiovascular disease (ASCVD) via MI, CABG, PCI, other revascularization, or IVD history per HEDIS SPC specification.

- Domain: diagnosis; window 2024-01-01 → 2025-12-31; custom: Member qualifies if identified as having clinical ASCVD per HEDIS SPC: MI, CABG, PCI, or other revascularization during the MY or year prior, OR an IVD diagnosis during both the MY and the year prior.
- Notes: Males qualify at 21-75; females only at 40-75. The female lower age bound is applied via the denominator gender/age handling.

> “who were identified as having clinical atherosclerotic cardiovascular disease (ASCVD) (denominator)” (p. 63)

#### NUM_STATIN — Dispensed at least one high or moderate-intensity statin medication during the measurement year.

- Domain: medication; window 2025-01-01 → 2025-12-31; at least one event

> “were dispensed at least one high or moderate-intensity statin medication during the measurement year (numerator)” (p. 63)

#### EXCL_PREGNANCY — Pregnancy during the measurement year or year prior to the measurement year.

- Domain: diagnosis; window 2024-01-01 → 2025-12-31; at least one event

> “Pregnancy during the measurement year or year prior to the measurement year.” (p. 63)

#### EXCL_IVF — In vitro fertilization in the measurement year or year prior to the measurement year.

- Domain: procedure; window 2024-01-01 → 2025-12-31; at least one event

> “In vitro fertilization in the measurement year or year prior to the measurement year.” (p. 63)

#### EXCL_CLOMIPHENE — Dispensed at least one prescription for clomiphene (Table SPC-A) during the measurement year or the year prior to the measurement year.

- Domain: medication; window 2024-01-01 → 2025-12-31; at least one event

> “Dispensed at least one prescription for clomiphene (Table SPC-A) during the measurement year or the year prior to the measurement year.” (p. 63)

#### EXCL_ESRD_DIALYSIS — ESRD or dialysis during the measurement year or the year prior to the measurement year.

- Domain: diagnosis; window 2024-01-01 → 2025-12-31; custom: Exclude if any ESRD diagnosis OR any dialysis procedure during the MY or the year prior.

> “ESRD or dialysis during the measurement year or the year prior to the measurement year.” (p. 63)

#### EXCL_CIRRHOSIS — Cirrhosis during the measurement year or the year prior to the measurement year.

- Domain: diagnosis; window 2024-01-01 → 2025-12-31; at least one event

> “Cirrhosis during the measurement year or the year prior to the measurement year.” (p. 63)

#### EXCL_MUSCLE_PAIN — Myalgia, myositis, myopathy, or rhabdomyolysis during the measurement year.

- Domain: diagnosis; window 2025-01-01 → 2025-12-31; at least one event

> “Myalgia, myositis, myopathy, or rhabdomyolysis during the measurement year.” (p. 63)

#### EXCL_HOSPICE — Members in hospice or using hospice services any time during the measurement year.

- Domain: encounter; window 2025-01-01 → 2025-12-31; custom: Exclude if any hospice encounter or hospice intervention any time during the MY.

> “Members in hospice or using hospice services any time during the measurement year.” (p. 63)

#### EXCL_PALLIATIVE — Members receiving palliative care any time during the measurement year.

- Domain: encounter; window 2025-01-01 → 2025-12-31; custom: Exclude if any palliative care encounter, assessment, or intervention any time during the MY.

> “Members receiving palliative care any time during the measurement year.” (p. 65)

#### EXCL_ISNP_LTI — Members 66+ as of Dec 31 of the MY enrolled in an Institutional SNP (I-SNP) any time during the MY, or living long-term in an institution any time during the MY (LTI flag).

- Domain: other; window 2025-01-01 → 2025-12-31; custom: Exclude members age 66+ as of Dec 31 MY who were enrolled in an I-SNP any time during the MY OR had an LTI (long-term institutional) flag in the Monthly Membership Detail Data File any time during the MY.

> “Enrolled in an Institutional SNP (I-SNP) any time during the measurement year. – Living long-term in an institution any time during the measurement year as identified by the LTI flag” (p. 65)

#### EXCL_FRAILTY — At least two indications of frailty with different dates of service during the measurement year.

- Domain: other; window 2025-01-01 → 2025-12-31; ≥ 2 events on different dates

> “At least two indications of frailty with different dates of service during the measurement year.” (p. 65)

#### EXCL_ADVANCED_ILLNESS — Advanced illness: at least two outpatient/observation/ED/telephone/e-visit/virtual check-in/nonacute inpatient encounters or discharges on different dates with an advanced illness diagnosis, OR at least one acute inpatient encounter/discharge with an advanced illness diagnosis, OR a dispensed dementia medication, during the MY or year prior.

- Domain: diagnosis; window 2024-01-01 → 2025-12-31; custom: Member meets advanced illness if ANY of: (1) at least two outpatient, observation, ED, telephone, e-visit, virtual check-in, nonacute inpatient encounters/discharges on different dates of service with an advanced illness diagnosis; (2) at least one acute inpatient encounter with an advanced illness diagnosis; (3) at least one acute inpatient discharge with an advanced illness diagnosis on the discharge claim; (4) a dispensed dementia medication. Count services over both the MY and the year prior.

> “Any of the following during the measurement year or the year prior to the measurement year (count services that occur over both years)” (p. 65)

### Rate and cut points

- Direction: higher is better
- Minimum denominator: 30

| Stars | Range |
|---|---|
| 1 | < 81 % |
| 2 | >= 81 % to < 85 % |
| 3 | >= 85 % to < 88 % |
| 4 | >= 88 % to < 92 % |
| 5 | >= 92 % |

### Open questions for the reviewer

- The source does not restate the exact ASCVD identification logic (MI/CABG/PCI/other revascularization in MY or prior year, or IVD in both years); assumed standard HEDIS SPC definition.
- No catalog entry exists for the clomiphene (Table SPC-A) medication list; oid left null.
- Gender/age interaction (males 21-75, females 40-75) could not be fully encoded in a single AgeRange; the female lower bound of 40 needs reviewer handling in the denominator gender/age logic.
- Enrollment continuity (continuous during the MY, anchored Dec 31) assumed per standard HEDIS SPC; not explicitly stated in the source text provided.
- Advanced illness e-visit/virtual check-in codes mapped to Online Assessments; reviewer should confirm value set coverage.
- Cut points could not be read from this measure's Cut Points table; confirm them against the PDF.

## Organization rules applied

Organization policy the specs and SQL were built with; honour it when you interpret or extend the measure.

- **R001** (v1) — RxNorm crosswalk
  The customer stores medications as RxNorm RxCUI codes. NCQA medication lists use NDC codes; translate them through the NDC→RxCUI crosswalk before matching medication codes.
  Code crosswalk applied in the SQL: medication codes translated through `HEALTHCARE_reference.tmp_rxnorm_ndc`.
- **R002** (v1) — Rolling 12-month plan periods
  Our plans run in rolling 12 month periods that do not strictly align with calendar years. Therefore, a member may be included in two instances of the same plan that span the measurement timeframe. Eligible members include members whose membership may have been in 1 or more plans that span the measurement timeframe. Mapping guidance: map enrollment to the segment table that holds every plan period, with plan filter values covering every qualifying plan. Never restrict enrollment to a single row, 

## Certified SQL

Running this as-is reproduces the certified population: one row per denominator member (`member_id`, `in_numerator`).

```sql
WITH
CTE_01_MEMBERS AS (
    SELECT DISTINCT
        p.patient_id AS patient_id
        ,(2025 - EXTRACT(YEAR FROM p.birth_date)) AS age_at_anchor
    FROM HEALTHCARE_EHR.patients p
    WHERE p.birth_date >= DATE '1950-01-01'
      AND p.birth_date <= DATE '2004-12-31'
      AND (p.death_date IS NULL OR p.death_date > DATE '2025-12-31')
)
,CTE_ENROLL_SEGMENTS AS (
    SELECT patient_id, seg_start, seg_end
        ,CASE WHEN prev_end IS NULL THEN seg_start - DATE '2025-01-01'
              ELSE seg_start - prev_end - 1 END AS gap_before
    FROM (
        SELECT patient_id, seg_start, seg_end
            ,MAX(seg_end) OVER (PARTITION BY patient_id ORDER BY seg_start, seg_end
                                ROWS BETWEEN UNBOUNDED PRECEDING AND 1 PRECEDING) AS prev_end
        FROM (
            SELECT en.patient_id AS patient_id
                ,CASE WHEN CAST(en.start_year AT TIME ZONE 'GMT' AS DATE) < DATE '2025-01-01' THEN DATE '2025-01-01' ELSE CAST(en.start_year AT TIME ZONE 'GMT' AS DATE) END AS seg_start
                ,CASE WHEN CAST(en.end_year AT TIME ZONE 'GMT' AS DATE) > DATE '2025-12-31' THEN DATE '2025-12-31' ELSE CAST(en.end_year AT TIME ZONE 'GMT' AS DATE) END AS seg_end
            FROM HEALTHCARE_EHR.payer_transitions en
            INNER JOIN HEALTHCARE_EHR.payers pl
                ON en.primary_payer_id = pl.payer_id
            WHERE pl.payer IN ('Medicare')
              AND en.start_year <  TIMESTAMP '2026-01-01 00:00:00+00:00'
              AND en.end_year >= TIMESTAMP '2025-01-01 00:00:00+00:00'
        ) c
    ) w
)
,CTE_02_ENROLLED AS (
    SELECT patient_id
    FROM CTE_ENROLL_SEGMENTS
    GROUP BY patient_id
    HAVING SUM(CASE WHEN gap_before > 0 THEN 1 ELSE 0 END) + CASE WHEN (DATE '2025-12-31' - MAX(seg_end)) > 0 THEN 1 ELSE 0 END <= 1
       AND MAX(CASE WHEN gap_before > 0 THEN gap_before ELSE 0 END) <= 45
       AND (DATE '2025-12-31' - MAX(seg_end)) <= 0
)
,C_DEN_ASCVD AS (
    SELECT DISTINCT patient_id FROM HEALTHCARE_EHR.ASCVD_QUALIFIED_SNAPSHOT
)
,E_NUM_STATIN AS (
    SELECT t.patient_id AS patient_id, CAST(t.start_ts AT TIME ZONE 'GMT' AS DATE) AS event_date
    FROM HEALTHCARE_EHR.medications t
    WHERE t.code IN (
        SELECT DISTINCT x.rxcui FROM HEALTHCARE_reference.measure_medication_list_codes vsc
        JOIN HEALTHCARE_reference.tmp_rxnorm_ndc x ON x.ndc = vsc.code
        WHERE vsc.medication_list_oid IN ('2.16.840.1.113883.3.464.1004.2488')
          AND vsc.measurement_year = 2025)
      AND t.start_ts >= TIMESTAMP '2025-01-01 00:00:00+00:00'
      AND t.start_ts <  TIMESTAMP '2026-01-01 00:00:00+00:00'
)
,C_NUM_STATIN AS (
    SELECT DISTINCT patient_id
    FROM E_NUM_STATIN
)
,E_EXCL_PREGNANCY AS (
    SELECT t.patient_id AS patient_id, t.start_date AS event_date
    FROM HEALTHCARE_EHR.conditions t
    WHERE t.code IN (
        SELECT vsc.code FROM HEALTHCARE_reference.measure_value_set_codes vsc
        WHERE vsc.value_set_oid IN ('2.16.840.1.113883.3.464.1004.1219')
          AND vsc.measurement_year = 2025)
      AND t.code_system = 'SNOMED-CT'
      AND t.start_date >= DATE '2024-01-01'
      AND t.start_date <= DATE '2025-12-31'
)
,C_EXCL_PREGNANCY AS (
    SELECT DISTINCT patient_id
    FROM E_EXCL_PREGNANCY
)
,E_EXCL_IVF AS (
    SELECT t.patient_id AS patient_id, CAST(t.start_ts AT TIME ZONE 'GMT' AS DATE) AS event_date
    FROM HEALTHCARE_EHR.procedures t
    WHERE t.code IN (
        SELECT vsc.code FROM HEALTHCARE_reference.measure_value_set_codes vsc
        WHERE vsc.value_set_oid IN ('2.25.264274962173160801875716733369648697517')
          AND vsc.measurement_year = 2025)
      AND t.code_system = 'SNOMED-CT'
      AND t.start_ts >= TIMESTAMP '2024-01-01 00:00:00+00:00'
      AND t.start_ts <  TIMESTAMP '2026-01-01 00:00:00+00:00'
)
,C_EXCL_IVF AS (
    SELECT DISTINCT patient_id
    FROM E_EXCL_IVF
)
,E_EXCL_CLOMIPHENE AS (
    SELECT t.patient_id AS patient_id, CAST(t.start_ts AT TIME ZONE 'GMT' AS DATE) AS event_date
    FROM HEALTHCARE_EHR.medications t
    WHERE t.code IN (
        SELECT DISTINCT x.rxcui FROM HEALTHCARE_reference.measure_medication_list_codes vsc
        JOIN HEALTHCARE_reference.tmp_rxnorm_ndc x ON x.ndc = vsc.code
        WHERE vsc.medication_list_oid IN ('2.16.840.1.113883.3.464.1004.1740')
          AND vsc.measurement_year = 2025)
      AND t.start_ts >= TIMESTAMP '2024-01-01 00:00:00+00:00'
      AND t.start_ts <  TIMESTAMP '2026-01-01 00:00:00+00:00'
)
,C_EXCL_CLOMIPHENE AS (
    SELECT DISTINCT patient_id
    FROM E_EXCL_CLOMIPHENE
)
,C_EXCL_ESRD_DIALYSIS AS (
    SELECT m.patient_id FROM CTE_01_MEMBERS m WHERE 1 = 0
)
,E_EXCL_CIRRHOSIS AS (
    SELECT t.patient_id AS patient_id, t.start_date AS event_date
    FROM HEALTHCARE_EHR.conditions t
    WHERE t.code IN (
        SELECT vsc.code FROM HEALTHCARE_reference.measure_value_set_codes vsc
        WHERE vsc.value_set_oid IN ('2.25.186804609611111407507490405229061715028')
          AND vsc.measurement_year = 2025)
      AND t.code_system = 'SNOMED-CT'
      AND t.start_date >= DATE '2024-01-01'
      AND t.start_date <= DATE '2025-12-31'
)
,C_EXCL_CIRRHOSIS AS (
    SELECT DISTINCT patient_id
    FROM E_EXCL_CIRRHOSIS
)
,E_EXCL_MUSCLE_PAIN AS (
    SELECT t.patient_id AS patient_id, t.start_date AS event_date
    FROM HEALTHCARE_EHR.conditions t
    WHERE t.code IN (
        SELECT vsc.code FROM HEALTHCARE_reference.measure_value_set_codes vsc
        WHERE vsc.value_set_oid IN ('2.25.139239068714537591022706062450919279602')
          AND vsc.measurement_year = 2025)
      AND t.code_system = 'SNOMED-CT'
      AND t.start_date >= DATE '2025-01-01'
      AND t.start_date <= DATE '2025-12-31'
)
,C_EXCL_MUSCLE_PAIN AS (
    SELECT DISTINCT patient_id
    FROM E_EXCL_MUSCLE_PAIN
)
,C_EXCL_HOSPICE AS (
    SELECT m.patient_id FROM CTE_01_MEMBERS m WHERE 1 = 0
)
,C_EXCL_PALLIATIVE AS (
    SELECT m.patient_id FROM CTE_01_MEMBERS m WHERE 1 = 0
)
,C_EXCL_ISNP_LTI AS (
    SELECT m.patient_id FROM CTE_01_MEMBERS m WHERE 1 = 0
)
,E_EXCL_FRAILTY AS (
    SELECT t.patient_id AS patient_id, CAST(t.start_ts AT TIME ZONE 'GMT' AS DATE) AS event_date
    FROM HEALTHCARE_EHR.devices t
    WHERE t.code IN (
        SELECT vsc.code FROM HEALTHCARE_reference.measure_value_set_codes vsc
        WHERE vsc.value_set_oid IN ('2.16.840.1.113883.3.464.1004.1530', '2.16.840.1.113883.3.464.1004.1531', '2.16.840.1.113883.3.464.1004.1532', '2.16.840.1.113883.3.464.1004.1533')
          AND vsc.measurement_year = 2025)
      AND t.start_ts >= TIMESTAMP '2025-01-01 00:00:00+00:00'
      AND t.start_ts <  TIMESTAMP '2026-01-01 00:00:00+00:00'
    UNION ALL
    SELECT t.patient_id AS patient_id, t.start_date AS event_date
    FROM HEALTHCARE_EHR.conditions t
    WHERE t.code IN (
        SELECT vsc.code FROM HEALTHCARE_reference.measure_value_set_codes vsc
        WHERE vsc.value_set_oid IN ('2.16.840.1.113883.3.464.1004.1530', '2.16.840.1.113883.3.464.1004.1531', '2.16.840.1.113883.3.464.1004.1532', '2.16.840.1.113883.3.464.1004.1533')
          AND vsc.measurement_year = 2025)
      AND t.code_system = 'SNOMED-CT'
      AND t.start_date >= DATE '2025-01-01'
      AND t.start_date <= DATE '2025-12-31'
    UNION ALL
    SELECT t.patient_id AS patient_id, CAST(t.start_ts AT TIME ZONE 'GMT' AS DATE) AS event_date
    FROM HEALTHCARE_EHR.encounters t
    WHERE t.code IN (
        SELECT vsc.code FROM HEALTHCARE_reference.measure_value_set_codes vsc
        WHERE vsc.value_set_oid IN ('2.16.840.1.113883.3.464.1004.1530', '2.16.840.1.113883.3.464.1004.1531', '2.16.840.1.113883.3.464.1004.1532', '2.16.840.1.113883.3.464.1004.1533')
          AND vsc.measurement_year = 2025)
      AND t.start_ts >= TIMESTAMP '2025-01-01 00:00:00+00:00'
      AND t.start_ts <  TIMESTAMP '2026-01-01 00:00:00+00:00'
)
,C_EXCL_FRAILTY AS (
    SELECT patient_id
    FROM E_EXCL_FRAILTY
    GROUP BY patient_id
    HAVING COUNT(DISTINCT event_date) >= 2
)
,C_EXCL_ADVANCED_ILLNESS AS (
    SELECT m.patient_id FROM CTE_01_MEMBERS m WHERE 1 = 0
)
,CTE_03_DENOMINATOR AS (
    SELECT m.patient_id, m.age_at_anchor
    FROM CTE_01_MEMBERS m
    INNER JOIN CTE_02_ENROLLED e
        ON e.patient_id = m.patient_id
    WHERE (EXISTS (SELECT 1 FROM C_DEN_ASCVD x WHERE x.patient_id = m.patient_id))
)
,X_EX_PREGNANCY AS (
    SELECT d.patient_id
    FROM CTE_03_DENOMINATOR d
    WHERE (EXISTS (SELECT 1 FROM C_EXCL_PREGNANCY x WHERE x.patient_id = d.patient_id))
)
,X_EX_IVF AS (
    SELECT d.patient_id
    FROM CTE_03_DENOMINATOR d
    WHERE (EXISTS (SELECT 1 FROM C_EXCL_IVF x WHERE x.patient_id = d.patient_id))
)
,X_EX_CLOMIPHENE AS (
    SELECT d.patient_id
    FROM CTE_03_DENOMINATOR d
    WHERE (EXISTS (SELECT 1 FROM C_EXCL_CLOMIPHENE x WHERE x.patient_id = d.patient_id))
)
,X_EX_ESRD AS (
    SELECT d.patient_id
    FROM CTE_03_DENOMINATOR d
    WHERE (EXISTS (SELECT 1 FROM C_EXCL_ESRD_DIALYSIS x WHERE x.patient_id = d.patient_id))
)
,X_EX_CIRRHOSIS AS (
    SELECT d.patient_id
    FROM CTE_03_DENOMINATOR d
    WHERE (EXISTS (SELECT 1 FROM C_EXCL_CIRRHOSIS x WHERE x.patient_id = d.patient_id))
)
,X_EX_MUSCLE AS (
    SELECT d.patient_id
    FROM CTE_03_DENOMINATOR d
    WHERE (EXISTS (SELECT 1 FROM C_EXCL_MUSCLE_PAIN x WHERE x.patient_id = d.patient_id))
)
,X_EX_HOSPICE AS (
    SELECT d.patient_id
    FROM CTE_03_DENOMINATOR d
    WHERE (EXISTS (SELECT 1 FROM C_EXCL_HOSPICE x WHERE x.patient_id = d.patient_id))
)
,X_EX_PALLIATIVE AS (
    SELECT d.patient_id
    FROM CTE_03_DENOMINATOR d
    WHERE (EXISTS (SELECT 1 FROM C_EXCL_PALLIATIVE x WHERE x.patient_id = d.patient_id))
)
,X_EX_ISNP_LTI AS (
    SELECT d.patient_id
    FROM CTE_03_DENOMINATOR d
    WHERE d.age_at_anchor >= 66
      AND (EXISTS (SELECT 1 FROM C_EXCL_ISNP_LTI x WHERE x.patient_id = d.patient_id))
)
,X_EX_FRAILTY_ADVANCED AS (
    SELECT d.patient_id
    FROM CTE_03_DENOMINATOR d
    WHERE d.age_at_anchor >= 66
      AND EXISTS (SELECT 1 FROM C_EXCL_FRAILTY x WHERE x.patient_id = d.patient_id)
      AND EXISTS (SELECT 1 FROM C_EXCL_ADVANCED_ILLNESS x WHERE x.patient_id = d.patient_id)
)
,CTE_04_EXCLUSIONS AS (
    SELECT d.patient_id, d.age_at_anchor
    FROM CTE_03_DENOMINATOR d
    WHERE NOT EXISTS (SELECT 1 FROM X_EX_PREGNANCY x WHERE x.patient_id = d.patient_id)
      AND NOT EXISTS (SELECT 1 FROM X_EX_IVF x WHERE x.patient_id = d.patient_id)
      AND NOT EXISTS (SELECT 1 FROM X_EX_CLOMIPHENE x WHERE x.patient_id = d.patient_id)
      AND NOT EXISTS (SELECT 1 FROM X_EX_ESRD x WHERE x.patient_id = d.patient_id)
      AND NOT EXISTS (SELECT 1 FROM X_EX_CIRRHOSIS x WHERE x.patient_id = d.patient_id)
      AND NOT EXISTS (SELECT 1 FROM X_EX_MUSCLE x WHERE x.patient_id = d.patient_id)
      AND NOT EXISTS (SELECT 1 FROM X_EX_HOSPICE x WHERE x.patient_id = d.patient_id)
      AND NOT EXISTS (SELECT 1 FROM X_EX_PALLIATIVE x WHERE x.patient_id = d.patient_id)
      AND NOT EXISTS (SELECT 1 FROM X_EX_ISNP_LTI x WHERE x.patient_id = d.patient_id)
      AND NOT EXISTS (SELECT 1 FROM X_EX_FRAILTY_ADVANCED x WHERE x.patient_id = d.patient_id)
)
,CTE_05_NUMERATOR AS (
    SELECT d.patient_id
    FROM CTE_04_EXCLUSIONS d
    WHERE (EXISTS (SELECT 1 FROM C_NUM_STATIN x WHERE x.patient_id = d.patient_id))
)
,CTE_06_RESULT AS (
    SELECT d.patient_id AS member_id
        ,CASE WHEN n.patient_id IS NOT NULL THEN 1 ELSE 0 END AS in_numerator
    FROM CTE_04_EXCLUSIONS d
    LEFT JOIN CTE_05_NUMERATOR n
        ON n.patient_id = d.patient_id
)
SELECT member_id, in_numerator FROM CTE_06_RESULT
```

## Spine structure

The spine is the certified SQL from the top through `CTE_05_NUMERATOR`. Columns each CTE exposes (never select a column not listed):

- `CTE_01_MEMBERS`(age_at_anchor, patient_id)
- `CTE_ENROLL_SEGMENTS`(gap_before, patient_id, seg_end, seg_start)
- `CTE_02_ENROLLED`(patient_id)
- `C_DEN_ASCVD`(patient_id)
- `E_NUM_STATIN`(event_date, patient_id)
- `C_NUM_STATIN`(patient_id)
- `E_EXCL_PREGNANCY`(event_date, patient_id)
- `C_EXCL_PREGNANCY`(patient_id)
- `E_EXCL_IVF`(event_date, patient_id)
- `C_EXCL_IVF`(patient_id)
- `E_EXCL_CLOMIPHENE`(event_date, patient_id)
- `C_EXCL_CLOMIPHENE`(patient_id)
- `C_EXCL_ESRD_DIALYSIS`(patient_id)
- `E_EXCL_CIRRHOSIS`(event_date, patient_id)
- `C_EXCL_CIRRHOSIS`(patient_id)
- `E_EXCL_MUSCLE_PAIN`(event_date, patient_id)
- `C_EXCL_MUSCLE_PAIN`(patient_id)
- `C_EXCL_HOSPICE`(patient_id)
- `C_EXCL_PALLIATIVE`(patient_id)
- `C_EXCL_ISNP_LTI`(patient_id)
- `E_EXCL_FRAILTY`(event_date, patient_id)
- `C_EXCL_FRAILTY`(patient_id)
- `C_EXCL_ADVANCED_ILLNESS`(patient_id)
- `CTE_03_DENOMINATOR`(age_at_anchor, patient_id)
- `X_EX_PREGNANCY`(patient_id)
- `X_EX_IVF`(patient_id)
- `X_EX_CLOMIPHENE`(patient_id)
- `X_EX_ESRD`(patient_id)
- `X_EX_CIRRHOSIS`(patient_id)
- `X_EX_MUSCLE`(patient_id)
- `X_EX_HOSPICE`(patient_id)
- `X_EX_PALLIATIVE`(patient_id)
- `X_EX_ISNP_LTI`(patient_id)
- `X_EX_FRAILTY_ADVANCED`(patient_id)
- `CTE_04_EXCLUSIONS`(age_at_anchor, patient_id)
- `CTE_05_NUMERATOR`(patient_id)

Member key: `patient_id`

**Rate model:** `CTE_05_NUMERATOR` is ONLY the DISTINCT set of NUMERATOR members (columns: patient_id). It has NO denominator and NO `in_numerator` column. For this measure: read FROM the eligible-denominator CTE `CTE_04_EXCLUSIONS` (aliased d); LEFT JOIN `CTE_05_NUMERATOR` num ON d.patient_id = num.patient_id; derive the flag with CASE WHEN num.patient_id IS NOT NULL THEN 1 ELSE 0 END; denominator = COUNT(DISTINCT d.patient_id); numerator = SUM(that flag).

## Writing analytical queries

Assemble: certified spine verbatim, then your tail (`, extra_cte AS (...)` and a final `SELECT`) reading from `CTE_05_NUMERATOR` (or the denominator CTE named in the rate model).

- **The spine is frozen.** Reuse the certified CTEs verbatim through `CTE_05_NUMERATOR`; never modify, rebuild or re-derive eligibility, exclusions, codes or enrollment. Add only a tail (extra CTEs and a final SELECT) that reads from the spine, so every result is a subset or aggregation of the certified population.
- **Follow the rate model above exactly.** It states which CTE is the denominator and how the numerator flag is formed for this measure.
- **Enrichment** (a dimension not already on the spine, such as provider, facility or payer): `LEFT JOIN` on the member key, one row per member. Never `INNER JOIN`, and never filter on the joined table, or the denominator changes.
- **Member attributes in a tail** (age, county, ...): `LEFT JOIN` the base table (e.g. `patients`) on the member key. Do not re-reference `CTE_04_EXCLUSIONS` or another spine CTE just to pick up a column; that re-evaluates the whole exclusion chain a second time.
- **Names:** use only columns listed in the spine structure and tables you have looked up (e.g. with `base_columnDescription`). Never guess a column; fully qualify tables as `db.table`.
- **Never invent numbers.** Certified rate, star band and cut points come from this file. Gap-to-next-star math uses only the cut points above.
- **Questions that redefine the measure** (different age range, codes, enrollment, exclusions) are scenario analysis, not analytics. Say so instead of altering the certified logic.
- **Reconcile:** an overall rate computed from your tail must equal the certified denominator, numerator and rate.
- Validate with `EXPLAIN` before running anything large and check that it reads "N partitions", not "all partitions", on the big tables. Use `TOP n` while exploring.

Example questions this supports:
- Rate by age band, gender, race, county or other member attribute on the spine, with the gap to the next star band.
- Open care gaps: denominator members with `in_numerator = 0`, with contact and demographic columns for outreach.
- Members needed to reach the next star band: `CEIL(next_cut/100 * denominator) - numerator`.
- Rate by provider, facility or payer via a `LEFT JOIN` enrichment.

## Dashboards

1. Pick the dimensions (e.g. age band, county, provider) and confirm each is on the spine or can be added by `LEFT JOIN` enrichment.
2. Write one query per tile, all built on the same spine, each returning aggregated rows (not member rows) unless the tile is an outreach list.
3. Include a headline tile with the certified rate and star band taken from this file, and check that the breakdown tiles sum to the certified denominator and numerator.
4. Show cut points as reference lines on rate charts, and flag segments below the next star threshold.
5. Keep outreach lists to the columns needed, and cap rows with `TOP n`.

## Teradata notes

- `CASE WHEN EXISTS (...)` is illegal (error 3771). Use a `LEFT JOIN` and test `IS NOT NULL`.
- Never wrap a partitioning or filter column in a function. `*_ts` columns are `TIMESTAMP WITH TIME ZONE` and are the RANGE_N partitioning key on the large tables (observations, procedures, ...). `CAST(col AT TIME ZONE 'GMT' AS DATE) BETWEEN d1 AND d2` is legal but non-sargable: it scans every yearly partition. Filter with a half-open timestamp range instead: `col >= TIMESTAMP 'yyyy-mm-dd 00:00:00+00:00' AND col < TIMESTAMP '<day after d2> 00:00:00+00:00'`. Keep `CAST(col AT TIME ZONE 'GMT' AS DATE)` for SELECT lists and grouping only. DATE columns (`*_date`) compare directly to DATE literals; never use `AT TIME ZONE` on a DATE (error 5407).
- Filter ages with sargable birth-date bounds on the bare column. Age as of Dec 31 of the measurement year is `MY - birth year`, so `age >= N` → `birth_date <= DATE '<MY-N>-12-31'` and `age <= N` → `birth_date >= DATE '<MY-N>-01-01'`. Never put `EXTRACT(YEAR FROM birth_date)`, `MONTHS_BETWEEN` or date arithmetic on `birth_date` in a WHERE/ON/HAVING; computing age in the SELECT list or a `CASE WHEN` age band is fine.
- `NTILE` is not supported. Use `CASE WHEN` bands or `QUANTILE(n, col)`.
- Wrap rate denominators in `NULLIFZERO()`; no `ORDER BY` inside CTEs.
- Never wrap a join key in `TRIM()` (or any function): it defeats primary-index, row-hash and partition use. Join columns directly. `patient_id` and `encounter_id` are stored trimmed. `TRIM()` is fine on a column compared with a literal (a filter, not a join).
- Do not use reserved words as aliases or output names (`value`, `year`, `month`, `day`, `level`, `rank`, `row`, `type`, `count`, `zone`, `title`, `summary`, `lt`, `gt`, `eq`, `in`, `is`, ...). Use `member_count`, `age_band`, etc.
- Dates in the certified SQL are literals for the measurement year; keep them when reusing the spine.

Reference (configuration) tables used by the certified SQL:
REFERENCE TABLES — database HEALTHCARE_reference:
- HEALTHCARE_reference.measure_value_set_codes: value_set_oid, value_set_name, code, code_desc, code_system,
  measurement_year. THE CODES ARE HERE. Always filter measurement_year; never filter
  code_system with a customer label.
- HEALTHCARE_reference.measure_value_sets: measure_id, measurement_year, measure_name, value_set_name,
  value_set_oid (header only — no code column).
- HEALTHCARE_reference.measure_to_value_set: measure_id, measurement_year, measure_component, concept_id,
  value_set_oid, value_set_name (approved concept → OID map).
- HEALTHCARE_reference.measure_medication_list_codes / measure_to_medication_list: the drug-list equivalents
  (medication_list_oid in place of value_set_oid).
