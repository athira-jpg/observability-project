# Perturbation Log

## System 1 — validated, routed pipeline

- **Change:** In a controlled offline response, set the required `endorsements` field to `null` to represent information absent from the source. No bundled document was changed.
- **Command:** Run `extract_with_retry` with the project `RecordedClient` and `max_retries=3` using the policy virtual environment; the captured result is in [retry-perturbation.txt](./01-policy-pipeline/retry-perturbation.txt).
- **Prediction:** The validator should classify this as `missing_source` and escalate immediately instead of retrying.
- **Observed:** `category='missing_source'`, `detected_pattern='endorsements_absent'`, and `api_calls: 1`.
- **Compared with unperturbed input:** A well-formed response passes in the full suite ([tests.txt](./01-policy-pipeline/tests.txt)); the absent-field response is escalated. The full live pipeline was not run because API variables were unavailable to this execution process.

## System 2 — schema-enforced two-pass extraction

- **Change:** Replayed `income_sum_mismatch.txt`, then changed the extracted `stated_monthly_total` in memory from `10892.17` to `11392.17` before calling the validator. This changes only the validator input; the fixture and project source remain untouched.
- **Command:** Replay the fixture with `RecordingClient(mode="replay")`, update the Pydantic record with `model_copy`, then call `validate`; the output is in [perturbation-check.txt](./02-mortgage-extraction/perturbation-check.txt).
- **Prediction:** The updated stated total should remain inconsistent and increase the discrepancy.
- **Observed:** `consistent=False`; calculated `9642.17`, stated `11392.17`, delta `-1750.0`.
- **Compared with unperturbed input:** The original CLI replay in [discrepancy-run.txt](./02-mortgage-extraction/discrepancy-run.txt) was already flagged (`delta: -1250.0`); the deliberate `$500` increase changed the reported delta to `-1750.0`.

## System 3 — multi-source synthesis

- **Change:** Enabled the `--simulate-timeout` option to make the logistics source fail.
- **Command:** `supply-chain-investigate meridian --offline --simulate-timeout`; captured in [timeout-run.txt](./03-supply-chain/timeout-run.txt).
- **Prediction:** The run should finish, annotate logistics as unavailable, and move logistics-only claims to `Incomplete`.
- **Observed:** The briefing says `Sources unavailable: logistics unavailable (timeout)` and marks `late_shipment_count` as `missing source: timeout reading logistics`.
- **Compared with unperturbed input:** The normal [briefing.md](./03-supply-chain/briefing.md) includes logistics claims and places the on-time-delivery conflict under `Contested`; the timeout run preserves the failure gap under `Incomplete` while continuing.
