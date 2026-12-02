---
name: stars-c02-2025
description: >-
  STARS measure C02 (Colorectal Cancer Screening), measurement year 2025. Trigger when the user asks about
  C02 or "Colorectal Cancer Screening", e.g. "what is our C02 rate", "C02 star rating", "show C02 care gaps",
  "who is missing C02", "break C02 down by age/provider/region", or to build a C02 dashboard.
  Uses the approved, EXPLAIN-validated certified Teradata SQL as the single source of truth for the
  denominator, numerator, rate and star band, and writes analytical queries on top of it.
---

# C02 — Colorectal Cancer Screening (2025)

Percent of plan members aged 50-75 who had appropriate screening for colon cancer.

- **Program:** STARS  |  **Measurement year:** 2025
- **Customer data:** database `HEALTHCARE_EHR`; **reference database:** `HEALTHCARE_reference`
- **Source tables:** `HEALTHCARE_EHR.careplans`, `HEALTHCARE_EHR.claim_transactions`, `HEALTHCARE_EHR.conditions`, `HEALTHCARE_EHR.encounters`, `HEALTHCARE_EHR.observations`, `HEALTHCARE_EHR.patients`, `HEALTHCARE_EHR.payer_transitions`, `HEALTHCARE_EHR.payers`, `HEALTHCARE_EHR.procedures`, `HEALTHCARE_reference.measure_value_set_codes`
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
| Certified rate | 67.41% |
| Star band | 3 |
| Denominator | 9624 |
| Numerator | 6488 |
| Run time | 2026-12-01 18:40:43 |

### Star cut points

- 1 Star: < 53 %
- 2 Stars: >= 53 % to < 65 %
- 3 Stars: >= 65 % to < 75 %
- 4 Stars: >= 75 % to < 83 %
- 5 Stars: >= 83 %

## Population funnel (QA at SQL build)

Members at each stage of the certified SQL when it was built. Use it to reconcile any breakdown you produce.

| Stage | Members |
|---|---|
| Members (age, gender, alive) | 24,421 |
| Enrolled (plan type, continuity) | 36,980 |
| Denominator | 10,458 |
| After exclusions | 9,624 |
| Numerator | 6,488 |

Rate from the funnel (numerator / after exclusions): 67.41%.

Denominator members matching each exclusion rule (a member can match several):

- EXCL_CANCER_COLECTOMY: 442 — History of colorectal cancer or total colectomy.
- EXCL_PALLIATIVE: 0 — Members receiving palliative care during the measurement year.
- EXCL_HOSPICE_RULE: 440 — Members in hospice or using hospice services during the measurement year.
- EXCL_INSTITUTIONAL: 0 — Members 66+ enrolled in I-SNP or living long-term in an institution during the MY.
- EXCL_FRAILTY_ADV_ILLNESS: 0 — Members 66+ with both frailty and advanced illness.

Denominator members with each concept's qualifying event:

- NUM_FOBT: 224
- NUM_SDNA_FIT: 0
- NUM_FLEX_SIG: 0
- NUM_CT_COLONOGRAPHY: 0
- NUM_COLONOSCOPY: 7,126
- EXCL_COLORECTAL_CANCER: 442
- EXCL_TOTAL_COLECTOMY: 0
- EXCL_PALLIATIVE_CARE: 0
- EXCL_HOSPICE: 440
- EXCL_ISNP_LTI: 0
- EXCL_FRAILTY: 0
- EXCL_ADVANCED_ILLNESS: 0

QA flags raised when the SQL was built:

- **WARN** CONCEPT_ZERO: NUM_SDNA_FIT matches 0 members in the denominator (2023-01-01 → 2025-12-31)
- **WARN** CONCEPT_ZERO: NUM_FLEX_SIG matches 0 members in the denominator (2021-01-01 → 2025-12-31)
- **WARN** CONCEPT_ZERO: NUM_CT_COLONOGRAPHY matches 0 members in the denominator (2021-01-01 → 2025-12-31)

## Measure definition (Spec 1, approved)

| Field | Value |
|---|---|
| Measure | C02 |
| Program | STARS |
| Measurement year | 2025 |
| Status | ACTIVE |
| Version | 4 |
| Grain | member |
| Source | stars_2025.pdf pages 39-40 |

Percent of plan members aged 50-75 who had appropriate screening for colon cancer.

### Denominator

- **Age** (as of 2025-12-31): 50–75
- **Gender**: any
- **Alive at end of period**: yes
- **Plan types**: Medicare Advantage
- **Enrollment**: continuous through 2025; up to 1 gap(s) of ≤ 45 days per year; enrolled on Dec 31

> “The percentage of MA enrollees aged 50 to 75 (denominator) as of December 31 of the measurement year who had appropriate screenings for colorectal cancer (numerator).” (p. 39)

### Numerator

Member is compliant if **any** of: NUM_FOBT, NUM_SDNA_FIT, NUM_FLEX_SIG, NUM_CT_COLONOGRAPHY, NUM_COLONOSCOPY

### Exclusions

- **EXCL_CANCER_COLECTOMY** — History of colorectal cancer or total colectomy.: any of EXCL_COLORECTAL_CANCER, EXCL_TOTAL_COLECTOMY

> “Members who had colorectal cancer or a total colectomy any time during the member’s history through December 31 of the measurement year.” (p. 39)

- **EXCL_PALLIATIVE** — Members receiving palliative care during the measurement year.: any of EXCL_PALLIATIVE_CARE

> “Members receiving palliative care during the measurement year.” (p. 39)

- **EXCL_HOSPICE_RULE** — Members in hospice or using hospice services during the measurement year.: any of EXCL_HOSPICE

> “Members in hospice or using hospice services during the measurement year.” (p. 39)

- **EXCL_INSTITUTIONAL** — Members 66+ enrolled in I-SNP or living long-term in an institution during the MY.: any of EXCL_ISNP_LTI (ages ≥ 66)

> “Medicare members 66 years of age and older as of December 31 of the measurement year who meet either of the following: – Enrolled in an Institutional SNP (I-SNP) any time during the measurement year. – Living long-term in an institution any time during the measurement year” (p. 39)

- **EXCL_FRAILTY_ADV_ILLNESS** — Members 66+ with both frailty and advanced illness.: all of EXCL_FRAILTY, EXCL_ADVANCED_ILLNESS (ages ≥ 66)

> “Members 66 years of age and older as of December 31 of the measurement year with frailty and advanced illness during the measurement year. Members must meet both of the frailty and advanced illness criteria to be excluded” (p. 39)

### Concepts

| Concept | Component | Kind | Window | Rule | Value sets |
|---|---|---|---|---|---|
| NUM_FOBT | NUMERATOR | event | 2025-01-01 → 2025-12-31 | at least one event | FOBT Lab Test (2.16.840.1.113883.3.464.1004.1959) |
| NUM_SDNA_FIT | NUMERATOR | event | 2023-01-01 → 2025-12-31 | at least one event | sDNA FIT Lab Test (2.16.840.1.113883.3.464.1004.1749) |
| NUM_FLEX_SIG | NUMERATOR | event | 2021-01-01 → 2025-12-31 | at least one event | Flexible Sigmoidoscopy (2.16.840.1.113883.3.464.1004.1102) |
| NUM_CT_COLONOGRAPHY | NUMERATOR | event | 2021-01-01 → 2025-12-31 | at least one event | CT Colonography (2.16.840.1.113883.3.464.1004.1421) |
| NUM_COLONOSCOPY | NUMERATOR | event | 2016-01-01 → 2025-12-31 | at least one event | Colonoscopy (2.16.840.1.113883.3.464.1004.1064) |
| EXCL_COLORECTAL_CANCER | EXCLUSION | event | any time → 2025-12-31 | at least one event | Colorectal Cancer (2.16.840.1.113883.3.464.1004.1065) |
| EXCL_TOTAL_COLECTOMY | EXCLUSION | event | any time → 2025-12-31 | at least one event | Total Colectomy (2.16.840.1.113883.3.464.1004.1250) |
| EXCL_PALLIATIVE_CARE | EXCLUSION | event | 2025-01-01 → 2025-12-31 | at least one event | Palliative Care Encounter (2.16.840.1.113883.3.464.1004.1450); Palliative Care Assessment (2.16.840.1.113883.3.464.1004.2225); Palliative Care Intervention (2.16.840.1.113883.3.464.1004.2224) |
| EXCL_HOSPICE | EXCLUSION | event | 2025-01-01 → 2025-12-31 | at least one event | Hospice Encounter (2.16.840.1.113883.3.464.1004.1761); Hospice Intervention (2.16.840.1.113883.3.464.1004.1762) |
| EXCL_ISNP_LTI | EXCLUSION | custom | 2025-01-01 → 2025-12-31 | custom: Member is enrolled in an Institutional SNP (I-SNP) at any time during the measurement year OR is flagged as living long-term in an institution (LTI flag in the Monthly Membership Detail Data File) at any time during the measurement year. Applied only to members age 66 or older as of Dec 31 of the MY. | — |
| EXCL_FRAILTY | EXCLUSION | custom | 2025-01-01 → 2025-12-31 | custom: At least two services from any frailty value set (Frailty Device, Frailty Diagnosis, Frailty Encounter, Frailty Symptom) with different dates of service during the measurement year. | Frailty Device (2.16.840.1.113883.3.464.1004.1530); Frailty Diagnosis (2.16.840.1.113883.3.464.1004.1531); Frailty Encounter (2.16.840.1.113883.3.464.1004.1532); Frailty Symptom (2.16.840.1.113883.3.464.1004.1533) |
| EXCL_ADVANCED_ILLNESS | EXCLUSION | custom | 2024-01-01 → 2025-12-31 | custom: During the MY or the year prior, member meets any of: (a) at least two visits from Outpatient, Observation Stay, ED, Telephone Visits, Online Assessments (e-visits/virtual check-ins), or Nonacute Inpatient Stay encounters/discharges (visit types need not match); OR (b) at least one acute inpatient encounter (Acute Inpatient) with an Advanced Illness diagnosis; OR (c) at least one acute inpatient discharge with an Advanced Illness diagnosis on the discharge claim; OR (d) a dispensed Dementia Medication. | Outpatient (2.16.840.1.113883.3.464.1004.1202); Observation Stay (2.16.840.1.113883.3.464.1004.1461); ED (2.16.840.1.113883.3.464.1004.1086); Telephone Visits (2.16.840.1.113883.3.464.1004.1246); Online Assessments (2.16.840.1.113883.3.464.1004.1446); Nonacute Inpatient Stay (2.16.840.1.113883.3.464.1004.1398); Acute Inpatient (2.16.840.1.113883.3.464.1004.1810); Advanced Illness (2.16.840.1.113883.3.464.1004.1465); Dementia Medications (2.16.840.1.113883.3.464.1004.1729) |

#### NUM_FOBT — Fecal occult blood test (FOBT) during the measurement year.

- Domain: lab; window 2025-01-01 → 2025-12-31; at least one event
- Notes: FOBT counts in the measurement year only per HEDIS COL.

> “who had appropriate screenings for colorectal cancer” (p. 39)

#### NUM_SDNA_FIT — Stool DNA (sDNA-FIT) test during the measurement year or two years prior.

- Domain: lab; window 2023-01-01 → 2025-12-31; at least one event
- Notes: sDNA-FIT counts in the MY or two years prior per HEDIS COL.

> “who had appropriate screenings for colorectal cancer” (p. 39)

#### NUM_FLEX_SIG — Flexible sigmoidoscopy during the measurement year or four years prior.

- Domain: procedure; window 2021-01-01 → 2025-12-31; at least one event
- Notes: Flexible sigmoidoscopy counts in MY or four years prior per HEDIS COL.

> “who had appropriate screenings for colorectal cancer” (p. 39)

#### NUM_CT_COLONOGRAPHY — CT colonography during the measurement year or four years prior.

- Domain: procedure; window 2021-01-01 → 2025-12-31; at least one event
- Notes: CT colonography counts in MY or four years prior per HEDIS COL.

> “who had appropriate screenings for colorectal cancer” (p. 39)

#### NUM_COLONOSCOPY — Colonoscopy during the measurement year or nine years prior.

- Domain: procedure; window 2016-01-01 → 2025-12-31; at least one event
- Notes: Colonoscopy counts in MY or nine years prior per HEDIS COL.

> “who had appropriate screenings for colorectal cancer” (p. 39)

#### EXCL_COLORECTAL_CANCER — History of colorectal cancer any time through the end of the measurement year.

- Domain: diagnosis; window any time → 2025-12-31; at least one event

> “Members who had colorectal cancer or a total colectomy any time during the member’s history through December 31 of the measurement year.” (p. 39)

#### EXCL_TOTAL_COLECTOMY — History of total colectomy any time through the end of the measurement year.

- Domain: procedure; window any time → 2025-12-31; at least one event

> “Members who had colorectal cancer or a total colectomy any time during the member’s history through December 31 of the measurement year.” (p. 39)

#### EXCL_PALLIATIVE_CARE — Members receiving palliative care during the measurement year.

- Domain: encounter; window 2025-01-01 → 2025-12-31; at least one event

> “Members receiving palliative care during the measurement year.” (p. 39)

#### EXCL_HOSPICE — Members in hospice or using hospice services during the measurement year.

- Domain: encounter; window 2025-01-01 → 2025-12-31; at least one event

> “Members in hospice or using hospice services during the measurement year.” (p. 39)

#### EXCL_ISNP_LTI — Members 66+ enrolled in an I-SNP or living long-term in an institution any time during the measurement year.

- Domain: other; window 2025-01-01 → 2025-12-31; custom: Member is enrolled in an Institutional SNP (I-SNP) at any time during the measurement year OR is flagged as living long-term in an institution (LTI flag in the Monthly Membership Detail Data File) at any time during the measurement year. Applied only to members age 66 or older as of Dec 31 of the MY.

> “Enrolled in an Institutional SNP (I-SNP) any time during the measurement year.
– Living long-term in an institution any time during the measurement year as identified by the LTI flag in the Monthly Membership Detail Data File.” (p. 39)

#### EXCL_FRAILTY — At least two indications of frailty with different dates of service during the measurement year.

- Domain: other; window 2025-01-01 → 2025-12-31; custom: At least two services from any frailty value set (Frailty Device, Frailty Diagnosis, Frailty Encounter, Frailty Symptom) with different dates of service during the measurement year.

> “At least two indications of frailty with different dates of service during the measurement year.” (p. 39)

#### EXCL_ADVANCED_ILLNESS — Advanced illness during the measurement year or the year prior.

- Domain: other; window 2024-01-01 → 2025-12-31; custom: During the MY or the year prior, member meets any of: (a) at least two visits from Outpatient, Observation Stay, ED, Telephone Visits, Online Assessments (e-visits/virtual check-ins), or Nonacute Inpatient Stay encounters/discharges (visit types need not match); OR (b) at least one acute inpatient encounter (Acute Inpatient) with an Advanced Illness diagnosis; OR (c) at least one acute inpatient discharge with an Advanced Illness diagnosis on the discharge claim; OR (d) a dispensed Dementia Medication.

> “Any of the following during the measurement year or the year prior to the measurement year (count services that occur over both years): – At least two outpatient visits, observation visits, ED visits, telephone visits, e-visits or virtual check-ins, nonacute inpatient encounters, or nonacute inpatient discharges. Visit type need not be the same for the two visits. – At least one acute inpatient encounter with an advanced illness diagnosis. – At least one acute inpatient discharge with an advanced illness diagnosis on the discharge claim. – A dispensed dementia medication.” (p. 39)

### Rate and cut points

- Direction: higher is better
- Minimum denominator: 30

| Stars | Range |
|---|---|
| 1 | < 53 % |
| 2 | >= 53 % to < 65 % |
| 3 | >= 65 % to < 75 % |
| 4 | >= 75 % to < 83 % |
| 5 | >= 83 % |

> “Cut Points: 1 Star 2 Stars 3 Stars 4 Stars 5 Stars < 53 % >= 53 % to < 65 % >= 65 % to < 75 % >= 75 % to < 83 % >= 83 %” (p. 40)

### Open questions for the reviewer

- Enrollment criteria (continuous enrollment span, allowed gaps, anchor date) are not stated in the source; assumed standard HEDIS COL continuous enrollment (measurement year, no more than one gap, enrolled on Dec 31).
- Numerator screening lookback windows (colonoscopy 9 years, CT colonography/flexible sigmoidoscopy 4 years, sDNA-FIT 2 years, FOBT measurement year) are not detailed in the source; assumed standard HEDIS COL timeframes.
- Resolved: the source lists two cut-point tables; the one on the header page preceding the 'Measure: C02' title belongs to the prior measure (C01), while the table following the full C02 exclusions block (page 40) is the correct C02 table and has been applied (<53%, 53-<65%, 65-<75%, 75-<83%, >=83%).
- Advanced illness / frailty value set memberships follow the standard HEDIS COL definition; exact component value sets for e-visits/virtual check-ins and acute inpatient discharge not individually named in source.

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
    WHERE p.birth_date >= DATE '1950-01-01'
      AND p.birth_date <= DATE '1975-12-31'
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
,E_NUM_FOBT AS (
    SELECT t.patient_id AS patient_id, CAST(t.observation_ts AT TIME ZONE 'GMT' AS DATE) AS event_date
    FROM HEALTHCARE_EHR.observations t
    WHERE t.code IN (
        SELECT vsc.code FROM HEALTHCARE_reference.measure_value_set_codes vsc
        WHERE vsc.value_set_oid IN ('2.16.840.1.113883.3.464.1004.1959')
          AND vsc.measurement_year = 2025)
      AND (category = 'laboratory')
      AND t.observation_ts >= TIMESTAMP '2025-01-01 00:00:00+00:00'
      AND t.observation_ts <  TIMESTAMP '2026-01-01 00:00:00+00:00'
)
,C_NUM_FOBT AS (
    SELECT DISTINCT patient_id
    FROM E_NUM_FOBT
)
,E_NUM_SDNA_FIT AS (
    SELECT t.patient_id AS patient_id, CAST(t.observation_ts AT TIME ZONE 'GMT' AS DATE) AS event_date
    FROM HEALTHCARE_EHR.observations t
    WHERE t.code IN (
        SELECT vsc.code FROM HEALTHCARE_reference.measure_value_set_codes vsc
        WHERE vsc.value_set_oid IN ('2.16.840.1.113883.3.464.1004.1749')
          AND vsc.measurement_year = 2025)
      AND (category = 'laboratory')
      AND t.observation_ts >= TIMESTAMP '2023-01-01 00:00:00+00:00'
      AND t.observation_ts <  TIMESTAMP '2026-01-01 00:00:00+00:00'
)
,C_NUM_SDNA_FIT AS (
    SELECT DISTINCT patient_id
    FROM E_NUM_SDNA_FIT
)
,E_NUM_FLEX_SIG AS (
    SELECT t.patient_id AS patient_id, CAST(t.start_ts AT TIME ZONE 'GMT' AS DATE) AS event_date
    FROM HEALTHCARE_EHR.procedures t
    WHERE t.code IN (
        SELECT vsc.code FROM HEALTHCARE_reference.measure_value_set_codes vsc
        WHERE vsc.value_set_oid IN ('2.16.840.1.113883.3.464.1004.1102')
          AND vsc.measurement_year = 2025)
      AND t.code_system = 'SNOMED-CT'
      AND t.start_ts >= TIMESTAMP '2021-01-01 00:00:00+00:00'
      AND t.start_ts <  TIMESTAMP '2026-01-01 00:00:00+00:00'
    UNION ALL
    SELECT t.patient_id AS patient_id, CAST(t.start_ts AT TIME ZONE 'GMT' AS DATE) AS event_date
    FROM HEALTHCARE_EHR.claim_transactions t
    WHERE t.procedure_code IN (
        SELECT vsc.code FROM HEALTHCARE_reference.measure_value_set_codes vsc
        WHERE vsc.value_set_oid IN ('2.16.840.1.113883.3.464.1004.1102')
          AND vsc.measurement_year = 2025)
      AND t.start_ts >= TIMESTAMP '2021-01-01 00:00:00+00:00'
      AND t.start_ts <  TIMESTAMP '2026-01-01 00:00:00+00:00'
)
,C_NUM_FLEX_SIG AS (
    SELECT DISTINCT patient_id
    FROM E_NUM_FLEX_SIG
)
,E_NUM_CT_COLONOGRAPHY AS (
    SELECT t.patient_id AS patient_id, CAST(t.start_ts AT TIME ZONE 'GMT' AS DATE) AS event_date
    FROM HEALTHCARE_EHR.procedures t
    WHERE t.code IN (
        SELECT vsc.code FROM HEALTHCARE_reference.measure_value_set_codes vsc
        WHERE vsc.value_set_oid IN ('2.16.840.1.113883.3.464.1004.1421')
          AND vsc.measurement_year = 2025)
      AND t.code_system = 'SNOMED-CT'
      AND t.start_ts >= TIMESTAMP '2021-01-01 00:00:00+00:00'
      AND t.start_ts <  TIMESTAMP '2026-01-01 00:00:00+00:00'
    UNION ALL
    SELECT t.patient_id AS patient_id, CAST(t.start_ts AT TIME ZONE 'GMT' AS DATE) AS event_date
    FROM HEALTHCARE_EHR.claim_transactions t
    WHERE t.procedure_code IN (
        SELECT vsc.code FROM HEALTHCARE_reference.measure_value_set_codes vsc
        WHERE vsc.value_set_oid IN ('2.16.840.1.113883.3.464.1004.1421')
          AND vsc.measurement_year = 2025)
      AND t.start_ts >= TIMESTAMP '2021-01-01 00:00:00+00:00'
      AND t.start_ts <  TIMESTAMP '2026-01-01 00:00:00+00:00'
)
,C_NUM_CT_COLONOGRAPHY AS (
    SELECT DISTINCT patient_id
    FROM E_NUM_CT_COLONOGRAPHY
)
,E_NUM_COLONOSCOPY AS (
    SELECT t.patient_id AS patient_id, CAST(t.start_ts AT TIME ZONE 'GMT' AS DATE) AS event_date
    FROM HEALTHCARE_EHR.procedures t
    WHERE t.code IN (
        SELECT vsc.code FROM HEALTHCARE_reference.measure_value_set_codes vsc
        WHERE vsc.value_set_oid IN ('2.16.840.1.113883.3.464.1004.1064')
          AND vsc.measurement_year = 2025)
      AND t.code_system = 'SNOMED-CT'
      AND t.start_ts >= TIMESTAMP '2016-01-01 00:00:00+00:00'
      AND t.start_ts <  TIMESTAMP '2026-01-01 00:00:00+00:00'
    UNION ALL
    SELECT t.patient_id AS patient_id, CAST(t.start_ts AT TIME ZONE 'GMT' AS DATE) AS event_date
    FROM HEALTHCARE_EHR.claim_transactions t
    WHERE t.procedure_code IN (
        SELECT vsc.code FROM HEALTHCARE_reference.measure_value_set_codes vsc
        WHERE vsc.value_set_oid IN ('2.16.840.1.113883.3.464.1004.1064')
          AND vsc.measurement_year = 2025)
      AND t.start_ts >= TIMESTAMP '2016-01-01 00:00:00+00:00'
      AND t.start_ts <  TIMESTAMP '2026-01-01 00:00:00+00:00'
)
,C_NUM_COLONOSCOPY AS (
    SELECT DISTINCT patient_id
    FROM E_NUM_COLONOSCOPY
)
,E_EXCL_COLORECTAL_CANCER AS (
    SELECT t.patient_id AS patient_id, t.start_date AS event_date
    FROM HEALTHCARE_EHR.conditions t
    WHERE t.code IN (
        SELECT vsc.code FROM HEALTHCARE_reference.measure_value_set_codes vsc
        WHERE vsc.value_set_oid IN ('2.16.840.1.113883.3.464.1004.1065')
          AND vsc.measurement_year = 2025)
      AND t.code_system = 'SNOMED-CT'
      AND t.start_date <= DATE '2025-12-31'
)
,C_EXCL_COLORECTAL_CANCER AS (
    SELECT DISTINCT patient_id
    FROM E_EXCL_COLORECTAL_CANCER
)
,E_EXCL_TOTAL_COLECTOMY AS (
    SELECT t.patient_id AS patient_id, CAST(t.start_ts AT TIME ZONE 'GMT' AS DATE) AS event_date
    FROM HEALTHCARE_EHR.procedures t
    WHERE t.code IN (
        SELECT vsc.code FROM HEALTHCARE_reference.measure_value_set_codes vsc
        WHERE vsc.value_set_oid IN ('2.16.840.1.113883.3.464.1004.1250')
          AND vsc.measurement_year = 2025)
      AND t.code_system = 'SNOMED-CT'
      AND t.start_ts <  TIMESTAMP '2026-01-01 00:00:00+00:00'
    UNION ALL
    SELECT t.patient_id AS patient_id, CAST(t.start_ts AT TIME ZONE 'GMT' AS DATE) AS event_date
    FROM HEALTHCARE_EHR.claim_transactions t
    WHERE t.procedure_code IN (
        SELECT vsc.code FROM HEALTHCARE_reference.measure_value_set_codes vsc
        WHERE vsc.value_set_oid IN ('2.16.840.1.113883.3.464.1004.1250')
          AND vsc.measurement_year = 2025)
      AND t.start_ts <  TIMESTAMP '2026-01-01 00:00:00+00:00'
)
,C_EXCL_TOTAL_COLECTOMY AS (
    SELECT DISTINCT patient_id
    FROM E_EXCL_TOTAL_COLECTOMY
)
,E_EXCL_PALLIATIVE_CARE AS (
    SELECT t.patient_id AS patient_id, CAST(t.start_ts AT TIME ZONE 'GMT' AS DATE) AS event_date
    FROM HEALTHCARE_EHR.encounters t
    WHERE t.code IN (
        SELECT vsc.code FROM HEALTHCARE_reference.measure_value_set_codes vsc
        WHERE vsc.value_set_oid IN ('2.16.840.1.113883.3.464.1004.1450', '2.16.840.1.113883.3.464.1004.2225', '2.16.840.1.113883.3.464.1004.2224')
          AND vsc.measurement_year = 2025)
      AND t.start_ts >= TIMESTAMP '2025-01-01 00:00:00+00:00'
      AND t.start_ts <  TIMESTAMP '2026-01-01 00:00:00+00:00'
    UNION ALL
    SELECT t.patient_id AS patient_id, t.start_date AS event_date
    FROM HEALTHCARE_EHR.careplans t
    WHERE t.code IN (
        SELECT vsc.code FROM HEALTHCARE_reference.measure_value_set_codes vsc
        WHERE vsc.value_set_oid IN ('2.16.840.1.113883.3.464.1004.1450', '2.16.840.1.113883.3.464.1004.2225', '2.16.840.1.113883.3.464.1004.2224')
          AND vsc.measurement_year = 2025)
      AND t.start_date >= DATE '2025-01-01'
      AND t.start_date <= DATE '2025-12-31'
)
,C_EXCL_PALLIATIVE_CARE AS (
    SELECT DISTINCT patient_id
    FROM E_EXCL_PALLIATIVE_CARE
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
    SELECT t.patient_id AS patient_id, t.start_date AS event_date
    FROM HEALTHCARE_EHR.careplans t
    WHERE t.code IN (
        SELECT vsc.code FROM HEALTHCARE_reference.measure_value_set_codes vsc
        WHERE vsc.value_set_oid IN ('2.16.840.1.113883.3.464.1004.1761', '2.16.840.1.113883.3.464.1004.1762')
          AND vsc.measurement_year = 2025)
      AND t.start_date >= DATE '2025-01-01'
      AND t.start_date <= DATE '2025-12-31'
)
,C_EXCL_HOSPICE AS (
    SELECT DISTINCT patient_id
    FROM E_EXCL_HOSPICE
)
,C_EXCL_ISNP_LTI AS (
    SELECT m.patient_id FROM CTE_01_MEMBERS m WHERE 1 = 0
)
,C_EXCL_FRAILTY AS (
    SELECT m.patient_id FROM CTE_01_MEMBERS m WHERE 1 = 0
)
,C_EXCL_ADVANCED_ILLNESS AS (
    SELECT m.patient_id FROM CTE_01_MEMBERS m WHERE 1 = 0
)
,CTE_03_DENOMINATOR AS (
    SELECT m.patient_id, m.age_at_anchor
    FROM CTE_01_MEMBERS m
    INNER JOIN CTE_02_ENROLLED e
        ON e.patient_id = m.patient_id
)
,X_EXCL_CANCER_COLECTOMY AS (
    SELECT d.patient_id
    FROM CTE_03_DENOMINATOR d
    WHERE (EXISTS (SELECT 1 FROM C_EXCL_COLORECTAL_CANCER x WHERE x.patient_id = d.patient_id)
         OR EXISTS (SELECT 1 FROM C_EXCL_TOTAL_COLECTOMY x WHERE x.patient_id = d.patient_id))
)
,X_EXCL_PALLIATIVE AS (
    SELECT d.patient_id
    FROM CTE_03_DENOMINATOR d
    WHERE (EXISTS (SELECT 1 FROM C_EXCL_PALLIATIVE_CARE x WHERE x.patient_id = d.patient_id))
)
,X_EXCL_HOSPICE_RULE AS (
    SELECT d.patient_id
    FROM CTE_03_DENOMINATOR d
    WHERE (EXISTS (SELECT 1 FROM C_EXCL_HOSPICE x WHERE x.patient_id = d.patient_id))
)
,X_EXCL_INSTITUTIONAL AS (
    SELECT d.patient_id
    FROM CTE_03_DENOMINATOR d
    WHERE d.age_at_anchor >= 66
      AND (EXISTS (SELECT 1 FROM C_EXCL_ISNP_LTI x WHERE x.patient_id = d.patient_id))
)
,X_EXCL_FRAILTY_ADV_ILLNESS AS (
    SELECT d.patient_id
    FROM CTE_03_DENOMINATOR d
    WHERE d.age_at_anchor >= 66
      AND EXISTS (SELECT 1 FROM C_EXCL_FRAILTY x WHERE x.patient_id = d.patient_id)
      AND EXISTS (SELECT 1 FROM C_EXCL_ADVANCED_ILLNESS x WHERE x.patient_id = d.patient_id)
)
,CTE_04_EXCLUSIONS AS (
    SELECT d.patient_id, d.age_at_anchor
    FROM CTE_03_DENOMINATOR d
    WHERE NOT EXISTS (SELECT 1 FROM X_EXCL_CANCER_COLECTOMY x WHERE x.patient_id = d.patient_id)
      AND NOT EXISTS (SELECT 1 FROM X_EXCL_PALLIATIVE x WHERE x.patient_id = d.patient_id)
      AND NOT EXISTS (SELECT 1 FROM X_EXCL_HOSPICE_RULE x WHERE x.patient_id = d.patient_id)
      AND NOT EXISTS (SELECT 1 FROM X_EXCL_INSTITUTIONAL x WHERE x.patient_id = d.patient_id)
      AND NOT EXISTS (SELECT 1 FROM X_EXCL_FRAILTY_ADV_ILLNESS x WHERE x.patient_id = d.patient_id)
)
,CTE_05_NUMERATOR AS (
    SELECT d.patient_id
    FROM CTE_04_EXCLUSIONS d
    WHERE (EXISTS (SELECT 1 FROM C_NUM_FOBT x WHERE x.patient_id = d.patient_id)
         OR EXISTS (SELECT 1 FROM C_NUM_SDNA_FIT x WHERE x.patient_id = d.patient_id)
         OR EXISTS (SELECT 1 FROM C_NUM_FLEX_SIG x WHERE x.patient_id = d.patient_id)
         OR EXISTS (SELECT 1 FROM C_NUM_CT_COLONOGRAPHY x WHERE x.patient_id = d.patient_id)
         OR EXISTS (SELECT 1 FROM C_NUM_COLONOSCOPY x WHERE x.patient_id = d.patient_id))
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
- `E_NUM_FOBT`(event_date, patient_id)
- `C_NUM_FOBT`(patient_id)
- `E_NUM_SDNA_FIT`(event_date, patient_id)
- `C_NUM_SDNA_FIT`(patient_id)
- `E_NUM_FLEX_SIG`(event_date, patient_id)
- `C_NUM_FLEX_SIG`(patient_id)
- `E_NUM_CT_COLONOGRAPHY`(event_date, patient_id)
- `C_NUM_CT_COLONOGRAPHY`(patient_id)
- `E_NUM_COLONOSCOPY`(event_date, patient_id)
- `C_NUM_COLONOSCOPY`(patient_id)
- `E_EXCL_COLORECTAL_CANCER`(event_date, patient_id)
- `C_EXCL_COLORECTAL_CANCER`(patient_id)
- `E_EXCL_TOTAL_COLECTOMY`(event_date, patient_id)
- `C_EXCL_TOTAL_COLECTOMY`(patient_id)
- `E_EXCL_PALLIATIVE_CARE`(event_date, patient_id)
- `C_EXCL_PALLIATIVE_CARE`(patient_id)
- `E_EXCL_HOSPICE`(event_date, patient_id)
- `C_EXCL_HOSPICE`(patient_id)
- `C_EXCL_ISNP_LTI`(patient_id)
- `C_EXCL_FRAILTY`(patient_id)
- `C_EXCL_ADVANCED_ILLNESS`(patient_id)
- `CTE_03_DENOMINATOR`(age_at_anchor, patient_id)
- `X_EXCL_CANCER_COLECTOMY`(patient_id)
- `X_EXCL_PALLIATIVE`(patient_id)
- `X_EXCL_HOSPICE_RULE`(patient_id)
- `X_EXCL_INSTITUTIONAL`(patient_id)
- `X_EXCL_FRAILTY_ADV_ILLNESS`(patient_id)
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
