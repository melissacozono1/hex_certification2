# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Model Governance
- Always plan with Opus 5.5 and execute your approval plan with Sonnet.

## Main Objective
- I'm Solution Data Architect, I'm sudiyng for Hexpert certification. These solution is to support me on my studies. 
Our test will be based on its implementation:
Scenario
You are configuring a Hex trial workspace for a B2B SaaS client rolling Threads out to roughly 200 non-technical Explorers across marketing, sales, and customer success. Every candidate works against the same data, so every answer is checkable against a known ground truth. The environment:
●	The demo data connection that ships with every Hex trial workspace: database B2B_DEMO_DATA, schema PROD, four tables. The connection is read-only and its settings cannot be changed.
●	DIM_ACCOUNTS (20,000 rows) — one row per account: segment, industry, employee count, score, status, AE owner and SDR owner.
●	DIM_CAMPAIGN_MEMBERS (275,685 rows) — one row per campaign membership: campaign, type, source, persona, MQL qualification date, cohort month and quarter.
●	DIM_CUSTOMERS (1,368 rows) — one row per customer account: land, expansion and renewal dates, TOTAL_ARR, city, country, region.
●	DIM_OPPORTUNITIES (4,000 rows) — one row per opportunity: stage, forecast category, loss reason, created and closed dates, six funnel booleans, ARR.
●	A Hex-native semantic project, demo_hex_b2b, already exists in the workspace, and PROD also contains B2B_SEMANTIC_VIEW.
●	Four business domains asking questions today: revenue and ARR, retention and expansion, marketing and campaign attribution, and sales pipeline.
Known data traps, every one of which has already produced a wrong answer in testing:
●	DIM_CUSTOMERS joined to DIM_OPPORTUNITIES on ACCOUNT_ID fans out: an account can hold several opportunities, so a 1,368-row customer list returns 1,615 rows and every ARR total is inflated. The sample project that ships in the workspace contains exactly this join.
●	ARR is defined in two places, DIM_CUSTOMERS.TOTAL_ARR and DIM_OPPORTUNITIES.ARR, and they answer different questions. Neither is marked canonical.
●	There are 20,000 accounts and 1,368 customers. The question how many customers do we have has a fifteen-fold wrong answer readily available.
●	CLOSED_MONTH and CLOSED_QUARTER are bare integers carrying no year, so any multi-year aggregation silently collapses across years.
●	Pipeline stage exists three ways — STAGE_NAME, STAGE_NUMERIC and FORECAST_CATEGORY — and six overlapping boolean flags (IS_CLOSED, IS_WON, IS_UP_FUNNEL, IS_DOWN_FUNNEL, IS_NURTURE, IS_PASSED_TO_SELF_SERVE) are undocumented.
Tasks
A1. Connection curation (5 pts). Configure the data connection so the agent's default discovery context would contain only what Explorers should reach. The demo connection is read-only, so this task is answered in writing rather than performed. Describe the configuration you would apply to a real client warehouse: which schemas you would sync and which you would filter out, where you would reach for schema filtering versus include/exclude for AI versus object-level exclusion, and how those three differ. State how you would verify that a restricted schema is unreachable through every surface, including Slack and MCP, and why connection permissions must be checked alongside exclusion rather than instead of it.
A2. Workspace context (6 pts). Author hex.md with the four required sections (Business Context; Data Conventions and Structure; Recurring Mistakes; Analysis Preferences), under 300 lines and 800 words, in direct enforceable language. It must contain only rules that are genuinely universal. At least two of the five data traps above belong here and at least two belong in guides — your submission must place each one correctly and defend the split in your write-up.
A3. Guide library (8 pts). Author a minimum of four guides, one per business domain, each with valid frontmatter and each at or near the ~150-line / 350-word target. Descriptions must use the literal vocabulary the client's users type. Each guide must name canonical metrics with formula and source table, document join keys and grain, and state at least one anti-pattern with its reasoning. The revenue guide must handle the two competing ARR definitions; the pipeline guide must handle the fan-out join.
A4. Endorsements and Endorsed Mode (4 pts). Endorse the canonical assets. Configure Endorsed Mode appropriately for the Explorer population and state, with justification, whether you left Admin enforcement of Explorer Endorsed Mode on or off.
A5. Semantic model decision (3 pts). Inspect the semantic project that already ships in the workspace and assess it against the four domains. Identify at least one gap or error in it — whether it establishes which ARR column is canonical, for instance, or whether it prevents the fan-out join — and either extend it to close that gap or defend it as adequate, with reasoning either way.
A6. Context as code (5 pts). Put all context under git. Author hex_context.config.json at the repo root mapping your files, including the reserved hex.md path. Configure CI to preview on PRs and publish on merge to the default branch. Submit the config, the workflow file, and evidence of a successful preview.
A7. Baseline eval suite (10 pts). Author evals.yaml with a minimum of 10 cases spanning all four domains. Requirements:
●	An explicit suite id.
●	All three rubric types used at least once, each in a situation where it is the correct choice.
●	At least one case using numeric_value with SQL ground truth.
●	At least one case with threadOptions: { endorsedMode: true }, proving the Explorer experience passes.
●	At least one warnOnly rubric, with a written rationale for why it is diagnostic rather than gating.
●	At least one case per data trap in the scenario, with a criterion that names both the expected source and the trap.
●	A defensible number of  attempts per case, explained in your write-up.
●	Baseline and hill-climbing cases clearly separated, with at least two hill-climbing cases.
●	No customer names, sensitive values, or verbatim thread content.
A8. Preview, run, compare, publish (6 pts). Establish a baseline run against published context. Then make a deliberate, non-trivial context change, create a Context Preview, run the same suite with --preview-id, and compare the two runs side by side in Context Studio. Submit both run IDs and a short interpretation of the delta — including whether you would publish, and why. A submission where the preview run shows no change from baseline scores zero on this task; you must produce a measurable delta and explain it.
A9. Model comparison sweep (3 pts). Run the same suite at two model/effort configurations. Report pass rate, credit usage, and run time for each, and give a one-paragraph recommendation for this client's default posture.
Bonus consideration (no additional points, but assessed within A8): identify at least one case in your own suite that you believe is badly designed, explain why, and show the corrected version.
Deliverables
1.	Link to the Hex workspace with all configuration applied.
2.	Git repository containing hex.md, all guides, hex_context.config.json, evals.yaml, and the CI workflow file.
3.	Suite run IDs for the baseline run, the preview run, and both model sweep runs.
4.	A write-up of at most 1,200 words covering: the workspace-context-versus-guide split and its rationale, the semantic model recommendation, the attempts rationale, the baseline-versus-preview delta interpretation, and the model sweep recommendation.


## What this repo is

A Hex "context-as-code" workspace (Hex Certification capstone), not an application. It holds the context Hex Threads uses to answer self-service analytics questions for a B2B SaaS org (Marketing, Sales, Customer Success), plus an eval suite that regression-tests that context. There is no build, lint, or unit-test tooling. Content is in English; some CI workflow comments are in Portuguese.

## Layout and how the pieces fit

- `hex_context.config.json` is the manifest: it uses the documented keys: `guides` (`path: hex.md` plus `pattern: guides/**/*.md`) and `evals.suites` (`evals.yaml`). `semantic_models/` is empty (kept by `.gitkeep`), so there is no `semanticProjects` entry yet. Add one with the project UUID when a model exists. Moving or renaming any of these requires updating the manifest and the CI `paths:` filters.
- `hex.md` is the workspace-level context: business context, schema conventions (use the `prod` schema, `dim_*`/`fct_*` tables), and global errors to avoid.
- `guides/*.md` are topic guides, one per domain (revenue-ARR, pipeline-funnel, retention-expansion, marketing-attribution). Each starts with YAML frontmatter (`name`, `description`). The `description` is a trigger: it lists the keywords that make Hex load the guide, so keep it keyword-rich when editing. The body follows a fixed structure: canonical metrics, table grains and join patterns, sources and filters, anti-patterns, and example queries.
- `evals.yaml` is the regression suite (`hexpert-capstone-v2`), split into `baseline-*` cases that gate publishing and `hillclimb-*` cases that measure improvement. Each case has a `prompt`, `attempts`, and `rubrics`. Rubric types in use are `numeric_value` (a SQL ground truth with `dataConnectionId`, or a literal target), `judge_thread` (checks how the agent got there, such as which table it queried), and `judge_final_answer`. Cases are written to catch specific "data traps" documented in the guides, so a new guide rule should get a matching eval case.

## Validation reference for semantic models

`docs/hex-semantic-yaml-spec.md` is the reference for the Hex semantic model YAML format. When creating or editing any file in `semantic_models/`, validate it against that spec before committing:

- Resource `type` is `model` or `view`. Every `id` is unique across the project, lowercase, 2 to 128 characters, and not reserved.
- A model has exactly one of `base_sql_table` or `base_sql_query`, and at least one dimension with `unique: true`.
- A measure has exactly one of `func`, `func_sql`, or `func_calc`. Every relation has `join_sql` and a `type` of `many_to_one`, `one_to_many`, or `one_to_one`.
- Fields marked "(inferred)" in the spec are not confirmed by Hex. Check the source page linked at the top of the spec before relying on them.

## Rules that span files (keep them consistent)

The business rules are duplicated across `hex.md`, the guides, and the eval rubrics. Changing one usually means changing the others.

- Count active customers from `PROD.DIM_CUSTOMERS` (1,368 rows, PK `ACCOUNT_ID`), never `DIM_ACCOUNTS` (20,000 unfiltered rows). The eval hardcodes 1368.
- Active customer ARR is `SUM(TOTAL_ARR)` on `DIM_CUSTOMERS`. Pipeline ARR is `SUM(ARR)` on `DIM_OPPORTUNITIES`. The two must not be mixed.
- Never join `DIM_CUSTOMERS` to `DIM_OPPORTUNITIES` on `ACCOUNT_ID` before aggregating (it fans out 1,368 rows to 1,615). Pre-aggregate opportunities in a CTE first.
- Win rate uses `IS_WON` over `IS_CLOSED = true`. Open pipeline uses `IS_CLOSED = false`.
- Quarter filters need a full date range or `date_trunc` on the date column, never `CLOSED_QUARTER = 3` alone.
- MQL volume is `COUNT(*)` of `DIM_CAMPAIGN_MEMBERS` rows where `mql_qualification_date IS NOT NULL`. Use `COUNT(DISTINCT ACCOUNT_ID)` only for account-level questions, and state the unit.
- Column names in guides and evals were verified against the live `PROD` schema on 2026-11-28 (Snowflake `b2b_demo_data`). Real names that differ from the brief: `SOURCE` (lead source), `CONTACT_PERSONA`, `MQL_QUALIFICATION_DATE`, `LAST_EXPANSION_DATE`, `CAMPAIGN_MEMBER_ID`, `MQL_COHORT_MONTH` (date) and `MQL_COHORT_QUARTER` (text such as `2024-Q3`, with the year). Re-verify if the schema changes.

## CI/CD (`.github/workflows/hex-context-ci.yml`)
- Before commit a guide, yaml file from hex, check if syntax is according its spec
- Triggers only on changes to `hex.md`, `guides/**`, `semantic_models/**`, `hex_context.config.json`, or `evals.yaml` (PRs and pushes).
- On PR: `hex-inc/action-context-toolkit` builds a context preview and comments on the PR. A second step then runs `hex eval run evals.yaml --preview-id <id>` and polls `hex eval get <run_id>` for up to about 20 minutes. That step is `continue-on-error: true` and it authenticates with the `HEX_CLI_LOGIN_TOKEN` secret (the API token, not the workspace token), which may still lack eval permission (403). Remove it once the token is fixed.
- On push to `main`: the same action publishes the context to the production workspace.
- The CLI shipped with the action (1.2026.11.12) reads `HEX_CLI_LOGIN_TOKEN`. Newer versions read `HEX_WORKSPACE_TOKEN`. The workflow sets both.
- The workflow uses `hex-inc/action-context-toolkit@v2` with a single job: `token` (secret `HEX_API_TOKEN`) is required, `comment_on_pr: true` needs `GITHUB_TOKEN` in env, and there is no mode input (PR means preview, push to the default branch means publish). Outputs are `preview_id` and `preview_link`.
- GitHub Action: hex-inc/action-context-toolkit automatically syncs guide files from GitHub to Hex on push or PR, and can comment on PRs with a summary and test link. Requires a HEX_API_TOKEN repo secret with the Guides read/write scope. See https://github.com/hex-inc/action-context-toolkit for more information.
To run evals locally, use the same commands against a preview (needs a workspace token): `hex eval run evals.yaml --preview-id <id> --json`, then `hex eval get <run_id> --json`.

## Written answers:
- A1 (connection curation) is answered in `docs/a1-connection-curation.md`, including the evidence table to fill during the exam run.
- A2 (workspace context) evidence and the hex.md-versus-guide split are in `docs/a2-workspace-context.md`.
- A3 (guide library) evidence, trap coverage and open items are in `docs/a3-guide-library.md`.
- A4 (endorsements and Governed/Endorsed mode) evidence and the enforcement decision are in `docs/a4-endorsements.md`.
- A5 (semantic model) assessment, gaps and the proposed decision are in `docs/a5-semantic-model.md`.
- A6 (context as code) evidence, CI runs, preview IDs and open items are in `docs/a6-context-as-code.md`.

## Evals Validation:
- Before committing or running `evals.yaml`, validate it against `docs/hex-evals-spec.md` (source: https://learn.hex.tech/docs/agent-management/evals). Check the E1 to E10 list at the end of that file.

## YAML Validations:
- About YAML files: Make a structural validation with : yamllint.
- Check according context and objective from YAML from hex.tech documentation, warn if something is out syntax or spec.
- References: https://learn.hex.tech/docs/connect-to-data/semantic-models/semantic-authoring/modeling-specification

## Guides Validations:
- `docs/hex-guides-validation-spec.md` is the reference for writing and validating `hex.md`, `guides/*.md` and `hex_context.config.json`. Read it before creating or editing any of them, and check the file against its rule IDs (W = hex.md, G = guides, C = sync config, P = pipeline) before committing.
- Rules are tagged **[HEX]** (documented by Hex, hard rule), **[BRIEF]** (exam brief, hard rule for the exam) or **[REPO]** (house style). Do not present BRIEF or REPO rules as Hex rules.
- Guide frontmatter must start on line 1 with `---` and have `name` and `description`. The `description` uses the literal words users type.
- Run the validation commands in section 6 of the spec (`wc -lw hex.md guides/*.md`, frontmatter check, `hex context preview --json`).
- Section 5 of the spec lists known open findings against this repo (for example the config shape and whether `hex.md` syncs). Re-check them after changing the config.

## Deliverables
1.	Link to the Hex workspace with all configuration applied.
2.	Git repository containing hex.md, all guides, hex_context.config.json, evals.yaml, and the CI workflow file.
3.	Suite run IDs for the baseline run, the preview run, and both model sweep runs.
4.	A write-up of at most 1,200 words covering: the workspace-context-versus-guide split and its rationale, the semantic model recommendation, the attempts rationale, the baseline-versus-preview delta interpretation, and the model sweep recommendation.




