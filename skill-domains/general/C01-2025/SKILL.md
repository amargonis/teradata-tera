---
name: stars-c01-2025
description: >-
  STARS measure C01 (Breast Cancer Screening), measurement year 2025. Trigger when the user asks about
  C01 or "Breast Cancer Screening", e.g. "what is our C01 rate", "C01 star rating", "show C01 care gaps",
  "who is missing C01", "break C01 down by age/provider/region", or to build a C01 dashboard.
  Uses the approved, EXPLAIN-validated certified Teradata SQL as the single source of truth for the
  denominator, numerator, rate and star band, and writes analytical queries on top of it.
---

# C01 — Breast Cancer Screening (2025)

The percentage of women MA enrollees 50 to 74 years of age as of December 31 of the measurement year who had a mammogram to screen for breast cancer in the past two years.

- **Program:** STARS  |  **Measurement year:** 2025
- **Customer data:** database `HEALTHCARE_EHR`; **reference database:** `HEALTHCARE_reference`
- **Source tables:** `HEALTHCARE_EHR.claim_transactions`, `HEALTHCARE_EHR.conditions`, `HEALTHCARE_EHR.devices`, `HEALTHCARE_EHR.encounters`, `HEALTHCARE_EHR.imaging_studies`, `HEALTHCARE_EHR.observations`, `HEALTHCARE_EHR.patients`, `HEALTHCARE_EHR.payer_transitions`, `HEALTHCARE_EHR.payers`, `HEALTHCARE_EHR.procedures`, `HEALTHCARE_reference.measure_value_set_codes`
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
| Certified rate | 10.79% |
| Star band | 1 |
| Denominator | 4440 |
| Numerator | 479 |
| Run time | 2026-11-23 15:31:36 |

### Star cut points

- 1 Star: < 53 %
- 2 Stars: >= 53 % to < 67 %
- 3 Stars: >= 67 % to < 75 %
- 4 Stars: >= 75 % to < 82 %
- 5 Stars: >= 82 %

## Population funnel (QA at SQL build)

Members at each stage of the certified SQL when it was built. Use it to reconcile any breakdown you produce.

| Stage | Members |
|---|---|
| Members (age, gender, alive) | 12,033 |
| Enrolled (plan type, continuity) | 35,861 |
| Denominator | 4,497 |
| After exclusions | 4,440 |
| Numerator | 479 |

Rate from the funnel (numerator / after exclusions): 10.79%.

Denominator members matching each exclusion rule (a member can match several):

- EXCL_HOSPICE_RULE: 57 — Hospice or hospice services any time during the measurement year.
- EXCL_PALLIATIVE_RULE: 0 — Palliative care any time during the measurement year.
- EXCL_INSTITUTIONAL_RULE: 0 — Members 66+ enrolled in an I-SNP or living long-term in an institution any time during the measurement year.
- EXCL_FRAILTY_ADV_ILLNESS_RULE: 0 — Members 66+ with at least two frailty indications AND at least two advanced illness encounters during the measurement year.
- EXCL_BILATERAL_MASTECTOMY_RULE: 0 — Bilateral mastectomy or history of bilateral mastectomy any time through December 31 of the measurement year.

Denominator members with each concept's qualifying event:

- NUM_MAMMOGRAM: 509
- EXCL_HOSPICE: 57
- EXCL_PALLIATIVE: 0
- EXCL_ISNP: 0
- EXCL_LTI: 0
- EXCL_FRAILTY: 0
- EXCL_ADVANCED_ILLNESS: 0
- EXCL_BILATERAL_MASTECTOMY: 0
- EXCL_MASTECTOMY_BOTH_SIDES: 0

QA flags raised when the SQL was built:

- **WARN** RATE_ONE_STAR: Rate 10.8% is in the 1-star band (< 53) — check numerator windows and mappings

## Measure definition (Spec 1, approved)

| Field | Value |
|---|---|
| Measure | C01 |
| Program | STARS |
| Measurement year | 2025 |
| Status | ACTIVE |
| Version | 2 |
| Grain | member |
| Source | stars_2025.pdf |

The percentage of women MA enrollees 50 to 74 years of age as of December 31 of the measurement year who had a mammogram to screen for breast cancer in the past two years.

### Denominator

- **Age** (as of 2025-12-31): 50–74
- **Gender**: F
- **Alive at end of period**: yes
- **Plan types**: Medicare Advantage
- **Enrollment**: continuous through 2024–2025; up to 1 gap(s) of ≤ 45 days per year; enrolled on Dec 31

> “The percentage of women MA enrollees 50 to 74 years of age (denominator) as of December 31 of the measurement year who had a mammogram to screen for breast cancer in the past two years (numerator).” (p. 37)

### Numerator

Member is compliant if **any** of: NUM_MAMMOGRAM

### Exclusions

- **EXCL_HOSPICE_RULE** — Hospice or hospice services any time during the measurement year.: any of EXCL_HOSPICE

> “Members in hospice or using hospice services any time during the measurement period.” (p. 37)

- **EXCL_PALLIATIVE_RULE** — Palliative care any time during the measurement year.: any of EXCL_PALLIATIVE

> “Members receiving palliative care any time during the measurement period.” (p. 37)

- **EXCL_INSTITUTIONAL_RULE** — Members 66+ enrolled in an I-SNP or living long-term in an institution any time during the measurement year.: any of EXCL_ISNP, EXCL_LTI (ages ≥ 66)

> “Medicare members 66 years of age and older as of December 31 of the measurement year who meet either of the following: – Enrolled in an Institutional SNP (I-SNP) any time during the measurement year. – Living long-term in an institution any time during the measurement year” (p. 37)

- **EXCL_FRAILTY_ADV_ILLNESS_RULE** — Members 66+ with at least two frailty indications AND at least two advanced illness encounters during the measurement year.: all of EXCL_FRAILTY, EXCL_ADVANCED_ILLNESS (ages ≥ 66)

> “Members 66 years of age and older as of December 31 of the measurement year with frailty and advanced illness during the measurement year. Members must meet BOTH of the following frailty and advanced illness criteria to be excluded” (p. 37)

- **EXCL_BILATERAL_MASTECTOMY_RULE** — Bilateral mastectomy or history of bilateral mastectomy any time through December 31 of the measurement year.: any of EXCL_BILATERAL_MASTECTOMY, EXCL_MASTECTOMY_BOTH_SIDES

> “Members who had a bilateral mastectomy or both right and left unilateral mastectomies any time during the member’s history through December 31 of the measurement year.” (p. 37)

### Concepts

| Concept | Component | Kind | Window | Rule | Value sets |
|---|---|---|---|---|---|
| NUM_MAMMOGRAM | NUMERATOR | event | 2024-01-01 → 2025-12-31 | at least one event | Mammography (2.16.840.1.113883.3.464.1004.1168) |
| EXCL_HOSPICE | EXCLUSION | event | 2025-01-01 → 2025-12-31 | at least one event | Hospice Encounter (2.16.840.1.113883.3.464.1004.1761); Hospice Intervention (2.16.840.1.113883.3.464.1004.1762) |
| EXCL_PALLIATIVE | EXCLUSION | event | 2025-01-01 → 2025-12-31 | at least one event | Palliative Care Encounter (2.16.840.1.113883.3.464.1004.1450); Palliative Care Assessment (2.16.840.1.113883.3.464.1004.2225); Palliative Care Intervention (2.16.840.1.113883.3.464.1004.2224) |
| EXCL_ISNP | EXCLUSION | custom | 2025-01-01 → 2025-12-31 | custom: Member enrolled in an Institutional SNP (I-SNP) any time during the measurement year, identified from plan enrollment data. | — |
| EXCL_LTI | EXCLUSION | custom | 2025-01-01 → 2025-12-31 | custom: Member has an LTI (long-term institutional) flag in the Monthly Membership Detail Data File any time during the measurement year. Use the run date of the file to determine if a member had an LTI flag during the measurement year. | — |
| EXCL_FRAILTY | EXCLUSION | event | 2025-01-01 → 2025-12-31 | ≥ 2 events on different dates | Frailty Device (2.16.840.1.113883.3.464.1004.1530); Frailty Diagnosis (2.16.840.1.113883.3.464.1004.1531); Frailty Encounter (2.16.840.1.113883.3.464.1004.1532); Frailty Symptom (2.16.840.1.113883.3.464.1004.1533) |
| EXCL_ADVANCED_ILLNESS | EXCLUSION | custom | 2025-01-01 → 2025-12-31 | custom: At least two encounters (outpatient, observation, ED, telephone visit, e-visit/virtual check-in, nonacute inpatient encounter, or nonacute inpatient discharge) on different dates of service during the measurement year, each carrying an Advanced Illness diagnosis. Visit type need not be the same for the two visits. | Advanced Illness (2.16.840.1.113883.3.464.1004.1465); Outpatient (2.16.840.1.113883.3.464.1004.1202); Observation Stay (2.16.840.1.113883.3.464.1004.1461); ED (2.16.840.1.113883.3.464.1004.1086); Telephone Visits (2.16.840.1.113883.3.464.1004.1246); Online Assessments (2.16.840.1.113883.3.464.1004.1446); Nonacute Inpatient Stay (2.16.840.1.113883.3.464.1004.1398) |
| EXCL_BILATERAL_MASTECTOMY | EXCLUSION | event | any time → 2025-12-31 | at least one event | Bilateral Mastectomy (2.16.840.1.113883.3.464.1004.1042); History of Bilateral Mastectomy (2.16.840.1.113883.3.464.1004.1331) |
| EXCL_MASTECTOMY_BOTH_SIDES | EXCLUSION | custom | any time → 2025-12-31 | custom: Member excluded if there is evidence of mastectomy/absence on BOTH the left side (unilateral mastectomy with left-side modifier, left unilateral mastectomy, or absence of left breast) AND the right side (unilateral mastectomy with right-side modifier, right unilateral mastectomy, or absence of right breast), on the same or different dates of service, any time through December 31 of the measurement year. | Unilateral Mastectomy (2.16.840.1.113883.3.464.1004.1256); Clinical Unilateral Mastectomy (2.16.840.1.113883.3.464.1004.1948); Unilateral Mastectomy Left (2.16.840.1.113883.3.464.1004.1334); Unilateral Mastectomy Right (2.16.840.1.113883.3.464.1004.1335); Absence of Left Breast (2.16.840.1.113883.3.464.1004.1329); Absence of Right Breast (2.16.840.1.113883.3.464.1004.1330) |

#### NUM_MAMMOGRAM — A mammogram to screen for breast cancer during the measurement year or the year prior to the measurement year.

- Domain: procedure; window 2024-01-01 → 2025-12-31; at least one event
- Notes: Past two years = MY and the year prior to MY.

> “who had a mammogram to screen for breast cancer in the past two years (numerator).” (p. 37)

#### EXCL_HOSPICE — Members in hospice or using hospice services any time during the measurement year.

- Domain: encounter; window 2025-01-01 → 2025-12-31; at least one event

> “Members in hospice or using hospice services any time during the measurement period.” (p. 37)

#### EXCL_PALLIATIVE — Members receiving palliative care any time during the measurement year.

- Domain: encounter; window 2025-01-01 → 2025-12-31; at least one event

> “Members receiving palliative care any time during the measurement period.” (p. 37)

#### EXCL_ISNP — Enrolled in an Institutional SNP (I-SNP) any time during the measurement year (for members 66+).

- Domain: other; window 2025-01-01 → 2025-12-31; custom: Member enrolled in an Institutional SNP (I-SNP) any time during the measurement year, identified from plan enrollment data.

> “Enrolled in an Institutional SNP (I-SNP) any time during the measurement year.” (p. 37)

#### EXCL_LTI — Living long-term in an institution any time during the measurement year as identified by the LTI flag (for members 66+).

- Domain: other; window 2025-01-01 → 2025-12-31; custom: Member has an LTI (long-term institutional) flag in the Monthly Membership Detail Data File any time during the measurement year. Use the run date of the file to determine if a member had an LTI flag during the measurement year.

> “Living long-term in an institution any time during the measurement year as identified by the LTI flag in the Monthly Membership Detail Data File.” (p. 37)

#### EXCL_FRAILTY — At least two indications of frailty with different dates of service during the measurement year.

- Domain: other; window 2025-01-01 → 2025-12-31; ≥ 2 events on different dates

> “At least two indications of frailty with different dates of service during the measurement period.” (p. 37)

#### EXCL_ADVANCED_ILLNESS — At least two outpatient, observation, ED, telephone, e-visit/virtual check-in, or nonacute inpatient encounters/discharges on different dates of service, each with an advanced illness diagnosis.

- Domain: diagnosis; window 2025-01-01 → 2025-12-31; custom: At least two encounters (outpatient, observation, ED, telephone visit, e-visit/virtual check-in, nonacute inpatient encounter, or nonacute inpatient discharge) on different dates of service during the measurement year, each carrying an Advanced Illness diagnosis. Visit type need not be the same for the two visits.

> “At least two outpatient visits, observation visits, ED visits, telephone visits, e-visits or virtual check-ins, or nonacute inpatient encounters or nonacute inpatient discharges on different dates of service, with an advanced illness diagnosis.” (p. 37)

#### EXCL_BILATERAL_MASTECTOMY — Bilateral mastectomy or history of bilateral mastectomy any time through December 31 of the measurement year.

- Domain: procedure; window any time → 2025-12-31; at least one event
- Notes: Bilateral mastectomy, unilateral mastectomy with bilateral modifier, two unilateral mastectomies with bilateral modifier, and history of bilateral mastectomy all meet this criterion.

> “Members who had a bilateral mastectomy or both right and left unilateral mastectomies any time during the member’s history through December 31 of the measurement year.” (p. 37)

#### EXCL_MASTECTOMY_BOTH_SIDES — Any combination of procedures/diagnoses indicating a mastectomy on both the left and right side (same or different dates of service).

- Domain: procedure; window any time → 2025-12-31; custom: Member excluded if there is evidence of mastectomy/absence on BOTH the left side (unilateral mastectomy with left-side modifier, left unilateral mastectomy, or absence of left breast) AND the right side (unilateral mastectomy with right-side modifier, right unilateral mastectomy, or absence of right breast), on the same or different dates of service, any time through December 31 of the measurement year.

> “Any combination of the following that indicate a mastectomy on both the left and right side on the same or on different dates of service” (p. 37)

### Rate and cut points

- Direction: higher is better
- Minimum denominator: 30

| Stars | Range |
|---|---|
| 1 | < 53 % |
| 2 | >= 53 % to < 67 % |
| 3 | >= 67 % to < 75 % |
| 4 | >= 75 % to < 82 % |
| 5 | >= 82 % |

> “General Trend: Higher is better” (p. 39)

### Open questions for the reviewer

- Enrollment criteria (continuous enrollment span, allowed gaps, anchor date) are not stated in the source text; assumed standard NCQA HEDIS BCS: continuous enrollment for the MY and the year prior to the MY, allowing one gap of up to 45 days per year, enrolled on December 31 of the MY.
- The metric states ages 50-74 while the Description states 52-74; used the Metric's 50-74 for the denominator age range.
- Advanced illness frailty criterion combines encounter value sets with the Advanced Illness diagnosis value set across two visits; modeled as custom. The precise encounter value sets to use (e.g. e-visit/virtual check-in handled via Online Assessments) should be confirmed against the HEDIS value set directory.
- Mastectomy both-sides logic requires left+right modifier combinations that are not fully representable by single value sets; modeled as custom and should be verified against the HEDIS BCS exclusion specification.

## Organization rules applied

Organization policy the specs and SQL were built with; honour it when you interpret or extend the measure.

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
    WHERE p.birth_date >= DATE '1951-01-01'
      AND p.birth_date <= DATE '1975-12-31'
      AND p.gender = 'F'
      AND (p.death_date IS NULL OR p.death_date > DATE '2025-12-31')
)
,CTE_ENROLL_SEGMENTS AS (
    SELECT patient_id, seg_start, seg_end
        ,CASE WHEN prev_end IS NULL THEN seg_start - DATE '2024-01-01'
              ELSE seg_start - prev_end - 1 END AS gap_before
    FROM (
        SELECT patient_id, seg_start, seg_end
            ,MAX(seg_end) OVER (PARTITION BY patient_id ORDER BY seg_start, seg_end
                                ROWS BETWEEN UNBOUNDED PRECEDING AND 1 PRECEDING) AS prev_end
        FROM (
            SELECT en.patient_id AS patient_id
                ,CASE WHEN CAST(en.start_year AT TIME ZONE 'GMT' AS DATE) < DATE '2024-01-01' THEN DATE '2024-01-01' ELSE CAST(en.start_year AT TIME ZONE 'GMT' AS DATE) END AS seg_start
                ,CASE WHEN CAST(en.end_year AT TIME ZONE 'GMT' AS DATE) > DATE '2025-12-31' THEN DATE '2025-12-31' ELSE CAST(en.end_year AT TIME ZONE 'GMT' AS DATE) END AS seg_end
            FROM HEALTHCARE_EHR.payer_transitions en
            INNER JOIN HEALTHCARE_EHR.payers pl
                ON en.primary_payer_id = pl.payer_id
            WHERE pl.payer IN ('Medicare')
              AND en.start_year <  TIMESTAMP '2026-01-01 00:00:00+00:00'
              AND en.end_year >= TIMESTAMP '2024-01-01 00:00:00+00:00'
        ) c
    ) w
)
,CTE_02_ENROLLED AS (
    SELECT patient_id
    FROM CTE_ENROLL_SEGMENTS
    GROUP BY patient_id
    HAVING SUM(CASE WHEN gap_before > 0 THEN 1 ELSE 0 END) + CASE WHEN (DATE '2025-12-31' - MAX(seg_end)) > 0 THEN 1 ELSE 0 END <= 2
       AND MAX(CASE WHEN gap_before > 0 THEN gap_before ELSE 0 END) <= 45
       AND (DATE '2025-12-31' - MAX(seg_end)) <= 0
)
,E_NUM_MAMMOGRAM AS (
    SELECT t.patient_id AS patient_id, CAST(t.start_ts AT TIME ZONE 'GMT' AS DATE) AS event_date
    FROM HEALTHCARE_EHR.procedures t
    WHERE t.code IN (
        SELECT vsc.code FROM HEALTHCARE_reference.measure_value_set_codes vsc
        WHERE vsc.value_set_oid IN ('2.16.840.1.113883.3.464.1004.1168')
          AND vsc.measurement_year = 2025)
      AND t.code_system = 'SNOMED-CT'
      AND t.start_ts >= TIMESTAMP '2024-01-01 00:00:00+00:00'
      AND t.start_ts <  TIMESTAMP '2026-01-01 00:00:00+00:00'
    UNION ALL
    SELECT t.patient_id AS patient_id, CAST(t.start_ts AT TIME ZONE 'GMT' AS DATE) AS event_date
    FROM HEALTHCARE_EHR.claim_transactions t
    WHERE t.procedure_code IN (
        SELECT vsc.code FROM HEALTHCARE_reference.measure_value_set_codes vsc
        WHERE vsc.value_set_oid IN ('2.16.840.1.113883.3.464.1004.1168')
          AND vsc.measurement_year = 2025)
      AND t.start_ts >= TIMESTAMP '2024-01-01 00:00:00+00:00'
      AND t.start_ts <  TIMESTAMP '2026-01-01 00:00:00+00:00'
    UNION ALL
    SELECT t.patient_id AS patient_id, CAST(t.study_ts AT TIME ZONE 'GMT' AS DATE) AS event_date
    FROM HEALTHCARE_EHR.imaging_studies t
    WHERE t.procedure_code IN (
        SELECT vsc.code FROM HEALTHCARE_reference.measure_value_set_codes vsc
        WHERE vsc.value_set_oid IN ('2.16.840.1.113883.3.464.1004.1168')
          AND vsc.measurement_year = 2025)
      AND t.study_ts >= TIMESTAMP '2024-01-01 00:00:00+00:00'
      AND t.study_ts <  TIMESTAMP '2026-01-01 00:00:00+00:00'
)
,C_NUM_MAMMOGRAM AS (
    SELECT DISTINCT patient_id
    FROM E_NUM_MAMMOGRAM
)
,E_EXCL_HOSPICE AS (
    SELECT t.patient_id AS patient_id, CAST(t.start_ts AT TIME ZONE 'GMT' AS DATE) AS event_date
    FROM HEALTHCARE_EHR.encounters t
    WHERE t.code IN (
        SELECT vsc.code FROM HEALTHCARE_reference.measure_value_set_codes vsc
        WHERE vsc.value_set_oid IN ('2.16.840.1.113883.3.464.1004.1761', '2.16.840.1.113883.3.464.1004.1762')
          AND vsc.measurement_year = 2025)
      AND t.start_ts >= TIMESTAMP '2025-01-01 00:00:00+00:00'
      AND t.start_ts <  TIMESTAMP '2026-01-01 00:00:00+00:00'
    UNION ALL
    SELECT t.patient_id AS patient_id, CAST(t.start_ts AT TIME ZONE 'GMT' AS DATE) AS event_date
    FROM HEALTHCARE_EHR.procedures t
    WHERE t.code IN (
        SELECT vsc.code FROM HEALTHCARE_reference.measure_value_set_codes vsc
        WHERE vsc.value_set_oid IN ('2.16.840.1.113883.3.464.1004.1761', '2.16.840.1.113883.3.464.1004.1762')
          AND vsc.measurement_year = 2025)
      AND t.code_system = 'SNOMED-CT'
      AND t.start_ts >= TIMESTAMP '2025-01-01 00:00:00+00:00'
      AND t.start_ts <  TIMESTAMP '2026-01-01 00:00:00+00:00'
)
,C_EXCL_HOSPICE AS (
    SELECT DISTINCT patient_id
    FROM E_EXCL_HOSPICE
)
,E_EXCL_PALLIATIVE AS (
    SELECT t.patient_id AS patient_id, CAST(t.start_ts AT TIME ZONE 'GMT' AS DATE) AS event_date
    FROM HEALTHCARE_EHR.encounters t
    WHERE t.code IN (
        SELECT vsc.code FROM HEALTHCARE_reference.measure_value_set_codes vsc
        WHERE vsc.value_set_oid IN ('2.16.840.1.113883.3.464.1004.1450', '2.16.840.1.113883.3.464.1004.2225', '2.16.840.1.113883.3.464.1004.2224')
          AND vsc.measurement_year = 2025)
      AND t.start_ts >= TIMESTAMP '2025-01-01 00:00:00+00:00'
      AND t.start_ts <  TIMESTAMP '2026-01-01 00:00:00+00:00'
    UNION ALL
    SELECT t.patient_id AS patient_id, CAST(t.start_ts AT TIME ZONE 'GMT' AS DATE) AS event_date
    FROM HEALTHCARE_EHR.procedures t
    WHERE t.code IN (
        SELECT vsc.code FROM HEALTHCARE_reference.measure_value_set_codes vsc
        WHERE vsc.value_set_oid IN ('2.16.840.1.113883.3.464.1004.1450', '2.16.840.1.113883.3.464.1004.2225', '2.16.840.1.113883.3.464.1004.2224')
          AND vsc.measurement_year = 2025)
      AND t.code_system = 'SNOMED-CT'
      AND t.start_ts >= TIMESTAMP '2025-01-01 00:00:00+00:00'
      AND t.start_ts <  TIMESTAMP '2026-01-01 00:00:00+00:00'
    UNION ALL
    SELECT t.patient_id AS patient_id, CAST(t.observation_ts AT TIME ZONE 'GMT' AS DATE) AS event_date
    FROM HEALTHCARE_EHR.observations t
    WHERE t.code IN (
        SELECT vsc.code FROM HEALTHCARE_reference.measure_value_set_codes vsc
        WHERE vsc.value_set_oid IN ('2.16.840.1.113883.3.464.1004.1450', '2.16.840.1.113883.3.464.1004.2225', '2.16.840.1.113883.3.464.1004.2224')
          AND vsc.measurement_year = 2025)
      AND t.observation_ts >= TIMESTAMP '2025-01-01 00:00:00+00:00'
      AND t.observation_ts <  TIMESTAMP '2026-01-01 00:00:00+00:00'
)
,C_EXCL_PALLIATIVE AS (
    SELECT DISTINCT patient_id
    FROM E_EXCL_PALLIATIVE
)
,C_EXCL_ISNP AS (
    SELECT m.patient_id FROM CTE_01_MEMBERS m WHERE 1 = 0
)
,C_EXCL_LTI AS (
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
    UNION ALL
    SELECT t.patient_id AS patient_id, CAST(t.observation_ts AT TIME ZONE 'GMT' AS DATE) AS event_date
    FROM HEALTHCARE_EHR.observations t
    WHERE t.code IN (
        SELECT vsc.code FROM HEALTHCARE_reference.measure_value_set_codes vsc
        WHERE vsc.value_set_oid IN ('2.16.840.1.113883.3.464.1004.1530', '2.16.840.1.113883.3.464.1004.1531', '2.16.840.1.113883.3.464.1004.1532', '2.16.840.1.113883.3.464.1004.1533')
          AND vsc.measurement_year = 2025)
      AND t.observation_ts >= TIMESTAMP '2025-01-01 00:00:00+00:00'
      AND t.observation_ts <  TIMESTAMP '2026-01-01 00:00:00+00:00'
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
,E_EXCL_BILATERAL_MASTECTOMY AS (
    SELECT t.patient_id AS patient_id, CAST(t.start_ts AT TIME ZONE 'GMT' AS DATE) AS event_date
    FROM HEALTHCARE_EHR.procedures t
    WHERE t.code IN (
        SELECT vsc.code FROM HEALTHCARE_reference.measure_value_set_codes vsc
        WHERE vsc.value_set_oid IN ('2.16.840.1.113883.3.464.1004.1042', '2.16.840.1.113883.3.464.1004.1331')
          AND vsc.measurement_year = 2025)
      AND t.code_system = 'SNOMED-CT'
      AND t.start_ts <  TIMESTAMP '2026-01-01 00:00:00+00:00'
    UNION ALL
    SELECT t.patient_id AS patient_id, t.start_date AS event_date
    FROM HEALTHCARE_EHR.conditions t
    WHERE t.code IN (
        SELECT vsc.code FROM HEALTHCARE_reference.measure_value_set_codes vsc
        WHERE vsc.value_set_oid IN ('2.16.840.1.113883.3.464.1004.1042', '2.16.840.1.113883.3.464.1004.1331')
          AND vsc.measurement_year = 2025)
      AND t.code_system = 'SNOMED-CT'
      AND t.start_date <= DATE '2025-12-31'
)
,C_EXCL_BILATERAL_MASTECTOMY AS (
    SELECT DISTINCT patient_id
    FROM E_EXCL_BILATERAL_MASTECTOMY
)
,C_EXCL_MASTECTOMY_BOTH_SIDES AS (
    SELECT m.patient_id FROM CTE_01_MEMBERS m WHERE 1 = 0
)
,CTE_03_DENOMINATOR AS (
    SELECT m.patient_id, m.age_at_anchor
    FROM CTE_01_MEMBERS m
    INNER JOIN CTE_02_ENROLLED e
        ON e.patient_id = m.patient_id
)
,X_EXCL_HOSPICE_RULE AS (
    SELECT d.patient_id
    FROM CTE_03_DENOMINATOR d
    WHERE (EXISTS (SELECT 1 FROM C_EXCL_HOSPICE x WHERE x.patient_id = d.patient_id))
)
,X_EXCL_PALLIATIVE_RULE AS (
    SELECT d.patient_id
    FROM CTE_03_DENOMINATOR d
    WHERE (EXISTS (SELECT 1 FROM C_EXCL_PALLIATIVE x WHERE x.patient_id = d.patient_id))
)
,X_EXCL_INSTITUTIONAL_RULE AS (
    SELECT d.patient_id
    FROM CTE_03_DENOMINATOR d
    WHERE d.age_at_anchor >= 66
      AND (EXISTS (SELECT 1 FROM C_EXCL_ISNP x WHERE x.patient_id = d.patient_id)
         OR EXISTS (SELECT 1 FROM C_EXCL_LTI x WHERE x.patient_id = d.patient_id))
)
,X_EXCL_FRAILTY_ADV_ILLNESS_RULE AS (
    SELECT d.patient_id
    FROM CTE_03_DENOMINATOR d
    WHERE d.age_at_anchor >= 66
      AND EXISTS (SELECT 1 FROM C_EXCL_FRAILTY x WHERE x.patient_id = d.patient_id)
      AND EXISTS (SELECT 1 FROM C_EXCL_ADVANCED_ILLNESS x WHERE x.patient_id = d.patient_id)
)
,X_EXCL_BILATERAL_MASTECTOMY_RULE AS (
    SELECT d.patient_id
    FROM CTE_03_DENOMINATOR d
    WHERE (EXISTS (SELECT 1 FROM C_EXCL_BILATERAL_MASTECTOMY x WHERE x.patient_id = d.patient_id)
         OR EXISTS (SELECT 1 FROM C_EXCL_MASTECTOMY_BOTH_SIDES x WHERE x.patient_id = d.patient_id))
)
,CTE_04_EXCLUSIONS AS (
    SELECT d.patient_id, d.age_at_anchor
    FROM CTE_03_DENOMINATOR d
    WHERE NOT EXISTS (SELECT 1 FROM X_EXCL_HOSPICE_RULE x WHERE x.patient_id = d.patient_id)
      AND NOT EXISTS (SELECT 1 FROM X_EXCL_PALLIATIVE_RULE x WHERE x.patient_id = d.patient_id)
      AND NOT EXISTS (SELECT 1 FROM X_EXCL_INSTITUTIONAL_RULE x WHERE x.patient_id = d.patient_id)
      AND NOT EXISTS (SELECT 1 FROM X_EXCL_FRAILTY_ADV_ILLNESS_RULE x WHERE x.patient_id = d.patient_id)
      AND NOT EXISTS (SELECT 1 FROM X_EXCL_BILATERAL_MASTECTOMY_RULE x WHERE x.patient_id = d.patient_id)
)
,CTE_05_NUMERATOR AS (
    SELECT d.patient_id
    FROM CTE_04_EXCLUSIONS d
    WHERE (EXISTS (SELECT 1 FROM C_NUM_MAMMOGRAM x WHERE x.patient_id = d.patient_id))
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
- `E_NUM_MAMMOGRAM`(event_date, patient_id)
- `C_NUM_MAMMOGRAM`(patient_id)
- `E_EXCL_HOSPICE`(event_date, patient_id)
- `C_EXCL_HOSPICE`(patient_id)
- `E_EXCL_PALLIATIVE`(event_date, patient_id)
- `C_EXCL_PALLIATIVE`(patient_id)
- `C_EXCL_ISNP`(patient_id)
- `C_EXCL_LTI`(patient_id)
- `E_EXCL_FRAILTY`(event_date, patient_id)
- `C_EXCL_FRAILTY`(patient_id)
- `C_EXCL_ADVANCED_ILLNESS`(patient_id)
- `E_EXCL_BILATERAL_MASTECTOMY`(event_date, patient_id)
- `C_EXCL_BILATERAL_MASTECTOMY`(patient_id)
- `C_EXCL_MASTECTOMY_BOTH_SIDES`(patient_id)
- `CTE_03_DENOMINATOR`(age_at_anchor, patient_id)
- `X_EXCL_HOSPICE_RULE`(patient_id)
- `X_EXCL_PALLIATIVE_RULE`(patient_id)
- `X_EXCL_INSTITUTIONAL_RULE`(patient_id)
- `X_EXCL_FRAILTY_ADV_ILLNESS_RULE`(patient_id)
- `X_EXCL_BILATERAL_MASTECTOMY_RULE`(patient_id)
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
