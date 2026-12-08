# Loan Repayment and Delinquency Reporting

**Sri Harsha Varma Alluri · Banking · Project 2 of 3**

This Azure Data Engineering design expands the résumé project into an implementation plan. Table names, controls and test values are illustrative. Confirm source contracts and reporting policies with the business owner.

## Business question and deliverable

Loan servicing teams need a reproducible view of arrears at each reporting date, including accounts with revised repayment schedules. The pipeline produces a dated loan servicing view with outstanding principal, overdue amounts and ageing bands.

**Core technologies** — Azure Data Factory, Azure SQL Database, T-SQL, ADLS Gen2, Power BI.

## Architecture

```mermaid
flowchart TD
    A["Repayment schedules, loan receipts and approved restructuring records"] --> B["Azure Data Factory"]
    B --> C["Bronze · ADLS Gen2"]
    C --> D["Silver · Azure SQL stored procedures"]
    D --> E{"Keys and totals valid?"}
    E -->|No| X["Exceptions with source reference"]
    E -->|Yes| F["Gold · Azure SQL reporting tables"]
    F --> G["Power BI semantic model"]
    G --> H["Loan Repayment and Delinquency Reporting"]
```

Copy extracts into ADLS Gen2 and load typed Azure SQL staging tables. Run validation and reporting procedures inside controlled transactions. Bronze, Silver and Gold are logical stages here. Spark is optional.

## Source contract and data model

**Inputs** — Repayment schedules, loan receipts and approved restructuring records. Confirm the source owner, stable identifier, update sequence, timezone and deletion signal for each feed. For database extracts use bounded changes. For files require a complete delivery manifest. For APIs persist page cursors and retry throttled requests.

| Layer | Proposed object | Contents and purpose |
| --- | --- | --- |
| Bronze | `raw/loan_repayment_and_delinquency_reporting/source/run_id/` | Original deliveries with extract bounds and checksums. Preserve the exact source payload for replay. |
| Silver | `silver_loan_repayment_and_delinquency_reporting` | Typed source records linked to original identifiers, business timestamps, revisions and run IDs. Retain event history where ordering matters. |
| Calculation | `calc_loan_repayment_and_delinquency_reporting` | Eligible records or aggregates with `cutoff_day, oldest_unpaid_due_day, overdue_amount` available for the worked calculation below. |
| Gold | `gold_loan_repayment_and_delinquency_reporting` | One current reporting row per `loan_token, as_of_date`, plus measure components, status, as-of time and published run ID. |
| Exceptions | `reject_loan_repayment_and_delinquency_reporting` | Source pointer, failing rule, detected time, owner and resolution status. Keep valid business exceptions available in reporting. |

Use strings for identifiers with leading zeros, UTC timestamps plus local trading dates where relevant, whole numbers for counts and fixed precision decimals for money. Keep currencies separate unless an approved dated conversion applies.

## Processing flow

1. **Extract.** Stage repayment schedules, loan receipts and approved restructuring records through Azure Data Factory and archive each extract in ADLS Gen2 with a batch manifest.
2. **Standardise.** Develop T-SQL staging procedures with explicit key checks and transactional updates so a failed load can restart without duplicating published rows. Check the schema before casting. Quarantine invalid identifiers and retain the original source pointer.
3. **Apply the business rule.** Allocate eligible payments to due instalments under the recorded allocation rules and derive days past due from the oldest unpaid obligation.
4. **Calculate the reporting measures.** Use effective dates to select the applicable schedule. Reconcile allocated principal, interest and unapplied receipts to the original payment amount.
5. **Handle corrections and boundaries.** Use calendar day offsets after applying the contractual allocation waterfall and effective repayment schedule. Rebuild the full loan timeline after reversals. Keep published month-end versions and obtain approval for restatements.
6. **Publish.** Reconcile allocated principal, interest and unapplied cash to receipts. Keep approved month-end snapshots immutable. Expose the Gold table through a stable consumer view. Show the reporting cutoff and latest successful refresh.
7. **Investigate.** Filter the report by a business key, follow its run ID to Silver and compare against the original extract. Record the decision and replay corrected keys when needed.

## Worked SQL calculation

The example tests one calculation in isolation using synthetic inputs. In production, replace `example` with the prepared calculation relation. For event flags, aggregate the evaluated rows to the Gold key. Preserve numerator and denominator columns for ratios. Recompute totals from components instead of averaging percentages.

```sql
WITH example AS (
    SELECT 150 AS cutoff_day,
        132 AS oldest_unpaid_due_day,
        350 AS overdue_amount
)
SELECT CASE WHEN overdue_amount>0 AND cutoff_day>oldest_unpaid_due_day THEN cutoff_day-oldest_unpaid_due_day ELSE 0 END AS days_past_due
FROM example;
```

Expected result for `days_past_due` is **18**. Validate zero denominators, missing values and invalid ranges before applying the expression. Round only at the agreed reporting precision.

## Acceptance tests

| Test | Expected behaviour |
| --- | --- |
| Worked input | The calculation matches `18` and retains its contributing records. |
| Domain boundaries | Exercise partial payments, revised schedules and receipts reversed after month-end. Resolve by the documented rule or send the ambiguous record for review. Never silently count it twice. |
| Incomplete delivery | Hold the affected release and expose the last successful cutoff. |
| Replay | Loading the same manifest twice gives identical current keys and measures. |
| Correction | Rebuild dependent rows under a new run ID and preserve the prior published version for audit. |
| Access | A restricted consumer cannot read underlying raw records or another scope's detail. |

Run this uniqueness check against the current published view. A passing run returns no rows. Check each key column separately for nulls.

```sql
SELECT loan_token, as_of_date, COUNT(*) AS duplicate_count
FROM gold_loan_repayment_and_delinquency_reporting
GROUP BY loan_token, as_of_date
HAVING COUNT(*) > 1;
```

Reconcile source rows before joins as accepted, rejected or duplicate. For one-to-many joins, compare distinct source identifiers and control amounts at the original grain. Reconcile the final result to an independently grouped source sample.

## Orchestration and restart

Run `pl_loan_repayment_and_delinquency_reporting` with `run_id`, `window_start_utc`, `window_end_utc`, `as_of_utc` and `mode`. Use scheduled incremental runs and a separately authorised backfill mode. Pick the cadence with the report owner.

1. Read the last committed cursor for each source. Capture a fixed upper bound before copying. Use a commit sequence where available. For timestamps, use a stable tie breaker and an overlap window sized from observed lateness.
2. Register an immutable manifest with source, extract range, schema version, checksum, file or partition, row count and arrival time. An identical retry reuses the manifest. A changed delivery receives a new version.
3. Run Azure SQL stored procedures for affected keys. Deduplicate by source event ID and revision before joins. Preserve legitimate repeated events. Apply tombstones explicitly. For snapshot-only sources, compare complete snapshots before inferring deletions.
4. Write a candidate reporting version. Reconcile it independently, then promote the approved version through Power BI semantic model. Advance the cursor only after publication succeeds. Track report refresh separately so a dashboard failure can retry without reloading data.
5. On failure, retain the previous published version and source cursor. Record the failed activity, affected keys, reason and run ID. Correct the mapping or input, replay the same bounded range and compare counts and totals before release.

```mermaid
flowchart TD
    A["Capture source bounds"] --> B["Copy and register manifest"]
    B --> C{"Contract valid?"}
    C -->|No| D["Quarantine and notify owner"]
    C -->|Yes| E["Rebuild affected keys"]
    E --> F{"Controls pass?"}
    F -->|No| G["Hold candidate version"]
    G --> D
    D --> H["Correct and replay"]
    H --> B
    F -->|Yes| I["Publish and commit cursor"]
    I --> J["Refresh and verify report"]
```

## Release and support

- **Access.** Use managed identities where supported, least-privilege workspace and storage roles, and Key Vault for required secrets. Tokenise account, loan and application identifiers before analytical use. Keep re-identification mappings and personal documents outside the reporting workspace. Restrict detail to the assigned operational scope. Test access using an unauthorised reporting role as well as an authorised one.
- **Monitoring.** Persist run ID, source cursor, input, duplicate, rejected and accepted counts, affected key count, duration, report version and freshness. Alert the on-call engineer on failures or missed agreed cutoffs. Route business discrepancies to the data owner. Keep raw payloads out of alerts.
- **Deployment.** Version the source mapping, transformations, SQL checks and report definitions in Git. Parameterise environment connections. Promote from development to test to production after reconciliation and access checks. Keep the previous code and published data version available for rollback.
- **Handover.** Demonstrate a normal load, replay of the same delivery, a corrected historical record and a failed publication. Capture the manifest, reconciliation result, report screenshot and recovery run ID as evidence. Agree on retention, refresh targets and exception ownership before production use.

## Interview walkthrough

Start with the decision behind loan repayment and delinquency reporting. Trace the worked input through the source manifest, Silver transformation and Gold key. Explain how you would investigate partial payments, revised schedules and receipts reversed after month-end, then demonstrate the correction and report refresh. Use actual measured volumes, latency and outcomes only when available.
