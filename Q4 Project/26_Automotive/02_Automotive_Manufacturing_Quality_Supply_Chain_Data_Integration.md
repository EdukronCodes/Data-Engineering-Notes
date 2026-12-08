# Automotive Manufacturing Quality & Supply Chain Data Integration

**Automotive · Project 2 · Azure Data Engineering**

This implementation design uses illustrative schemas, schedules and values. No candidate was assigned to this project.

## Business objective

Plant quality teams need to trace a defect from a finished unit to its production order, installed component, supplier lot and inspection history. Procurement needs supplier performance measures that distinguish quality failures from delivery shortages. The design keeps production quantities, defect events and receipts at separate levels of detail.

## Architecture

```mermaid
flowchart TD
    A["ERP orders and goods receipts"] --> D["Azure Data Factory"]
    B["Quality inspections and dispositions"] --> D
    C["Supplier notices and lot certificates"] --> D
    D --> E["ADLS Gen2 Bronze"]
    F["Manufacturing execution events"] --> G["Azure Event Hubs"]
    G --> H["Databricks Structured Streaming"]
    H --> E
    E --> I["PySpark and Silver Delta tables"]
    I --> J["Lot genealogy and quality checks"]
    J --> K["Gold facts and traceability bridge"]
    K --> L["Microsoft Fabric Warehouse"]
    L --> M["Power BI quality and supplier reports"]
```

Batch ingestion alone is sufficient when shop-floor events arrive as scheduled extracts. Use Event Hubs for the illustrated event-driven path. Keep quality reporting read-only with respect to plant control systems. Formal disposition and release decisions remain in the authorised quality system.

## Source contracts

| System | Required identifiers and attributes | Change handling |
| --- | --- | --- |
| ERP purchasing | Company, PO, line, schedule, supplier, part, ordered quantity, promised date | Keep original and approved revised promises |
| Warehouse receipts | Plant, receipt document, line, supplier lot, accepted and rejected units, unit of measure | Preserve returns and reversal references |
| Manufacturing execution system | Plant, station, production order, unit serial, operation, component lot, quantity, event ID and time | Append assembly, removal, replacement and rework events |
| Quality management system | Inspection, attempt, inspected unit or sample, defect code, severity, decision, disposition revision | Keep original result and final disposition separately |
| Supplier notices | Supplier, shipment, lot, part revision and expected quantity | Retain superseded notices and shipment splits |
| Master data | Product revisions, bill of materials, unit conversions, plant shifts, supplier aliases | Resolve versions at event time |

Use composite lot identity such as supplier, part revision and supplier lot. Include plant and internal lot mapping where the same external lot is split or relabelled. A lot number alone is insufficient.

## Data model and lineage

| Object | Grain | Purpose |
| --- | --- | --- |
| `silver_receipt_line` | Receipt document and line | Signed quantities in original and standard units |
| `silver_operation_event` | Plant and immutable event ID | Assembly, rework and completion timeline |
| `silver_inspection_attempt` | Inspection, inspected unit and attempt | First-pass and final results |
| `silver_defect_event` | Inspection and defect occurrence | Multiple defect observations per unit |
| `bridge_lot_unit` | Lot, component, finished unit and installation interval | Forward and reverse traceability, including removals |
| `gold_supplier_delivery` | PO schedule line and as-of cutoff | Eligible promise, net on-time receipts and delivery status |
| `gold_quality_shift` | Plant, line, operation, shift and product revision | First-pass yield, rework, scrap and coverage |
| `gold_supplier_quality` | Supplier, part revision and receipt cohort | Confirmed nonconforming units, received units and inspection coverage |

## Processing sequence

1. **Land ERP and quality changes.** ADF copies bounded changes from private systems through an approved integration runtime where needed. Save immutable extracts, schema versions and manifests under `bronze/manufacturing/<source>/<plant>/<date>/<run_id>/`.
2. **Capture production events.** Preserve the original message, event ID, device sequence, event time, ingestion time and broker partition and offset. Use a separate durable checkpoint per streaming query. Retain replayable raw events before applying lateness limits.
3. **Standardise identity and units.** Resolve plant, supplier, part revision, lot aliases and unit conversions at the event date. Store UTC and local shift date. Quarantine impossible quantities, ambiguous mappings and conflicting duplicates.
4. **Build component genealogy.** Pair installation and removal events by finished unit, component position and sequence. Represent active intervals as `[installed_at, removed_at)`. Preserve historical links for removed parts. Propagate internal lot splits through explicit parent-child edges and reject cycles.
5. **Resolve inspections.** Deduplicate by source inspection and revision. Determine the first valid inspection attempt per unit and operation before joining defects. Count one failed unit even when it has several defect codes. Keep retest success separate from first-pass success.
6. **Reconcile supplier deliveries.** Map receipts to a PO schedule using explicit allocations. Convert quantities before evaluating short delivery. Separate returns, reversals and cancelled schedules. Freeze the selected promise baseline and document whether the report uses the original or revised promise.
7. **Curate reporting tables.** Aggregate inspection, production and delivery facts independently. Join only conformed dimensions or already aligned aggregates. Load affected Gold partitions into Fabric Warehouse staging, reconcile counts and publish a consistent version through T-SQL views.
8. **Serve decisions.** Plant dashboards show yield and defect distribution by shift. Procurement sees delivery reliability and supplier quality by receipt cohort. A restricted traceability report supports both supplier-lot-to-unit and unit-to-supplier investigations.

## Traceability query

The following T-SQL pattern expects bound parameters. Filter by installation time to distinguish components fitted at the requested instant from every unit that has ever contained the lot.

```sql
SELECT DISTINCT plant_id, finished_unit_id, component_position
FROM bridge_lot_unit
WHERE supplier_id = @supplier_id
  AND part_revision = @part_revision
  AND supplier_lot = @supplier_lot
  AND installed_at <= @as_of
  AND (removed_at IS NULL OR removed_at > @as_of);
```

For reverse tracing, start with the finished unit and retrieve all installation intervals, receipt references and inspection identifiers. Flag unknown links as incomplete. Never infer a specific lot solely from the manufacturing date.

## PySpark first-pass calculation

Resolve source corrections and invalidated attempts before ranking. `operation_instance` identifies the original operation and its associated retests, while a genuinely new production operation receives a new instance.

```python
from pyspark.sql import functions as F, Window

unit = ["plant_id", "finished_unit_id", "operation_instance"]
w = Window.partitionBy(*unit).orderBy("attempt_no", "event_at", "event_id")
first = (valid_inspections
    .withColumn("position", F.row_number().over(w))
    .filter("position = 1"))
quality = (first.groupBy("plant_id", "line_id", "operation_id",
                         "shift_date", "shift_id", "product_revision")
    .agg(F.count("*").alias("observed"),
         F.sum(F.when(F.col("result") == "PASS", 1).otherwise(0)).alias("passed"),
         F.sum(F.when(F.col("result").isin("PASS", "FAIL"), 1)
               .otherwise(0)).alias("decided"))
    .withColumn("first_pass_pct",
                F.when(F.col("decided") > 0, 100.0 * F.col("passed") / F.col("decided"))))
```

Compare observed units with the production population. Pending inspections and units without inspections must remain visible in coverage reporting.

## Measures and worked example

| Measure | Calculation | Interpretation |
| --- | --- | --- |
| First-pass yield | First-attempt passes divided by decided first attempts | Later rework cannot change the original result unless the source corrects it |
| Defective unit rate | Distinct nonconforming inspected units divided by inspected units | Multiple defects on one unit count once |
| Supplier parts per million | Confirmed supplier-attributable defective units divided by received units in the same cohort, multiplied by one million | Report sampling coverage. Avoid extrapolating sampled defects without an approved method |
| On-time in-full rate | Eligible due schedules received in full by the agreed promise divided by eligible due schedules | Cap credited units per schedule before aggregation |
| Traceability coverage | Required installed positions with a resolved lot divided by all required installed positions | Show missing or ambiguous links separately |

Suppose 200 units have a decided first inspection. Twelve fail, nine of those pass rework, and three remain unresolved. First-pass yield is 94 percent. The eventual pass share at that cutoff is 98.5 percent. Additional defect codes on the same twelve units do not alter either result.

```sql
WITH sample AS (
    SELECT 200 AS inspected, 12 AS failed_first, 9 AS recovered
)
SELECT 100.0 * (inspected - failed_first) / NULLIF(inspected,0) AS first_pass_pct,
       100.0 * (inspected - failed_first + recovered) / NULLIF(inspected,0) AS eventual_pass_pct
FROM sample;
```

## Acceptance and recovery

- Replay a duplicated event from a different broker offset. The immutable event ID must prevent a second assembly or inspection record.
- Replace lot A with lot B on the same unit. A query before replacement must return A. At the exact replacement timestamp it must return B. A complete history must retain both.
- Split a supplier lot across plants and relabel a child lot. Forward tracing must return the attributable units without duplicate paths inflating counts.
- Receive 60 units before the promise and 40 after it against an order for 100. Final quantity is complete but the on-time in-full flag is false.
- Post an inspection correction after shift close. Recompute the affected unit history, original shift and supplier cohort. Preserve the prior report version and record the restatement reason.
- Hold publication if a required conversion is missing or an installation interval overlaps another active part in the same exclusive position. Surface unresolved references in a controlled queue.

**Streaming recovery.** Monitor consumer lag, checkpoint health, late events and unmapped lots by plant. Choose the event-time watermark from observed lateness. Reprocess late arrivals from Bronze through a bounded repair job. If a checkpoint is lost, replay from retained data into staging and deduplicate by event ID before promotion. The batch cursor below governs ERP extracts and reporting publication independently of streaming offsets.

**Performance and access.** Partition large event tables by suitable event dates after measuring volume. Avoid a partition per serial number. Inspect joins for skew on large lots. Restrict plant detail by role, isolate supplier-facing views by supplier and keep financial terms out of shop-floor reporting.


## Orchestration and restart

Run `pl_automotive_manufacturing` with `run_id`, `window_start_utc`, `window_end_utc`, `as_of_utc` and `mode`. Use scheduled incremental runs and a separately authorised backfill mode. Pick the cadence with the report owner.

1. Read the last committed cursor for each source. Capture a fixed upper bound before copying. Use a commit sequence where available. For timestamps, use a stable tie breaker and an overlap window sized from observed lateness.
2. Register an immutable manifest with source, extract range, schema version, checksum, file or partition, row count and arrival time. An identical retry reuses the manifest. A changed delivery receives a new version.
3. Run Azure Databricks PySpark for affected keys. Deduplicate by source event ID and revision before joins. Preserve legitimate repeated events. Apply tombstones explicitly. For snapshot-only sources, compare complete snapshots before inferring deletions.
4. Write a candidate reporting version. Reconcile it independently, then promote the approved version through Fabric Warehouse views. Advance the cursor only after publication succeeds. Track report refresh separately so a dashboard failure can retry without reloading data.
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
