# Hex Evals Specification

Source: https://learn.hex.tech/docs/agent-management/evals (read 2026-11-30).
This is a summary of the page, not a verbatim copy. YAML examples are not reproduced; check the page when in doubt.
Use it to validate `evals.yaml` before running `hex eval run`.

## Access
- Plan: Team and Enterprise.
- Run evals: Editor, Manager or Admin. View: Explorer or higher. Publish suites and schedules: Manager or Admin.
- `governedModeAccess` test configs: Admin only.
- Evals are defined and run only from the CLI. Results can be viewed in the CLI or Context Studio.
- Each case runs a real agent thread plus an LLM judge. Both use credits, charged to the user who starts the run.

## Terms
- **Suite**: cases and rubrics in one YAML file. **Case**: one prompt plus run settings. **Rubric**: a pass/fail check. **Run**: one execution of a suite.

## Suite-level fields
| Field | Required | Notes |
|---|---|---|
| `name` | yes | Used to derive `id` when `id` is omitted. |
| `cases` | yes | Array, at least one. |
| `id` | no | Groups runs over time. Derived from `name` if omitted. Renaming a suite without an explicit `id` splits its history. |
| `modelSelection` | no | `model` and `effortLevel`. |
| `threadOptions` | no | Default for cases without their own. Place above `cases`. |
| `caseRunSelection` | no | Either `only` or `except` (non-empty array of case ids), not both. |

## Case-level fields
| Field | Required | Notes |
|---|---|---|
| `id` | yes | Unique within the suite. |
| `prompt` | yes | String. |
| `attempts` | yes | Number from 1 to 5. No default. |
| `rubrics` | yes | Array. |
| `attachments` | no | `dataConnectionId`, `tableIds`, `semanticDatasetIds`, `semanticViewIds`, `projectIds`. Missing access gives `UNAUTHORIZED`. |
| `threadOptions` | no | Replaces the suite-level object for this case. No field merging. |

## Limits
- 100 cases per suite. 1 to 5 attempts per case. 15 rubrics per case. 3 runs in progress per workspace.
- Every case needs at least one rubric that is not `warnOnly`. A case with only warn-only rubrics is rejected.
- `numeric_value` SQL `timeoutSeconds`: 1 to 120.

## Rubric types
| Type | Judge sees | Use for |
|---|---|---|
| `judge_thread` | Whole thread: messages, tool activity, final answer | Method: which table, which definition, which join. |
| `judge_final_answer` | Final answer only | Answer-level checks: wording, stated unit, caveats. |
| `numeric_value` | Number extracted from the answer | Checking a value against a literal or SQL target. |

### `judge_thread` and `judge_final_answer` fields
- `id` (required), `type` (required), `criterion` (required, a pass/fail question or statement).
- `expected` (optional string) and `expectedSql` (optional SQL target). They can be used together. The judge sees the whole SQL result, so `column` does not apply.
- `warnOnly` (default `false`), `measure` (optional).

### `numeric_value` fields
- `id`, `type`, `target` (required). `target` is a number or an SQL target.
- `tolerancePercentage` (default 1). Percent of target.
- `absoluteTolerance` (optional). A value passes if within either tolerance. For an exact match set both `absoluteTolerance: 0` and `tolerancePercentage: 0`.
- `outputFormat`: `int` or `float` (default `float`).
- `strictHeadline` (default `true`). Grades the primary result and fails if none is identifiable. `false` passes if any number in the response matches.
- `extractionGuidance` (optional string). Says which number to grade.
- `warnOnly`, `measure`.

### SQL target
- `sql` (required). Must return exactly one row.
- `dataConnectionId` (required). Get it from `hex connection list --json`.
- `timeoutSeconds` (optional, 1 to 120).
- `column` (optional, `numeric_value` only). Names the column holding the target. Without it, the query must return one row and one column. Matching is exact, then case-insensitive, so Snowflake upper-case names match.
- `SQL_TARGET_NOT_SCALAR` error: no matching column, more than one matching column, or zero or several rows.

## Warn-only rubrics
- `warnOnly: true` makes a rubric graded and reported, but it cannot fail or error its case and does not lower the suite pass rate.
- Use it for diagnostics or to trial a new rubric. Grading errors on it also do not affect the case.
- It still counts toward a measure's pass rate.

## Measures
- Optional tag on any rubric (`measure`), at most one per rubric. Rolls up pass rate across cases.
- Names are lowercase kebab-case or snake_case, start with a letter, and are scoped to a suite. Suggested: `objective-met`, `correct-method`, `answer-grounded`.
- Each tagged rubric counts equally within its case. Each case counts equally across the suite, regardless of attempts. Errored or ungraded checks are excluded.
- Renaming a measure resets its history.

## Attempts and results
- Each attempt is graded independently. With 1 attempt it must pass. With several, one failed attempt is tolerated.
- Any errored attempt makes the case Error.
- Case statuses: Pass (all rubrics pass), Fail (a rubric failed), Error (could not run or grade, such as missing resource or no credits), Cancelled, Skipped.
- The agent is non-deterministic, which is why attempts exist. More attempts cost more credits and time.

## Designing evals
- **Baseline**: questions that should pass consistently (core metric values, definitions, rules). Run before publishing and periodically against published context.
- **Hill-climbing**: harder questions the agent cannot yet answer reliably. Write the eval first, then improve guides and semantic models.
- Do not copy thread content or customer names into `evals.yaml`.

## Governed mode (thread options)
- `threadOptions: { governedMode: true }` uses the workspace's current Governed mode config, read live.
- `governedModeAccess` tests a config without changing workspace settings (Admin only). Requires all three asset types: `WAREHOUSE_DATA`, `SEMANTIC_MODEL`, `PROJECT`. Each takes an access type: `ALL`, `ENDORSED`, `STATUSES` (with non-empty `statusIds`) or `NONE`. Get status ids with `hex statuses list --json`.
- Setting `governedModeAccess` enables Governed mode. Combining it with `governedMode: false` is rejected.
- **`endorsedMode` is a deprecated alias for `governedMode`.** If both are set, `governedMode` wins.

## CLI
```bash
hex eval run <file>                                  # prints a suite run ID and a Context Studio link
hex eval run <file> --preview-id <preview_id>        # against a Context Preview
hex eval run <file> --model <name> --effort <level>  # both flags together; low|medium|high|xhigh|max
hex eval run --suite-id <eval_suite_id>              # latest published version
hex eval list [--suite-id <id>]
hex eval get <suite_run_id>
hex eval case get <case_run_id>                      # rubric verdicts, judge reasoning, thread link
hex eval cancel <run_id>
hex eval suite list
hex eval suite ids --search <string>
hex statuses list [--json]
hex context preview                                  # needs hex_context.config.json at repo root
hex context publish <preview_id>                     # "-" means the last preview of this session
```
Add `--json` to any command for machine-readable output.
Model selection order: CLI flags, then suite `modelSelection`, then the workspace default.

## Preview and compare loop
1. Edit guides or semantic models.
2. `hex context preview` returns a Preview ID.
3. `hex eval run evals.yaml --preview-id <id>`.
4. Compare against a baseline run (same suite, no `--preview-id`). In Context Studio, select several runs on the suite page to compare side by side.
5. `hex context publish <preview_id>`.

## Schedules
- Always run the latest published suite, not a local file.
- `hex eval schedule create <suite_id> --cadence <daily|weekly|monthly> --start-hour <6|8|10|12|14|16|18|20|22> --timezone <IANA name>`. Weekly needs `--day-of-week`. Monthly needs `--day-of-month`.
- Also `hex eval schedule update|delete|get|list`.

## Validation checklist for `evals.yaml`
| ID | Rule |
|---|---|
| E1 | Has `name`, and an explicit `id` (brief requires an explicit suite id). |
| E2 | Every case has `id` (unique), `prompt`, `attempts` (1 to 5) and `rubrics`. |
| E3 | Every rubric has `id` and `type`. |
| E4 | `numeric_value` uses `target` (number or `{sql, dataConnectionId}`), not `expected`. |
| E5 | Judge rubrics use `criterion`. `expected` and `expectedSql` are optional. |
| E6 | Every case has at least one rubric that is not `warnOnly`. |
| E7 | Use `governedMode`, not the deprecated `endorsedMode`. The brief still says `endorsedMode: true`. If keeping it, set it consistently and note the alias. |
| E8 | Max 100 cases, 15 rubrics per case. |
| E9 | `column` only on `numeric_value`. SQL targets return one row. |
| E10 | No customer names or verbatim thread content. |
