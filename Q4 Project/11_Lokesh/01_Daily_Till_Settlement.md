# Daily Till Settlement

**Lokesh · Retail · Project 1 of 3**

This Azure Data Engineering design expands the résumé project into an implementation plan. Table names, controls and test values are illustrative. Confirm source contracts and reporting policies with the business owner.

## Business question and deliverable

Store accountants need to reconcile till closures with declared cash and processor settlements across trading days. The pipeline produces a closing variance report for store finance teams.

**Core technologies** — Microsoft Fabric, OneLake, Data Factory, PySpark, Spark SQL, Power BI.

## Architecture

```mermaid
flowchart TD
    A["Cash declarations, card batches and till closing totals"] --> B["Fabric Data Factory"]
    B --> C["Bronze · OneLake Files"]
    C --> D["Silver · Fabric PySpark and Spark SQL"]
    D --> E{"Keys and totals valid?"}
    E -->|No| X["Exceptions with source reference"]
    E -->|Yes| F["Gold · Fabric Lakehouse"]
    F --> G["Power BI semantic model"]
    G --> H["Daily Till Settlement"]
```

Use a Fabric pipeline to copy source extracts and invoke a notebook. Write curated Delta tables, verify the SQL endpoint sees the approved version and refresh the Power BI model.

## Source contract and data model

**Inputs** — Cash declarations, card batches and till closing totals. Confirm the source owner, stable identifier, update sequence, timezone and deletion signal for each feed. For database extracts use bounded changes. For files require a complete delivery manifest. For APIs persist page cursors and retry throttled requests.

| Layer | Proposed object | Contents and purpose |
| --- | --- | --- |
| Bronze | `raw/daily_till_settlement/source/run_id/` | Original deliveries with extract bounds and checksums. Preserve the exact source payload for replay. |
| Silver | `silver_daily_till_settlement` | Typed source records linked to original identifiers, business timestamps, revisions and run IDs. Retain event history where ordering matters. |
| Calculation | `calc_daily_till_settlement` | Eligible records or aggregates with `declared, opening_float, cash_sales, withdrawals, refunds` available for the worked calculation below. |
| Gold | `gold_daily_till_settlement` | One current reporting row per `store_id, register_id, trading_day`, plus measure components, status, as-of time and published run ID. |
| Exceptions | `reject_daily_till_settlement` | Source pointer, failing rule, detected time, owner and resolution status. Keep valid business exceptions available in reporting. |

Use strings for identifiers with leading zeros, UTC timestamps plus local trading dates where relevant, whole numbers for counts and fixed precision decimals for money. Keep currencies separate unless an approved dated conversion applies.

## Processing flow

1. **Extract.** Orchestrate Fabric pipelines to copy cash declarations, card batches and till closing totals into a OneLake lakehouse, preserving unmodified records for replay.
2. **Standardise.** Separate raw, validated and reporting tables. Use PySpark to check required fields and Spark SQL to test joins at the reporting grain. Check the schema before casting. Quarantine invalid identifiers and retain the original source pointer.
3. **Apply the business rule.** Reconcile tender totals by register and trading day while separating cash withdrawals and float changes.
4. **Calculate the reporting measures.** Calculate expected drawer cash from opening float, cash tenders and withdrawals before comparing it with the declared count.
5. **Handle corrections and boundaries.** Assign shifts to trading days using the store cutoff. Compare card batches separately and retain unsettled amounts for the next matching run.
6. **Publish.** Refresh the Power BI semantic model after validating totals against the lakehouse SQL analytics endpoint. Expose the Gold table through a stable consumer view. Show the reporting cutoff and latest successful refresh.
7. **Investigate.** Filter the report by a business key, follow its run ID to Silver and compare against the original extract. Record the decision and replay corrected keys when needed.

## Worked SQL calculation

The example tests one calculation in isolation using synthetic inputs. In production, replace `example` with the prepared calculation relation. For event flags, aggregate the evaluated rows to the Gold key. Preserve numerator and denominator columns for ratios. Recompute totals from components instead of averaging percentages.

```sql
WITH example AS (
    SELECT 840 AS declared,
        100 AS opening_float,
        950 AS cash_sales,
        200 AS withdrawals,
        20 AS refunds
)
SELECT declared-(opening_float+cash_sales-withdrawals-refunds) AS cash_variance
FROM example;
```

Expected result for `cash_variance` is **10**. Validate zero denominators, missing values and invalid ranges before applying the expression. Round only at the agreed reporting precision.

## Acceptance tests

| Test | Expected behaviour |
| --- | --- |
| Worked input | The calculation matches `10` and retains its contributing records. |
| Domain boundaries | Exercise overnight trading and delayed card batches. Resolve by the documented rule or send the ambiguous record for review. Never silently count it twice. |
| Incomplete delivery | Hold the affected release and expose the last successful cutoff. |
| Replay | Loading the same manifest twice gives identical current keys and measures. |
| Correction | Rebuild dependent rows under a new run ID and preserve the prior published version for audit. |
| Access | A restricted consumer cannot read underlying raw records or another scope's detail. |

Run this uniqueness check against the current published view. A passing run returns no rows. Check each key column separately for nulls.

```sql
SELECT store_id, register_id, trading_day, COUNT(*) AS duplicate_count
FROM gold_daily_till_settlement
GROUP BY store_id, register_id, trading_day
HAVING COUNT(*) > 1;
```

Reconcile source rows before joins as accepted, rejected or duplicate. For one-to-many joins, compare distinct source identifiers and control amounts at the original grain. Reconcile the final result to an independently grouped source sample.

## Orchestration and restart

Run `pl_daily_till_settlement` with `run_id`, `window_start_utc`, `window_end_utc`, `as_of_utc` and `mode`. Use scheduled incremental runs and a separately authorised backfill mode. Pick the cadence with the report owner.

1. Read the last committed cursor for each source. Capture a fixed upper bound before copying. Use a commit sequence where available. For timestamps, use a stable tie breaker and an overlap window sized from observed lateness.
2. Register an immutable manifest with source, extract range, schema version, checksum, file or partition, row count and arrival time. An identical retry reuses the manifest. A changed delivery receives a new version.
3. Run Fabric PySpark and Spark SQL for affected keys. Deduplicate by source event ID and revision before joins. Preserve legitimate repeated events. Apply tombstones explicitly. For snapshot-only sources, compare complete snapshots before inferring deletions.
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

- **Access.** Use managed identities where supported, least-privilege workspace and storage roles, and Key Vault for required secrets. Restrict detail by store, region or authorised business function. Tokenise person, payment and device identifiers where present. Publish only fields required for the report. Test access using an unauthorised reporting role as well as an authorised one.
- **Monitoring.** Persist run ID, source cursor, input, duplicate, rejected and accepted counts, affected key count, duration, report version and freshness. Alert the on-call engineer on failures or missed agreed cutoffs. Route business discrepancies to the data owner. Keep raw payloads out of alerts.
- **Deployment.** Version the source mapping, transformations, SQL checks and report definitions in Git. Parameterise environment connections. Promote from development to test to production after reconciliation and access checks. Keep the previous code and published data version available for rollback.
- **Handover.** Demonstrate a normal load, replay of the same delivery, a corrected historical record and a failed publication. Capture the manifest, reconciliation result, report screenshot and recovery run ID as evidence. Agree on retention, refresh targets and exception ownership before production use.

## Interview walkthrough

Start with the decision behind daily till settlement. Trace the worked input through the source manifest, Silver transformation and Gold key. Explain how you would investigate overnight trading and delayed card batches, then demonstrate the correction and report refresh. Use actual measured volumes, latency and outcomes only when available.
