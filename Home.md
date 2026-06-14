# FirstFrost MVP

Week-by-week tracking of issues, pull requests, branches, and notes for the MVP of garden-tracking app FirstFrost hosted at [givecoffee/firstfrostmvp](https://github.com/givecoffee/firstfrostmvp). 

For expanded week-by-week journey updates, see the included Devlog page for each section. 

## Topics

- **Focus** - the main thing the week was about, in one line
- **Devlog link** - goes to an expanded, more comprehensive breakdown of that week's phase in development
- **GitHub Issues** - every issue opened or worked on that week
- **Pull Requests** - every PR opened, merged, or reviewed
- **Branches** - branches created for the week's work
- **Notes** - anything worth remembering (decisions made, things that broke, what carried over to the next week)
- **Devlog link** - goes to an expanded, more comprehensive breakdown of that week's phase in development
- **Demos** - Walkthroughs of changes and demonstrations of features

Links go to GitHub directly. If a link 404s, the branch was probably deleted after merge.

---

## Week 1 - Breaking Ground 

**Focus:** Stand up the Postgres instance on Supabase and confirm the local dev environment matches the assignment requirements. What FirstFrost is and why it's being built. Setting up the repo, the project brief, and the DEVLOG before a single line of SQL gets written.

**Week 1 Devlog:** https://github.com/givecoffee/firstfrostmvp/wiki/Week-01-%E2%80%90-Devlog

**GitHub Issues**
- https://github.com/givecoffee/firstfrostmvp/issues/1
- https://github.com/givecoffee/firstfrostmvp/issues/2
- https://github.com/givecoffee/firstfrostmvp/issues/3

**Pull Requests**
- https://github.com/givecoffee/firstfrostmvp/pull/17
- https://github.com/givecoffee/firstfrostmvp/pull/18
- https://github.com/givecoffee/firstfrostmvp/pull/19

**Branches**
- https://github.com/givecoffee/firstfrostmvp/tree/1-provision-status-check
- https://github.com/givecoffee/firstfrostmvp/tree/schema%2F2-enums
- https://github.com/givecoffee/firstfrostmvp/tree/schema%2F3-tables

**Notes**
- Provisioned the Supabase Postgres instance and confirmed connection from local tooling.
- Locked in version check workflow so later weeks don't drift on Postgres or psql versions.

Time Spent:
2 Hours

---

## Week 2 - First Seeds

**Focus:** Defining the shape of the data - ENUMs, tables, constraints, and the decisions behind them. The schema is the foundation everything else depends on.

**Week 2 Devlog:** https://github.com/givecoffee/firstfrostmvp/wiki/Week-02-%E2%80%90-Devlog

**GitHub Issues**

- https://github.com/givecoffee/firstfrostmvp/issues/4
- https://github.com/givecoffee/firstfrostmvp/issues/5

**Pull Requests**

- https://github.com/givecoffee/firstfrostmvp/pull/20
- https://github.com/givecoffee/firstfrostmvp/pull/21
- https://github.com/givecoffee/firstfrostmvp/pull/22 
  

**Branches**

- https://github.com/givecoffee/firstfrostmvp/tree/schema%2F4-evolution-demo
- https://github.com/givecoffee/firstfrostmvp/tree/5-seed-test-data


**Notes**

- TRUNCATE cleared the data, DROP removed the table entirely.
- The error code 42P01 is PostgreSQL saying there is a missing relation. 

Time Spent: 3 hours

---

## Week 3 - Taking Root

**Focus:** Foreign keys, triggers, and the logic that lives in the database instead of the app. This is where the system starts enforcing rules on its own.

**Week 3 Devlog:** https://github.com/givecoffee/firstfrostmvp/wiki/Week-03-%E2%80%90-Devlog


**GitHub Issues**

- https://github.com/givecoffee/firstfrostmvp/issues/6
- https://github.com/givecoffee/firstfrostmvp/issues/7

**Pull Requests**

- https://github.com/givecoffee/firstfrostmvp/pull/23

**Branches**

- https://github.com/givecoffee/firstfrostmvp/tree/6-referential-integrity-tests
- https://github.com/givecoffee/firstfrostmvp/tree/schema%2F7-triggers 

**Notes**

- All six verified in information_schema.triggers, four updated_at triggers, one on_auth_user_created, and one set_task_completed_at

Time Spent: 2 hours

--- 


## Week 4 - Building the Fence

**Focus:** Row-level security - the most important work in the project. Every user owns their own rows, and the database enforces it, not the client.

**Week 4 Devlog:** https://github.com/givecoffee/firstfrostmvp/wiki/Week-04-%E2%80%90-Devlog


**GitHub Issues**

- https://github.com/givecoffee/firstfrostmvp/issues/8
- https://github.com/givecoffee/firstfrostmvp/issues/9


**Pull Requests**

- https://github.com/givecoffee/firstfrostmvp/pull/25
- https://github.com/givecoffee/firstfrostmvp/pull/26

**Branches**


- https://github.com/givecoffee/firstfrostmvp/tree/schema%2F8-rls-policies 
- https://github.com/givecoffee/firstfrostmvp/tree/9-schema-verification 

**Notes**

- RLS enabled on all five tables with 15 policies. 
- rowsecurity = true confirms the policies are enforced on every request.

Time Spent: 2 hours

--- 


## Week 5 - Thinning the Rows

**Focus:** Indexes and query planning. Making sure the database finds data efficiently instead of scanning everything every time.

**Week 5 Devlog:** https://github.com/givecoffee/firstfrostmvp/wiki/Week-05-%E2%80%90-Devlog


**GitHub Issues**

- https://github.com/givecoffee/firstfrostmvp/issues/10
- https://github.com/givecoffee/firstfrostmvp/issues/11

**Pull Requests**

- https://github.com/givecoffee/firstfrostmvp/pull/27
- https://github.com/givecoffee/firstfrostmvp/pull/28

**Branches**

- https://github.com/givecoffee/firstfrostmvp/tree/10-seed-performance-data
- https://github.com/givecoffee/firstfrostmvp/tree/perf%2F11-indexing

**Notes**

- `metric_type` only has four distinct values — lower cardinality means the index is less selective.
-  not as dramatic as a 1m row change, but 74.6% faster 

Time Spent: 2 hours

--- 

## Week 6 - Reading the Weather

**Focus:** JSONB and flexible metadata - how to store information that doesn't fit neatly into fixed columns, and why that matters for future integrations.

**Week 6 Devlog:** https://github.com/givecoffee/firstfrostmvp/wiki/Week-06-%E2%80%90-Devlog


**GitHub Issues**

- https://github.com/givecoffee/firstfrostmvp/issues/12

**Pull Requests**

- https://github.com/givecoffee/firstfrostmvp/pull/29

**Branches**

- https://github.com/givecoffee/firstfrostmvp/tree/schema%2F12-jsonb-metadata

**Notes**

- JSONB let two plants store completely different metadata in one column. nutrient and reservoir specs for the hydro plant, soil amendments and sun exposure for the outdoor plant.
- GIN index deployed on `metadata`; both `->>` extraction and `@>` containment queries returned correct results.

Time Spent: 1 hour

--- 

## Week 7 - Cross-Pollination

**Focus:** JOINs and filtering - writing queries that pull related data across tables and return exactly what's needed, nothing more.

**Week 7 Devlog:** https://github.com/givecoffee/firstfrostmvp/wiki/Week-07-%E2%80%90-Devlog

**GitHub Issues**

- https://github.com/givecoffee/firstfrostmvp/issues/13

**Pull Requests**

- https://github.com/givecoffee/firstfrostmvp/pull/30

**Branches**

- https://github.com/givecoffee/firstfrostmvp/tree/analytics%2F13-filtering-joins

**Notes**

- All three JOIN types confirmed working - INNER JOIN returned only plants with logs, FULL OUTER JOIN surfaced the orphaned "Check pH levels" task with `plant_id` NULL. 
- The SET NULL behavior from Issue #6 paid off here as a legitimate data integrity story rather than a manufactured demo.

Time Spent: 2 hours

--- 

## Week 8 - First Harvest

**Focus:** Building the Postman suite and testing every endpoint. This is where the schema gets proven, not assumed.

**Week 8 Devlog:** https://github.com/givecoffee/firstfrostmvp/wiki/Week-08-%E2%80%90-Devlog

**GitHub Issues**

- https://github.com/givecoffee/firstfrostmvp/issues/14
- https://github.com/givecoffee/firstfrostmvp/issues/15

**Pull Requests**

- https://github.com/givecoffee/firstfrostmvp/pull/31

**Branches**

- https://github.com/givecoffee/firstfrostmvp/tree/api%2F14-postman-setup

**Notes**

- Postman environment configured and auth request returning 200. 
- Email rate limiting on Supabase free tier required inserting users directly via SQL and setting passwords with `crypt()` 

Time Spent: 2 hours

--- 

## Week 9 - Checking the Fences

**Focus:** Adversarial RLS verification and aggregation queries. Trying to break the security controls with a second account, then confirming they held.

**Week 9 Devlog:** https://github.com/givecoffee/firstfrostmvp/wiki/Week-09-%E2%80%90-Devlog


**GitHub Issues**

- https://github.com/givecoffee/firstfrostmvp/issues/16


**Pull Requests**

- https://github.com/givecoffee/firstfrostmvp/pull/32
- https://github.com/givecoffee/firstfrostmvp/pull/37


**Branches**

- https://github.com/givecoffee/firstfrostmvp/tree/api%2F15-postman-crud
- https://github.com/givecoffee/firstfrostmvp/tree/16-rls-cross-user-test


**Notes**

- All 14 CRUD requests verified across five tables - triggers firing on every PATCH
- `completed_at` set automatically on task completion
- the data_logs append-only policy confirmed returning 200 with an empty array on PATCH

Time Spent: 6 hours

--- 

## Week 10 - Reflection

**Focus:** Looking back at the full "season" or developmental cycle - what worked, what surprised, and what this project is worth explaining to someone hiring.

**Week 10 Devlog:** 


**GitHub Issues**


**Pull Requests**


**Branches**


**Notes**

Time Spent:

--- 


## Conventions

**Issue titles** follow the format used in Week 1: a verb-led description that maps cleanly onto a branch name. Example: _Provision Supabase PostgreSQL instance_ → branch `1-provision-supabase-postgresql-instance`.

**Branch naming** uses one of two patterns depending on the work:
- `<issue-number>-<short-description>` for issue-driven work (e.g., `1-provision-supabase-postgresql-instance`)
- `<type>/<week>-<short-description>` for setup or recurring work (e.g., `setup/week1-version-check`, `feature/jsonb-movie-details`)

**Pull requests** reference the issue they close with `Closes #N` in the description so the issue auto-closes on merge.

**Wiki updates** happen at the end of each week as part of the dev update. If a week's section is still showing placeholder text, that week hasn't been wrapped up yet.