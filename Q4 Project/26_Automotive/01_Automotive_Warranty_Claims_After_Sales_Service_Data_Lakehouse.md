# Automotive Warranty Claims & After-Sales Service Data Lakehouse

**Automotive · Project 1 · Azure Data Engineering**

This implementation design uses illustrative schemas and synthetic examples. No candidate was assigned to this project.

## Business objective

A warranty manager needs to explain the difference between what dealers claimed, what the manufacturer approved and what finance paid. Service managers also need to identify repeat visits, slow repairs and recurring component faults. A shared lakehouse connects repair orders to claim decisions without multiplying amounts when a repair contains several parts or payments.

## Architecture

```mermaid
flowchart TD
    A["Dealer repairs and parts"] --> E["Azure Data Factory"]
    B["Warranty decisions and revisions"] --> E
    C["Vehicle and coverage master"] --> E
    D["ERP payments and credits"] --> E
    E --> F["ADLS Gen2 Bronze"]
    F --> G["Azure Databricks and PySpark"]
    G --> H["Silver Delta histories"]
    G --> X["Rejected records"]
    H --> I["Coverage and payment checks"]
    I --> J["Gold Delta facts"]
    J --> K["Fabric Lakehouse via OneLake"]
    K --> L["SQL analytics endpoint and Power BI"]
```

Use an authorised OneLake shortcut to the approved Delta tables or copy them into managed Fabric tables. Check table visibility before the semantic model refresh. Keep the identifiable vehicle mapping in a separately controlled location.

## Source systems and ingestion contracts

| Source | Example key and fields | Load approach |
| --- | --- | --- |
| Dealer management system | Dealer, repair order, line, VIN, open and close times, odometer, complaint, operation, part | Incremental extracts with dealer-local timezone and update sequence |
| Warranty portal | Claim, line, revision, decision, reason, submitted amount, approved amount, currency | Append all revisions, including withdrawals and reinstatements |
| Vehicle master | VIN, model, production date, sale date, market, in-service date | Retain effective-dated vehicle and market attributes |
| Warranty policy | Policy version, component group, market, time and mileage limits, exclusions | Controlled effective-dated reference load |
| Parts and labour master | Part, supersession, operation, standard hours, contracted rate | Versioned reference snapshots |
| Finance ERP | Payment document, allocation, claim line, signed settlement amount, posting date | Incremental postings including credits and reversals |

Use a self-hosted integration runtime for private dealer databases when required. For APIs persist pagination state and retry transient errors with backoff. A sample schedule runs dealer and claim feeds hourly, finance nightly and reference tables before dependent loads. Display separate freshness indicators when finance trails operations.

## Lakehouse model

| Object | One row represents | Purpose |
| --- | --- | --- |
| `silver_repair_line` | Dealer, repair order and operation line | Service dates, component group, distance and repair status |
| `silver_claim_revision` | Claim, line and source revision | Complete decision history with effective and arrival times |
| `bridge_claim_repair` | Claim line and linked repair line | Traceability and an approved cost allocation weight where needed |
| `silver_payment_allocation` | Finance document and allocation line | Signed settlements and reversals in a stated currency |
| `dim_vehicle`, `dim_dealer`, `dim_policy` | An effective-dated business entity version | Point-in-time reporting with surrogate keys |
| `gold_claim_balance` | Claim line, currency and as-of cutoff | Latest eligible decision, requested, approved, paid and outstanding amounts |
| `gold_service_visit` | Dealer and repair order | Turnaround, repeat visit status and component family |
| `gold_warranty_month` | Market, model, component family, month and currency | Counts, costs, eligibility exceptions and trend measures |

## End-to-end processing

1. **Capture the delivery.** Parameterise ADF by dealer, entity and extraction range. Write immutable files under `bronze/warranty/<source>/<entity>/<date>/<run_id>/`. Store row counts, checksums and source cursors in an Azure SQL control table.
2. **Validate and protect identifiers.** Standardise timestamps, distance units and currencies. Replace VINs with controlled tokens before broad analytical access. Keep customer names, addresses and free-text service notes out of general reporting. Preserve source IDs for restricted investigation.
3. **Build vehicle and policy history.** Use Type 2 dimensions with inclusive start and exclusive end timestamps. Join each repair to the vehicle, policy and part version applicable on the contractual eligibility date. Reject ambiguous matches.
4. **Resolve claim changes.** Retain all revisions. At each reporting cutoff select the most recent eligible revision using source revision, event time and a stable source sequence. Exclude superseded amounts from current totals. Preserve rejected and withdrawn states for audit.
5. **Assess coverage.** Compare service date, in-service date, mileage, market, component and exclusions against the governing policy. Route missing distance, conflicting coverage or special approvals to review. Keep the calculated indicator separate from the actual adjudicator decision.
6. **Reconcile settlements.** Aggregate signed finance allocations by claim line and currency before joining the latest decision. Keep unapplied payments in a separate queue. Distinguish pending decisions, unpaid approvals, partial payments, settled amounts and overpayments.
7. **Build service measures.** Calculate elapsed time only for valid closed visits. Track open visits separately. For repeat repairs, order visits by vehicle token and component family, collapse duplicate lines and compare the next qualifying visit with the previous close date. Parameterise the repeat window and exclude planned follow-ups according to policy.
8. **Publish and investigate.** Release detail and summary tables together under one reporting version. A service lead can drill from model and component to the repair order. Finance can drill from an outstanding balance to the decision revision and settlement documents.

## PySpark transformation pattern

The source contract must guarantee a unique ordering sequence within each claim line. Reject conflicting ties before applying this window. For historical reporting, apply both effective-time and knowledge-time bounds as required by the reporting policy.

```python
from pyspark.sql import functions as F, Window

keys = ["claim_id", "line_id"]
w = Window.partitionBy(*keys).orderBy(
    F.desc("revision_no"), F.desc("decision_at"), F.desc("source_sequence")
)
latest = (claim_history
    .filter((F.col("decision_at") <= F.lit(cutoff)) &
            (F.col("arrived_at") <= F.lit(cutoff)))
    .withColumn("rn", F.row_number().over(w))
    .filter("rn = 1").drop("rn"))
paid = (allocations
    .filter((F.col("posted_at") <= F.lit(cutoff)) &
            (F.col("arrived_at") <= F.lit(cutoff)))
    .groupBy(*keys, "currency")
    .agg(F.sum("signed_amount").alias("paid")))
balances = (latest.join(paid, keys + ["currency"], "left")
    .fillna({"paid": 0})
    .withColumn("outstanding", F.col("approved_amount") - F.col("paid")))
unmatched = paid.join(latest, keys + ["currency"], "left_anti")
```

The input allocations must already be deduplicated. Preserve a null approval for undecided lines. Only treat a missing payment as zero after confirming finance feed completeness.

## Worked settlement example

A dealer submits 1,200 currency units. Revision 1 approves 900 and revision 2 replaces that approval with 1,000. Finance posts 600, 250 and a reversal of 50. The latest approval is 1,000, net paid is 800 and outstanding is 200. Summing both decision revisions would double count the obligation.

```sql
WITH payments AS (
    SELECT 600 AS amount UNION ALL SELECT 250 UNION ALL SELECT -50
)
SELECT 1000 AS approved, SUM(amount) AS net_paid,
       1000 - SUM(amount) AS outstanding
FROM payments;
```

## Reporting and controls

| Measure | Definition | Guardrail |
| --- | --- | --- |
| Approved value share | Approved amount divided by submitted amount for decided lines | Report by currency and exclude a zero denominator |
| Outstanding balance | Latest approved amount less net posted allocations | Preserve negative balances for overpayment review |
| Repair turnaround | Close timestamp less open timestamp | Report median and P90 separately from open backlog |
| Repeat repair rate | Eligible visits with a qualifying return divided by eligible visits | Exclude visits without a complete observation window |
| Warranty cost per vehicle | Approved cost divided by distinct eligible vehicles in the defined exposure cohort | Publish cohort definition and coverage alongside cost |

## Acceptance tests and failure handling

- Two repair lines and three payments linked to one claim must preserve the original claim total. Validate bridge weights sum to one before allocating costs.
- An approval revision received after month-end must leave the frozen close intact. Issue a separate restated version when authorised.
- A payment reversal must reduce net paid exactly once. A payment in a different currency must remain unmatched until an approved conversion exists.
- A revisit inside the configured window qualifies only when the vehicle and component rules match. Missing odometer readings must remain reviewable.
- A missing dealer delivery must appear in completeness reporting. Hold affected financial publication until all required feeds reconcile.

**Physical design.** Start with date partitions for large event histories only when volume warrants them. Avoid a partition per vehicle or claim. Compact small files and inspect skew by dealer. Rebuild only affected claim IDs and the adjacent service visits whose repeat indicators can change.

**Report access.** Restrict dealer views to assigned dealers. Separate finance settlement detail from service reporting. Audit exports of vehicle-level records and apply an agreed retention schedule.


## Orchestration and restart

Run `pl_automotive_warranty` with `run_id`, `window_start_utc`, `window_end_utc`, `as_of_utc` and `mode`. Use scheduled incremental runs and a separately authorised backfill mode. Pick the cadence with the report owner.

1. Read the last committed cursor for each source. Capture a fixed upper bound before copying. Use a commit sequence where available. For timestamps, use a stable tie breaker and an overlap window sized from observed lateness.
2. Register an immutable manifest with source, extract range, schema version, checksum, file or partition, row count and arrival time. An identical retry reuses the manifest. A changed delivery receives a new version.
3. Run Azure Databricks PySpark for affected keys. Deduplicate by source event ID and revision before joins. Preserve legitimate repeated events. Apply tombstones explicitly. For snapshot-only sources, compare complete snapshots before inferring deletions.
4. Write a candidate reporting version. Reconcile it independently, then promote the approved version through Fabric Lakehouse SQL views. Advance the cursor only after publication succeeds. Track report refresh separately so a dashboard failure can retry without reloading data.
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

- **Access.** Use managed identities where supported, least-privilege workspace and storage roles, and Key Vault for required secrets. Use separate identities for ingestion, transformation and reporting. Log access to restricted detail. Test access using an unauthorised reporting role as well as an authorised one.
- **Monitoring.** Persist run ID, source cursor, input, duplicate, rejected and accepted counts, affected key count, duration, report version and freshness. Alert the on-call engineer on failures or missed agreed cutoffs. Route business discrepancies to the data owner. Keep raw payloads out of alerts.
- **Deployment.** Version the source mapping, transformations, SQL checks and report definitions in Git. Parameterise environment connections. Promote from development to test to production after reconciliation and access checks. Keep the previous code and published data version available for rollback.
- **Handover.** Demonstrate a normal load, replay of the same delivery, a corrected historical record and a failed publication. Capture the manifest, reconciliation result, report screenshot and recovery run ID as evidence. Agree on retention, refresh targets and exception ownership before production use.
