


## Clear three-level hierarchy:                                                                                                                                                                                      
Level 1: Overview
├─ What we're doing (high-level scope, approach)
└─ Links to mid-level docs

Level 2: Elaboration
├─ What needs to happen for each aspect
├─ How we'll approach each part
└─ Links to MECE reference docs

Level 3: MECE Reference
└─ Complete, accurate descriptions of the domains we're working with


Based on _Current documents, I see these potential **Level 3 MECE Reference Domains**:

## Proposed Domains

### 1. ✅ Storage (Done)
**File**: `Storage_Analysis_Complete.md`
**Content**: BigTable tables, sizes, TTLs, active vs abandoned, schema versions, configuration
**Sources**: 01, 08, 10, 11 from _Current

### 2. Data Schema
**Content**: Protobuf structures (Row, RowKey, DimensionSet, MetricSets), field definitions, aggregation rules (sum/max/unique), column family purposes, metric types
**Sources**: 02_bigtable_table_structures, 12_metricsets_to_collector_mapping
**Why MECE**: Describes the data model we're migrating FROM

### 3. BigQuery Target Schema  
**Content**: Target table structure in BigQuery, partitioning strategy, column definitions, how it differs from BigTable protobuf, unification approach
**Sources**: 03_bigquery_aggregated_events_structure, 05_table_unification_strategy
**Why MECE**: Describes the schema we're migrating TO

### 4. API Resources & Fields
**Content**: VideoCloud resources (account, account_video, etc.), which fields are API-accessible, field authorization rules, resource hierarchy, blocked fields/dimensions
**Sources**: 09_bigtable_api_accessibility_analysis, portions of 12_metricsets_to_collector_mapping
**Why MECE**: Describes what the API exposes (scope of what matters for migration)

### 5. Data Pipelines
**Content**: How data flows (Collector → PubSub → Transform-core → BigTable, Chainsaw batch, LumenX pipelines), metadata enrichment, reconciliation process, timezone rebucketing
**Sources**: 13_metadata_handling_analysis, portions of 02_bigtable_table_structures (pipeline integration sections)
**Why MECE**: Describes how data moves through the system

---

## Documents That Would Be Level 2 (Elaboration)
- 04_schema_mapping - How we'll transform schema
- 06_gcp_migration_tool_comparison - Which tools we'll use
- 14_alltime_query_performance_analysis - How we'll handle alltime queries
- Migration execution strategy
- Validation approach
- API changes needed

---

## Not MECE Reference Material
- 07_migration_feasibility_summary - This is decision/planning, not domain description
- Cost estimates, timelines, risk assessments - Level 2 elaboration

---

**Question**: Does this domain breakdown make sense? Should I combine any (like Schema + BigQuery Target = "Data Models")? Split any further?