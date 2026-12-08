# Member Tier History

**Yogananda Sharabu · Retail · Project 2 of 3**

This Azure Data Engineering design expands the résumé project into an implementation plan. Table names, controls and test values are illustrative. Confirm source contracts and reporting policies with the business owner.

## Business question and deliverable

Campaign teams need the membership tier that applied on a particular date, including changes caused by returned purchases. The pipeline produces a historical tier dimension for campaign selection.

**Core technologies** — Azure Databricks, PySpark, Delta Lake, Azure SQL, Azure Monitor.

## Architecture

```mermaid
flowchart TD
    A["Qualifying purchases and tier rules"] --> B["Databricks Workflows"]
    B --> C["Bronze · ADLS Gen2"]
    C --> D["Silver · Azure Databricks PySpark"]
    D --> E{"Keys and totals valid?"}
    E -->|No| X["Exceptions with source reference"]
    E -->|Yes| F["Gold · Delta Lake"]
    F --> G["Azure SQL reporting views"]
    G --> H["Member Tier History"]
```

Use a Databricks job to process landed files. Merge validated changes into Delta, stage the reporting slice in Azure SQL and publish it in a SQL transaction. Send job diagnostics to Azure Monitor.

## Source contract and data model

**Inputs** — Qualifying purchases and tier rules. Confirm the source owner, stable identifier, update sequence, timezone and deletion signal for each feed. For database extracts use bounded changes. For files require a complete delivery manifest. For APIs persist page cursors and retry throttled requests.

| Layer | Proposed object | Contents and purpose |
| --- | --- | --- |
| Bronze | `raw/member_tier_history/source/run_id/` | Original deliveries with extract bounds and checksums. Preserve the exact source payload for replay. |
| Silver | `silver_member_tier_history` | Typed source records linked to original identifiers, business timestamps, revisions and run IDs. Retain event history where ordering matters. |
| Calculation | `calc_member_tier_history` | Eligible records or aggregates with `rolling_spend, threshold` available for the worked calculation below. |
| Gold | `gold_member_tier_history` | One current reporting row per `member_token, valid_from`, plus measure components, status, as-of time and published run ID. |
| Exceptions | `reject_member_tier_history` | Source pointer, failing rule, detected time, owner and resolution status. Keep valid business exceptions available in reporting. |

Use strings for identifiers with leading zeros, UTC timestamps plus local trading dates where relevant, whole numbers for counts and fixed precision decimals for money. Keep currencies separate unless an approved dated conversion applies.

## Processing flow

1. **Extract.** Ingest qualifying purchases and tier rules into dated Delta partitions and record source counts in an Azure SQL control table.
2. **Standardise.** Build reusable PySpark transformations in Azure Databricks. Resolve duplicate business keys with a deterministic sort on revision and ingestion time. Check the schema before casting. Quarantine invalid identifiers and retain the original source pointer.
3. **Apply the business rule.** Recalculate rolling eligible spend and retain effective dates for every membership tier change.
4. **Calculate the reporting measures.** Close the previous tier record when a new tier takes effect and test for gaps or overlapping validity intervals.
5. **Handle corrections and boundaries.** Select the highest qualifying threshold in the applicable policy version. Use half-open validity intervals and replay the affected rolling window after refunds.
6. **Publish.** Monitor failed batches in Azure Monitor and replay only the affected partitions after reconciling source and target counts. Expose the Gold table through a stable consumer view. Show the reporting cutoff and latest successful refresh.
7. **Investigate.** Filter the report by a business key, follow its run ID to Silver and compare against the original extract. Record the decision and replay corrected keys when needed.

## Worked SQL calculation

The example tests one calculation in isolation using synthetic inputs. In production, replace `example` with the prepared calculation relation. For event flags, aggregate the evaluated rows to the Gold key. Preserve numerator and denominator columns for ratios. Recompute totals from components instead of averaging percentages.

```sql
WITH example AS (
    SELECT 1240 AS rolling_spend,
        1200 AS threshold
)
SELECT CASE WHEN rolling_spend>=threshold THEN 1 ELSE 0 END AS eligible_for_tier
FROM example;
```

Expected result for `eligible_for_tier` is **1**. Validate zero denominators, missing values and invalid ranges before applying the expression. Round only at the agreed reporting precision.

## Acceptance tests

| Test | Expected behaviour |
| --- | --- |
| Worked input | The calculation matches `1` and retains its contributing records. |
| Domain boundaries | Exercise retroactive refunds and tier thresholds revised mid-year. Resolve by the documented rule or send the ambiguous record for review. Never silently count it twice. |
| Incomplete delivery | Hold the affected release and expose the last successful cutoff. |
| Replay | Loading the same manifest twice gives identical current keys and measures. |
| Correction | Rebuild dependent rows under a new run ID and preserve the prior published version for audit. |
| Access | A restricted consumer cannot read underlying raw records or another scope's detail. |

Run this uniqueness check against the current published view. A passing run returns no rows. Check each key column separately for nulls.

```sql
SELECT member_token, valid_from, COUNT(*) AS duplicate_count
FROM gold_member_tier_history
GROUP BY member_token, valid_from
HAVING COUNT(*) > 1;
```

Reconcile source rows before joins as accepted, rejected or duplicate. For one-to-many joins, compare distinct source identifiers and control amounts at the original grain. Reconcile the final result to an independently grouped source sample.

## Orchestration and restart

Run `pl_member_tier_history` with `run_id`, `window_start_utc`, `window_end_utc`, `as_of_utc` and `mode`. Use scheduled incremental runs and a separately authorised backfill mode. Pick the cadence with the report owner.

1. Read the last committed cursor for each source. Capture a fixed upper bound before copying. Use a commit sequence where available. For timestamps, use a stable tie breaker and an overlap window sized from observed lateness.
2. Register an immutable manifest with source, extract range, schema version, checksum, file or partition, row count and arrival time. An identical retry reuses the manifest. A changed delivery receives a new version.
3. Run Azure Databricks PySpark for affected keys. Deduplicate by source event ID and revision before joins. Preserve legitimate repeated events. Apply tombstones explicitly. For snapshot-only sources, compare complete snapshots before inferring deletions.
4. Write a candidate reporting version. Reconcile it independently, then promote the approved version through Azure SQL reporting views. Advance the cursor only after publication succeeds. Track report refresh separately so a dashboard failure can retry without reloading data.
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

Start with the decision behind member tier history. Trace the worked input through the source manifest, Silver transformation and Gold key. Explain how you would investigate retroactive refunds and tier thresholds revised mid-year, then demonstrate the correction and report refresh. Use actual measured volumes, latency and outcomes only when available.
