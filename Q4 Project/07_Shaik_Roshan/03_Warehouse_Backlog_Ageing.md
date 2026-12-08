# Warehouse Backlog Ageing

**Shaik Roshan · Retail · Project 3 of 3**

This Azure Data Engineering design expands the résumé project into an implementation plan. Table names, controls and test values are illustrative. Confirm source contracts and reporting policies with the business owner.

## Business question and deliverable

Fulfilment supervisors need to prioritise open quantities and explain why orders remain unshipped at the daily cutoff. The pipeline produces a backlog dashboard by fulfilment zone and service priority.

**Core technologies** — Azure Data Factory, Azure Databricks, PySpark, Delta Lake, Synapse SQL.

## Architecture

```mermaid
flowchart TD
    A["Open order snapshots and dispatch confirmations"] --> B["Azure Data Factory"]
    B --> C["Bronze · ADLS Gen2"]
    C --> D["Silver · Azure Databricks PySpark"]
    D --> E{"Keys and totals valid?"}
    E -->|No| X["Exceptions with source reference"]
    E -->|Yes| F["Gold · Delta Lake and curated Parquet"]
    F --> G["Synapse serverless SQL views"]
    G --> H["Warehouse Backlog Ageing"]
```

Transform changes in Databricks Delta tables. Export approved Parquet to a new versioned folder. Validate the export and point the Synapse serverless view at that version. Avoid reading multiple complete exports together.

## Source contract and data model

**Inputs** — Open order snapshots and dispatch confirmations. Confirm the source owner, stable identifier, update sequence, timezone and deletion signal for each feed. For database extracts use bounded changes. For files require a complete delivery manifest. For APIs persist page cursors and retry throttled requests.

| Layer | Proposed object | Contents and purpose |
| --- | --- | --- |
| Bronze | `raw/warehouse_backlog_ageing/source/run_id/` | Original deliveries with extract bounds and checksums. Preserve the exact source payload for replay. |
| Silver | `silver_warehouse_backlog_ageing` | Typed source records linked to original identifiers, business timestamps, revisions and run IDs. Retain event history where ordering matters. |
| Calculation | `calc_warehouse_backlog_ageing` | Eligible records or aggregates with `released, shipped, cancelled` available for the worked calculation below. |
| Gold | `gold_warehouse_backlog_ageing` | One current reporting row per `warehouse_id, line_id, cutoff_at`, plus measure components, status, as-of time and published run ID. |
| Exceptions | `reject_warehouse_backlog_ageing` | Source pointer, failing rule, detected time, owner and resolution status. Keep valid business exceptions available in reporting. |

Use strings for identifiers with leading zeros, UTC timestamps plus local trading dates where relevant, whole numbers for counts and fixed precision decimals for money. Keep currencies separate unless an approved dated conversion applies.

## Processing flow

1. **Extract.** Copy open order snapshots and dispatch confirmations to a dated landing area with Azure Data Factory. Track successful loads separately for each source.
2. **Standardise.** Use Databricks PySpark jobs to validate records and write Delta tables. Export curated Parquet partitions for Synapse serverless SQL reporting. Check the schema before casting. Quarantine invalid identifiers and retain the original source pointer.
3. **Apply the business rule.** Rebuild the unshipped balance at each cutoff and age it from the first release to the warehouse.
4. **Calculate the reporting measures.** Persist daily snapshots so subsequent dispatches do not rewrite the backlog reported on an earlier date.
5. **Handle corrections and boundaries.** Use only events effective by cutoff. Preserve earlier published versions when correcting historical snapshots. Flag negative balances.
6. **Publish.** Check partition counts and SQL aggregates before switching reporting views to the new delivery. Retain the previous version for recovery. Expose the Gold table through a stable consumer view. Show the reporting cutoff and latest successful refresh.
7. **Investigate.** Filter the report by a business key, follow its run ID to Silver and compare against the original extract. Record the decision and replay corrected keys when needed.

## Worked SQL calculation

The example tests one calculation in isolation using synthetic inputs. In production, replace `example` with the prepared calculation relation. For event flags, aggregate the evaluated rows to the Gold key. Preserve numerator and denominator columns for ratios. Recompute totals from components instead of averaging percentages.

```sql
WITH example AS (
    SELECT 50 AS released,
        32 AS shipped,
        4 AS cancelled
)
SELECT released-shipped-cancelled AS open_units
FROM example;
```

Expected result for `open_units` is **14**. Validate zero denominators, missing values and invalid ranges before applying the expression. Round only at the agreed reporting precision.

## Acceptance tests

| Test | Expected behaviour |
| --- | --- |
| Worked input | The calculation matches `14` and retains its contributing records. |
| Domain boundaries | Exercise partial dispatches and orders placed on customer hold. Resolve by the documented rule or send the ambiguous record for review. Never silently count it twice. |
| Incomplete delivery | Hold the affected release and expose the last successful cutoff. |
| Replay | Loading the same manifest twice gives identical current keys and measures. |
| Correction | Rebuild dependent rows under a new run ID and preserve the prior published version for audit. |
| Access | A restricted consumer cannot read underlying raw records or another scope's detail. |

Run this uniqueness check against the current published view. A passing run returns no rows. Check each key column separately for nulls.

```sql
SELECT warehouse_id, line_id, cutoff_at, COUNT(*) AS duplicate_count
FROM gold_warehouse_backlog_ageing
GROUP BY warehouse_id, line_id, cutoff_at
HAVING COUNT(*) > 1;
```

Reconcile source rows before joins as accepted, rejected or duplicate. For one-to-many joins, compare distinct source identifiers and control amounts at the original grain. Reconcile the final result to an independently grouped source sample.

## Orchestration and restart

Run `pl_warehouse_backlog_ageing` with `run_id`, `window_start_utc`, `window_end_utc`, `as_of_utc` and `mode`. Use scheduled incremental runs and a separately authorised backfill mode. Pick the cadence with the report owner.

1. Read the last committed cursor for each source. Capture a fixed upper bound before copying. Use a commit sequence where available. For timestamps, use a stable tie breaker and an overlap window sized from observed lateness.
2. Register an immutable manifest with source, extract range, schema version, checksum, file or partition, row count and arrival time. An identical retry reuses the manifest. A changed delivery receives a new version.
3. Run Azure Databricks PySpark for affected keys. Deduplicate by source event ID and revision before joins. Preserve legitimate repeated events. Apply tombstones explicitly. For snapshot-only sources, compare complete snapshots before inferring deletions.
4. Write a candidate reporting version. Reconcile it independently, then promote the approved version through Synapse serverless SQL views. Advance the cursor only after publication succeeds. Track report refresh separately so a dashboard failure can retry without reloading data.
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

Start with the decision behind warehouse backlog ageing. Trace the worked input through the source manifest, Silver transformation and Gold key. Explain how you would investigate partial dispatches and orders placed on customer hold, then demonstrate the correction and report refresh. Use actual measured volumes, latency and outcomes only when available.
