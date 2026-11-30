# A6. Context as code: evidence

Captured 2026-11-30. Requirements: all context under git, `hex_context.config.json` at the repo root mapping the files (including the reserved `hex.md`), CI that previews on PRs and publishes on merge to the default branch, and evidence of a successful preview.

## Deliverables in git
| Item | Where |
|---|---|
| Config | `hex_context.config.json`: `guides` (`path: hex.md` plus `pattern: guides/**/*.md`), `semanticProjects` (id `01a221cc-8895-7146-9f14-bda51872f6d3`, path `semantic_models`), `evals.suites` (`evals.yaml`). Also keeps `workspaceId` and `context`, keys the Hex pages do not document. |
| Workflow | `.github/workflows/hex-context-ci.yml` (commit `0d7e9ee`) and `.yamllint.yml` (commit `5acd769`) |
| Branch / PR | `feat/hex-context-capstone`, PR #4: https://github.com/melissacozono1/hex_certification2/pull/4 |

## Workflow design
| Job | Runs on | What it does |
|---|---|---|
| `check-secrets` | PR and push | Checks `HEX_WORKSPACE_TOKEN` (prefix `hxtw_`) and `HEX_CLI_LOGIN_TOKEN` (`hxtp_`) exist with the right prefix |
| `lint` | PR and push | `yamllint --strict -c .yamllint.yml .`, JSON lint, SQL lint only if `.sql` files exist |
| `validate-and-preview` | PR only | `hex-inc/action-context-toolkit@v2.3.0` creates the context preview and comments on the PR, then runs `evals.yaml` against the preview (`continue-on-error`) |
| `publish-context` | Push to `main` only | The same action publishes the context to the workspace |

Path filters: `hex.md`, `guides/**`, `semantic_models/**`, `hex_context.config.json`, `evals.yaml`, `.yamllint.yml`, `.github/workflows/**`, `**/*.sql`.

## Evidence of a successful preview
CI run https://github.com/melissacozono1/hex_certification2/actions/runs/46466277440 on commit `5acd769`, `pull_request` event, conclusion **success**:

| Job | Result |
|---|---|
| Check Hex secrets | success |
| Lint (YAML, JSON, SQL) | success (yamllint, JSON lint, SQL lint step) |
| Validate, Preview & Test Context (PR) | success: checkout, **Create Context Preview**, **Run Evals Suite Against Preview** |
| Publish Context to Production (Merge) | skipped, as designed for a PR |

The action's own bot comment on PR #4 (read through the GitHub API):
- Status: "Success. Test changes or run evals in Hex", with a link to the preview.
- Preview ID `01a22d5c-a00d-71e0-a206-90241098477b`.
- Semantic Projects: `test-hexpert-melissa` OK.
- Eval Suites: `hexpert-capstone-v2` Modified.

Preview link: https://app.hex.tech/epam/context-studio/workbench?preview=ask-preview&previewId=01a22d5c-a00d-71e0-a206-90241098477b&createdAt=1796057374735

Earlier previews created by hand with `hex context preview` (not by CI): `01a22d2e-9929-72d0-858f-86b3a8cc528d` (guides, published), `01a22d3e-f440-762c-b2b5-8a522cefa3b0` (semantic fixes, published).

## Evals run by CI against the preview
`hex eval list --suite-id hexpert-capstone-v2` shows one run per CI attempt, all `createdFromPreview: true`, all `COMPLETED`, 13 cases, model Opus 5.5 at effort `low` (workspace default):

| Run id | Time (UTC) | Pass / fail | Credits |
|---|---|---|---|
| `01a22d56-b41c-7232-ac86-f769080026e1` | 16:43 | 10 / 3 | 14.4 |
| `01a22d57-c675-70ab-a254-30f6a7baa406` | 16:44 | 10 / 3 | 14.3 |
| `01a22d59-7f4d-74cb-90ad-5a81fc9e8135` | 16:46 | 11 / 2 | 14.4 |
| `01a22d5c-b7f9-7148-8bdb-4bb63ab0f56a` | 16:49 | 11 / 2 | 14.3 |

Latest run (`01a22d5c-...`, preview `01a22d5c-a00d-...`): pass 85%, 6.1 minutes, measures `objective-met` 100%, `correct-method` 87%, `answer-grounded` 87%. Failing cases: `hillclimb-pipeline-by-owner-customers` (1 of 5 attempts pass, expected for a hill-climbing case) and `baseline-stage-flags` (0 of 3). Earlier runs at 09:00 to 11:00 UTC belong to a previous 20-case version of the suite and are not part of this PR.

## Evidence of publish on merge
Checked 2026-11-30 through the GitHub API and the Hex CLI.

| Item | Value |
|---|---|
| Merged PR | #5, "Feat/hex context capstone", merged 17:27:08 UTC, head `c4aecba`. PR #4 was closed without merging. |
| Main commit | `5084468` "Merge pull request #5 from melissacozono1/feat/hex-context-capstone" |
| CI run on `main` | https://github.com/melissacozono1/hex_certification2/actions/runs/46473474911, event `push`, **success**, 27 seconds |
| Jobs | Lint success, Check Hex secrets success, **Publish Context to Production (Merge) success** (steps: checkout, "Publish Context to Workspace"), Validate, Preview & Test Context (PR) skipped, as designed |
| Effect in Hex | `hex eval suite get hexpert-capstone-v2`: status ACTIVE, **version 5**, updated 17:27:34 UTC, `external_source` = repo `hex_certification2`, branch `main`, commit `5084468f7ed2b7d97a7704fe64645847b24cc4d4`, path `evals.yaml` |
| Published suite content | 13 cases, including `baseline-arr-by-stage-one-per-customer` (11 baseline, 2 hill-climbing) |

The published suite now comes from this repo. The earlier suites `hexpert-capstone-baseline-v1` and `-v2` still point to the old repo `hex_certification`. They are separate suite ids and were not changed.

A6 now has all three parts: config in git, a successful preview on a PR, and a successful publish on merge to the default branch.

## Still to do for the submission
1. **Screenshots:** the PR comment with the preview link, the preview in Context Studio, and the green "Publish Context to Production (Merge)" job in the run above.
2. **Logs:** the GitHub logs need admin rights and the local `gh` token is invalid, so the log text of the preview and publish steps was not read. The evidence comes from job and step conclusions, the PR comment and the Hex API.
3. **Local clone:** `main` has moved (`5084468`). Run `git checkout main && git pull` before starting new work, or branch from `origin/main`.

## Risks and notes
- **Cost.** Each CI attempt runs the whole suite, about 14 credits. Four attempts cost about 57 credits. Every push to the PR branch repeats it. Consider limiting the eval step to `evals.yaml`, `guides/**` and `semantic_models/**` changes, or to a manual trigger, before more pushes.
- **`baseline-stage-flags` fails 0 of 3** at very low cost (0.32 credits), which suggests the agent answered quickly without the expected content. Review the rubric `nurture-answer` before A8. It is a candidate for the "badly designed case" bonus.
- **Token roles.** The action authenticates with `HEX_WORKSPACE_TOKEN`, the eval step with `HEX_CLI_LOGIN_TOKEN` and `hex auth login --update`. That worked in the latest run.
- **Undocumented config keys.** `workspaceId` and `context` stay in `hex_context.config.json`. The preview accepted them, so they are harmless so far.
