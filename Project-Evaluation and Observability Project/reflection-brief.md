# Reflection Brief — Evaluation and Observability Capstone

**Name:** Not provided  
**Date:** 2026-12-02

> Each answer below refers to an artifact in this submission. The policy pipeline used
> its documented offline fallback because the API variables were not available to the
> execution process; its diagnostic routing example is explicitly identified as offline.

## 0. Environment

| Field | Value |
|---|---|
| OS & version | Windows 11 Enterprise, build 26200.0 |
| Python version | 3.14.4 |
| Date run | 2026-12-02 |
| Ran any system live? (which) | No. All API-dependent work used recorded/offline paths. |

## 1. Validated, routed pipeline

| Evidence | Value |
|---|---|
| Passing test count | 45 passed; 3 live tests skipped |
| Routing output file | Offline fallback and diagnostic in [pipeline-run.txt](./01-policy-pipeline/pipeline-run.txt); no live `routing_decisions.json` |
| auto_approve / human_review / spot_check counts | Not produced; the live end-to-end pipeline was not run |

**1a. Retry boundary.** [retry-perturbation.txt](./01-policy-pipeline/retry-perturbation.txt) shows `POL-2025-009` escalated for `endorsements`, with `category='missing_source'`, `detected_pattern='endorsements_absent'`, and `api_calls: 1`. Another prompt cannot recover information absent from the source; retrying only spends tokens and risks inventing a value.

**1b. Reading the router.** The offline diagnostic in [pipeline-run.txt](./01-policy-pipeline/pipeline-run.txt) routes `POL-X` to `human_review`: all extractor confidences are `0.99`, but the reviewer disagrees on `premium_amount`. Confidence alone would have auto-approved this record because no field is below threshold. This is a deterministic offline example, not a record from a live pipeline run.

**1c. Where the aggregate lies.** [calibration-report.txt](./01-policy-pipeline/calibration-report.txt) reports `umbrella / exclusions: n=2, conf=0.93, acc=0.00, brier=0.865`, while `OVERALL brier=0.291`. The slice reveals a completely wrong, high-confidence cell that the moderate aggregate score hides.

## 2. Schema-enforced two-pass extraction

| Evidence | Value |
|---|---|
| Passing test count | 25 passed |
| Document run | [appraisal-run.txt](./02-mortgage-extraction/appraisal-run.txt) |
| Classified type | `appraisal` |

**2a. Two guarantees.** [discrepancy-run.txt](./02-mortgage-extraction/discrepancy-run.txt) reports `consistent: false`; `total_monthly_income` is calculated as `9642.17`, stated as `10892.17`, with `delta: -1250.0`. The schema guarantees a valid structured shape and types, not arithmetic correctness. The validator recalculates the total, but cannot prove that each extracted component was faithfully read from the document.

**2b. Refusing to fabricate.** In [missing-field-run.txt](./02-mortgage-extraction/missing-field-run.txt), `bonus_monthly` is `null`. The field is nullable in the schema, so the model can represent “not stated” without substituting a made-up amount.

**2c. Normalization.** The [appraisal fixture](../Build%20a%20Resilient%20Mortgage%20Document%20Extraction%20System/04-validate-mathematical-consistency/solution/fixtures/documents/appraisal_informal_sqft.txt) says “approximately 2,400 sq ft”; [appraisal-run.txt](./02-mortgage-extraction/appraisal-run.txt) emits `gross_living_area_sqft: 2400`. Normalizing at extraction gives downstream checks and comparisons a consistent integer value rather than making every consumer interpret informal text.

## 3. Multi-source synthesis

| Evidence | Value |
|---|---|
| Passing test count | 34 passed |
| Briefing file | [briefing.md](./03-supply-chain/briefing.md) |
| Section the conflict landed in | `Contested` — `on_time_delivery_rate` |

**3a. Annotate, don't arbitrate.** [briefing.md](./03-supply-chain/briefing.md) preserves `95.0 percent — supplier_audit (as of 2026-04-10)` and `78.0 percent — logistics (as of 2026-04-05)`. Keeping both attributed values lets a reader see the disagreement and investigate each source instead of trusting an invented reconciliation.

**3b. Source goes dark.** [timeout-run.txt](./03-supply-chain/timeout-run.txt) says `Sources unavailable: logistics unavailable (timeout)` and lists `late_shipment_count` as `missing source: timeout reading logistics` under `Incomplete`. That differs from `production_capacity_utilization`, which has no source reporting it. The coordinator records the failure context and continues with successful sources, so the run finishes without treating a timeout as a clean “no result.”

**3c. Dates as a guardrail.** [briefing.md](./03-supply-chain/briefing.md) reports `average_lead_time_days` as `12.0 days` from supplier_audit on `2026-04-10` and from logistics on `2026-04-05`. The dates make these time-stamped claims rather than timeless statements, helping a reader distinguish snapshots from a true contradiction.

## 4. Synthesis

**4a. One principle.** The clearest example is the mortgage validator in [discrepancy-run.txt](./02-mortgage-extraction/discrepancy-run.txt): it recalculated the monthly income as `9642.17` and flagged the stated `10892.17` before the result could be treated as consistent.

**4b. Confidence ≠ correctness.** This mattered most in the policy calibration example: [calibration-report.txt](./01-policy-pipeline/calibration-report.txt) shows `umbrella / exclusions` at `0.93` confidence but `0.00` observed accuracy. A confident model output still needs independent evidence and evaluation.

**4c. Apply it.** For an expense workflow extracting totals from receipts and invoices, I would start with validated extraction and escalation: require nullable typed fields, recalculate line-item totals, retry only correctable format/consistency errors, and escalate missing-source cases. I would instrument validation categories, per-field null rates, retry counts, arithmetic deltas, and escalation rates so a change in document quality or model behavior is visible.
