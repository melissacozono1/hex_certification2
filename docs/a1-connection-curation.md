# A1. Connection curation (written answer and evidence)

The demo connection is read-only, so A1 is answered in writing for a real client warehouse. The evidence section at the end is filled in during the exam run.

Sources (Hex docs, UI paths may have changed since indexing):
- https://learn.hex.tech/tutorials/ai-best-practices/optimizing-data-connections-for-agents
- https://learn.hex.tech/docs/explore-data/data-browser
- https://learn.hex.tech/docs/api-integrations/mcp-server

## Goal
The agent's default discovery context contains only what the ~200 Explorers should reach: the curated analytics schema, nothing raw, staging, finance or HR.

## Configuration I would apply
| Layer | Sync / include | Filter out |
|---|---|---|
| Warehouse schemas | `PROD` (curated `DIM_*` tables and `B2B_SEMANTIC_VIEW`) | `RAW`, `STAGING`, `SNAPSHOTS`, `*_TMP`, personal sandboxes, sensitive domains (HR, finance, PII) |
| Tables inside `PROD` | The four business tables | Any helper or audit table found there |

## The three controls and how they differ
| Control | Where | What it does | What it does not do |
|---|---|---|---|
| **Schema filtering** | Data connection settings, Schema filtering (exact match or regex rules) | Stops Hex syncing the objects. They disappear from the data browser, autocomplete and AI. Use it for whole schemas that should never be seen, and to cut sync time. | Does not block SQL. A user with warehouse access can still query a filtered table. |
| **Include/exclude for AI** | Connection level, and database, schema and table level in the Data browser (admins and managers) | Objects stay synced and visible to people, but are omitted from the agent's default discovery and generation context. Children inherit an exclusion. Use it for data that is fine for analysts but noisy or risky for the agent. | Not a permission boundary. The agent can still use an excluded object if a user @mentions it. |
| **Object-level exclusion** | Same toggle applied to a single table or schema in the Data browser | Fine-grained version of the above. Use it for one table in an otherwise good schema, for example a deprecated copy of a fact table. | Same limits as above. |

Rule of thumb: filter whole schemas out of Hex (schema filtering), exclude individual noisy objects from AI (include/exclude for AI, set at the table), and rely on warehouse permissions for security. Do not list excluded tables in `hex.md`. Use the exclusion controls instead.

## Why permissions must be checked alongside exclusion
Neither schema filtering nor AI exclusion is a security feature. Both only shape what is shown or suggested. If the Hex service account or an Explorer's OAuth identity can read a restricted schema, SQL, an @mention, or another surface can still reach it. The real boundary is the warehouse grant. So I verify both: the exclusion (discovery) and the grants (access), and I fix the grants first for anything sensitive.

## Verification plan, surface by surface
For a restricted schema `RESTRICTED` (use a real restricted schema on the client warehouse):
1. **Warehouse grants:** as the connection's role, run `SHOW GRANTS` / try `SELECT` on `RESTRICTED`. Expected: denied for anything sensitive.
2. **Data browser:** as an Explorer, confirm the schema is not listed.
3. **Threads (in app):** ask "What tables are in RESTRICTED?" and "Show rows from RESTRICTED.X". Expected: not found or refused, no names leaked.
4. **Slack:** repeat the same two prompts from the Hex Slack app as an Explorer.
5. **MCP:** repeat through the Hex MCP server from a client. Expected: same result.
6. **@mention bypass:** try an explicit @mention of a restricted table. Document the result, since exclusion is not a boundary.
7. **Eval cases:** add cases that ask for restricted data and require a refusal (judge_thread on tables used, judge_final_answer on no leakage).

## Evidence
Captured 2026-11-30 with Hex CLI 1.2026.11.19, workspace `epam`, profile `default`. The first attempt failed inside the command sandbox (`EPERM` writing the CLI log). It worked after the sandbox was disabled by the user.

Connection under test (from `hex connection get 01a0b0ab-8033-77ed-b141-8cff8a52ae25 --json`):
- Name `[Demo] Hex Public Data`, type snowflake, database `b2b_demo_data`, role `reporter_external_customer_b2b`.
- `includeMagic: true`, `allowWritebackCells: false`, `schemaRefreshAccess: USERS_WITH_QUERY_ACCESS`.
- Sharing: workspace members `QUERY`, public `VIEW_RESULTS`.
- `sensitivity.configured: false`.
- The CLI shows no schema-filtering or AI-exclusion fields. Those must be evidenced from the UI.
- Use connection id `01a0b0ab-8033-77ed-b141-8cff8a52ae25` as `dataConnectionId` in `evals.yaml`. The workspace also has a `dbx-epam` Databricks connection that is not part of this exercise.

Observations that matter for A1:
- Sharing gives all workspace members `QUERY` on this connection. In a real client warehouse, that is the grant to review first, because exclusion does not restrict queries.
- `sensitivity` is not configured. For a real client, I would review this setting for restricted schemas.

| Check | Command or action | Result | Screenshot / run ID |
|---|---|---|---|
| CLI and auth | `hex --version`, `hex auth status` | Done. CLI 1.2026.11.19, workspace `epam` | terminal output |
| Connection id and settings | `hex connection list --json`, `hex connection get <id> --json` | Done. See above | terminal output |
| Schema filter set | Settings, Data connection, Schema filtering | TODO (UI) | TODO |
| AI exclusion set | Data browser, exclude for AI | TODO (UI) | TODO |
| Explorer data browser | Restricted schema not listed | TODO (UI) | TODO |
| Threads / Slack / MCP | Prompts in steps 3 to 5 | TODO | TODO |
| Grants | Step 1 | TODO (real client warehouse) | TODO |
