# FirstFrost — Progress Tracker
 
Running record of all work, organized by AD350 week and milestone. 
 
---
 
## Milestone 1 — Schema Foundation
 
Issues #1–#5 · Branch prefix: `schema/`, `1-`, `5-`
 
**Progress:** 0 / 5 issues closed
 
| Issue | Title | Branch | PR | Status |
|-------|-------|--------|----|--------|
| #1 | Provision firstfrost-ad350 and run status check | `1-provision-status-check` | | open |
| #2 | Deploy four custom ENUM types | `schema/2-enums` | | open |
| #3 | Deploy five core tables in dependency order | `schema/3-tables` | | open |
| #4 | ALTER TABLE and TRUNCATE vs DROP demo | `schema/4-evolution-demo` | | open |
| #5 | Insert baseline test rows | `5-seed-test-data` | | open |
 
---
 
## Milestone 2 — Integrity and Security
 
Issues #6–#9 · Branch prefix: `6-`, `9-`, `schema/`
 
**Progress:** 0 / 4 issues closed
 
| Issue | Title | Branch | PR | Status |
|-------|-------|--------|----|--------|
| #6 | FK violation, CASCADE, and SET NULL tests | `6-referential-integrity-tests` | | open |
| #7 | Deploy triggers | `schema/7-triggers` | | open |
| #8 | Enable RLS and deploy policies | `schema/8-rls-policies` | | open |
| #9 | Verify complete schema with information_schema | `9-schema-verification` | | open |
 
---
 
## Milestone 3 — Performance and JSONB
 
Issues #10–#12 · Branch prefix: `10-`, `perf/`, `schema/`
 
**Progress:** 0 / 3 issues closed
 
| Issue | Title | Branch | PR | Status |
|-------|-------|--------|----|--------|
| #10 | Generate 100K data_logs rows | `10-seed-performance-data` | | open |
| #11 | EXPLAIN ANALYZE baseline and index deployment | `perf/11-indexing` | | open |
| #12 | JSONB metadata column and GIN index | `schema/12-jsonb-metadata` | | open |
 
---
 
## Milestone 4 — Queries and API
 
Issues #13–#16 · Branch prefix: `analytics/`, `api/`, `16-`
 
**Progress:** 0 / 4 issues closed
 
| Issue | Title | Branch | PR | Status |
|-------|-------|--------|----|--------|
| #13 | ILIKE, IS NULL, and three JOIN types | `analytics/13-filtering-joins` | | open |
| #14 | Postman environment and auth setup | `api/14-postman-setup` | | open |
| #15 | Postman CRUD request suite | `api/15-postman-crud` | | open |
| #16 | RLS cross-user verification | `16-rls-cross-user-test` | | open |
 
---
 
---
 
# Weekly Dev Log
 
---
 
## Week 1 — Cloud Provisioning
 
**AD350 focus:** Setting up a cloud PostgreSQL instance and verifying connectivity.
**FirstFrost work:** Issue #1
**Milestone:** 1 — Schema Foundation
 
### Issues and PRs
 
| Issue | PR | Branch | Merged |
|-------|----|--------|--------|
| #1 Provision firstfrost-ad350 | | `1-provision-status-check` | |
 
### What was built
 
<!-- Fill in after completing Step 1. What did you provision, what did you run, what came back. -->
 
### Time spent
 
<!-- Total hours this week -->
 
### Notes
 
<!-- Anything worth remembering: setup quirks, Supabase behavior, decisions made -->
 
### Devlog excerpt
 
<!-- Write 2–4 sentences here summarizing the week in your own voice. This gets copied to DEVLOG.md and the portfolio site. -->
 
---
 
## Week 2 — Data Types and Schema Design
 
**AD350 focus:** Mapping real-world data to PostgreSQL types; justifying type choices.
**FirstFrost work:** Issues #2, #3
**Milestone:** 1 — Schema Foundation
 
### Issues and PRs
 
| Issue | PR | Branch | Merged |
|-------|----|--------|--------|
| #2 Deploy ENUMs | | `schema/2-enums` | |
| #3 Deploy core tables | | `schema/3-tables` | |
 
### What was built
 
<!-- Fill in after completing Steps 2–3. ENUMs defined, tables deployed, type choices made. -->
 
### Type decisions made this week
 
| Column | Type chosen | Why |
|--------|-------------|-----|
| Primary keys | UUID | |
| Sensor values | NUMERIC | |
| Timestamps | TIMESTAMPTZ | |
| Planted date | DATE | |
| Metric/status fields | ENUM | |
 
### Time spent
 
### Notes
 
### Devlog excerpt
 
---
 
## Week 3 — DDL Operations and Schema Evolution
 
**AD350 focus:** CREATE, ALTER, TRUNCATE vs DROP; temporary tables; big data threshold.
**FirstFrost work:** Issues #4, #5
**Milestone:** 1 — Schema Foundation
 
### Issues and PRs
 
| Issue | PR | Branch | Merged |
|-------|----|--------|--------|
| #4 Schema evolution demo | | `schema/4-evolution-demo` | |
| #5 Seed test data | | `5-seed-test-data` | |
 
### What was built
 
<!-- Fill in after completing Steps 4–5. DDL demo, scratch table, baseline seed data. -->
 
### DDL demo results
 
| Operation | Table | Result |
|-----------|-------|--------|
| ALTER TABLE | | |
| TRUNCATE | scratch | Structure intact, data gone |
| DROP | scratch | Table removed |
 
### Seed row counts
 
| Table | Rows inserted |
|-------|--------------|
| profiles | |
| spaces | |
| plants | |
| data_logs | |
| tasks | |
 
### Time spent
 
### Notes
 
### Devlog excerpt
 
---
 
## Week 4 — Foreign Keys and Referential Integrity
 
**AD350 focus:** FK constraints, ON DELETE behavior, orphaned records, schema-on-write vs schema-on-read.
**FirstFrost work:** Issues #6, #7, #8, #9
**Milestone:** 2 — Integrity and Security
 
### Issues and PRs
 
| Issue | PR | Branch | Merged |
|-------|----|--------|--------|
| #6 FK integrity tests | | `6-referential-integrity-tests` | |
| #7 Deploy triggers | | `schema/7-triggers` | |
| #8 Enable RLS and policies | | `schema/8-rls-policies` | |
| #9 Schema verification | | `9-schema-verification` | |
 
### What was built
 
<!-- Fill in after completing Steps 6–9. FK tests, triggers, RLS, verification. -->
 
### Integrity test results
 
| Test | Expected error | Actual result |
|------|---------------|---------------|
| Illegal insert (bad plant_id) | FK violation | |
| CASCADE delete (space) | Child plants removed | |
| SET NULL delete (plant) | Task survives, plant_id NULL | |
 
### Schema verification
 
| Check | Expected | Actual |
|-------|----------|--------|
| Tables | 5 | |
| Foreign keys | 8 | |
| Triggers | 3 | |
 
### Milestone 2 closed?
 
- [ ] All four issues merged
- [ ] Schema verification passed
- [ ] data_logs confirmed append-only
### Time spent
 
### Notes
 
### Devlog excerpt
 
---
 
## Week 5 — Performance Tuning and Indexing
 
**AD350 focus:** EXPLAIN ANALYZE, Seq Scan vs Index Scan, B-Tree indexes, performance measurement.
**FirstFrost work:** Issues #10, #11
**Milestone:** 3 — Performance and JSONB
 
### Issues and PRs
 
| Issue | PR | Branch | Merged |
|-------|----|--------|--------|
| #10 Seed 100K data_logs | | `10-seed-performance-data` | |
| #11 EXPLAIN ANALYZE + indexes | | `perf/11-indexing` | |
 
### What was built
 
<!-- Fill in after completing Steps 10–11. Seed run, baseline scan, index deployment, re-test. -->
 
### Performance results
 
| Metric | Before | After |
|--------|--------|-------|
| Scan type | Seq Scan | Index Scan |
| Execution time | ms | ms |
| Reduction | | % |
| Speedup | | x |
 
### Companion to StreamFlix (Week 5)
 
<!-- Note how this result compares to the StreamFlix 99.1% / ~111x result on 1M rows. -->
 
### Time spent
 
### Notes
 
### Devlog excerpt
 
---
 
## Week 6 — JSONB and Semi-Structured Data
 
**AD350 focus:** JSONB columns, arrow operators, @> containment, GIN indexing, schema flexibility.
**FirstFrost work:** Issue #12
**Milestone:** 3 — Performance and JSONB
 
### Issues and PRs
 
| Issue | PR | Branch | Merged |
|-------|----|--------|--------|
| #12 JSONB metadata + GIN index | | `schema/12-jsonb-metadata` | |
 
### What was built
 
<!-- Fill in after completing Step 12. JSONB column added, two plants updated with different structures, queries run. -->
 
### Jagged data structures
 
**Hydro plant metadata:**
```json
 
```
 
**Outdoor plant metadata:**
```json
 
```
 
### Query results
 
| Query | Operator | Result |
|-------|----------|--------|
| Extract field as text | ->> | |
| Containment check | @> | |
 
### Milestone 3 closed?
 
- [ ] Issues #10, #11, #12 all merged
- [ ] EXPLAIN ANALYZE before/after documented
- [ ] GIN index verified in pg_indexes
### Time spent
 
### Notes
 
### Devlog excerpt
 
---
 
## Week 7 — Catalog Filtering
 
**AD350 focus:** BETWEEN, ILIKE, IS NULL vs = NULL, three-valued logic.
**FirstFrost work:** Issue #13 (filtering portion)
**Milestone:** 4 — Queries and API
 
### Issues and PRs
 
| Issue | PR | Branch | Merged |
|-------|----|--------|--------|
| #13 Filtering + JOINs | | `analytics/13-filtering-joins` | |
 
### What was built
 
<!-- Fill in after completing the filtering queries in Step 13. ILIKE search and IS NULL audit. -->
 
### Query results
 
| Query | Operator | Rows returned |
|-------|----------|---------------|
| Case-insensitive plant search | ILIKE | |
| Plants never logged | IS NULL | |
 
### Time spent
 
### Notes
 
### Devlog excerpt
 
---
 
## Week 8 — JOIN Queries and API Testing
 
**AD350 focus:** INNER JOIN, LEFT JOIN, FULL OUTER JOIN; orphaned records; API layer.
**FirstFrost work:** Issues #13 (joins portion), #14, #15, #16
**Milestone:** 4 — Queries and API
 
### Issues and PRs
 
| Issue | PR | Branch | Merged |
|-------|----|--------|--------|
| #13 Filtering + JOINs | | `analytics/13-filtering-joins` | |
| #14 Postman auth setup | | `api/14-postman-setup` | |
| #15 Postman CRUD suite | | `api/15-postman-crud` | |
| #16 RLS cross-user verification | | `16-rls-cross-user-test` | |
 
### What was built
 
<!-- Fill in after completing Steps 13–16. JOIN queries, Postman collection, RLS tests. -->
 
### JOIN results
 
| JOIN type | Query purpose | Rows returned | Notes |
|-----------|--------------|---------------|-------|
| INNER JOIN | Active readings feed | | |
| LEFT JOIN | Plants never logged | | |
| FULL OUTER JOIN | Orphaned task audit | | |
 
### The orphan
 
<!-- Describe the SET NULL orphan: which plant was deleted, which task survived, what the FULL OUTER JOIN revealed. This is the FirstFrost answer to StreamFlix's manufactured NULL — the schema design itself produced this. -->
 
### Postman collection results
 
| Table | POST | GET | PATCH | DELETE |
|-------|------|-----|-------|--------|
| profiles | | | | n/a |
| spaces | | | | |
| plants | | | | |
| data_logs | | n/a | blocked | n/a |
| tasks | | | | |
 
### RLS cross-user test results
 
| Test | Expected | Actual | Pass |
|------|----------|--------|------|
| GET user 1 spaces as user 2 | 200 + [] | | |
| GET user 1 plants as user 2 | 200 + [] | | |
| PATCH user 1 resource as user 2 | 200 + 0 rows | | |
 
### Milestone 4 closed?
 
- [ ] Issues #13, #14, #15, #16 all merged
- [ ] All JOIN queries returning expected rows
- [ ] Postman collection runs clean
- [ ] RLS cross-user tests passing
### Time spent
 
### Devlog excerpt
 
---
 
---
 
# Total Time Log
 
| Week | Hours |
|------|-------|
| Week 1 | |
| Week 2 | |
| Week 3 | |
| Week 4 | |
| Week 5 | |
| Week 6 | |
| Week 7 | |
| Week 8 | |
| **Total** | |
 