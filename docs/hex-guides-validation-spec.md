# Guides Validation Specification

Purpose: a checklist to validate `hex.md`, `guides/*.md` and the sync config before they are published to Hex.

Sources:
- Context Sync: https://learn.hex.tech/docs/agent-management/context-management/context-sync
- Guides: https://learn.hex.tech/docs/agent-management/context-management/guides

Rules are tagged by origin so a failure can be judged correctly:

| Tag | Origin | Strength |
|---|---|---|
| **[HEX]** | Stated by the Hex documentation pages above | Hard rule. A violation breaks or misroutes the sync. |
| **[BRIEF]** | The Hexpert capstone brief in `CLAUDE.md` (Main Objective) | Hard rule for the exam, not a Hex rule. |
| **[REPO]** | Conventions chosen in this repo | House style. Adjustable. |

The Hex pages do **not** state: line, word, size or guide-count limits, the full list of frontmatter fields or allowed values, file naming rules (beyond `hex.md`), a `hex_context.config.json` schema, or error codes. Do not treat those as Hex rules.

## 1. Workspace context (`hex.md`)

| ID | Rule | Tag |
|---|---|---|
| W1 | The file is at the repo root with the exact path `hex.md`, or another file is mapped to it with `hexFilePath: "hex.md"`. | HEX |
| W2 | Frontmatter is not needed. The agent always reads the file. | HEX |
| W3 | Keep it concise and limited to broad business context, tone and response expectations. Detailed task rules belong in guides. | HEX |
| W4 | Has exactly these four sections: Business Context; Data Conventions and Structure; Recurring Mistakes; Analysis Preferences. | BRIEF |
| W5 | Under 300 lines and under 800 words. | BRIEF |
| W6 | Contains only universal rules, and at least two of the five data traps. | BRIEF |
| W7 | Uses direct, enforceable language ("Never", "Always"). | BRIEF |

## 2. Guide files (`guides/**/*.md`)

| ID | Rule | Tag |
|---|---|---|
| G1 | File is Markdown (`.md`) and matched by a `guides` entry in the sync config (`path` or `pattern`). | HEX |
| G2 | Frontmatter is recommended. If present, it starts on line 1 with `---` and ends with a closing `---`. Nothing, including a blank line, precedes the opening `---`. | HEX (recommended) / REPO (strict) |
| G3 | Frontmatter includes `name` and `description`. Hex uses them to decide relevance. | HEX (recommended) |
| G4 | No frontmatter field other than `name` and `description` is relied on. Hex documents no others. | HEX (absence) |
| G5 | `description` uses the literal words users type (for example "win rate", "ARR", "renewals"). | BRIEF |
| G6 | At least four guides, one per business domain: revenue, retention and expansion, marketing attribution, sales pipeline. | BRIEF |
| G7 | Each guide is near the target of about 150 lines and 350 words. | BRIEF |
| G8 | Each guide names canonical metrics with formula and source table. | BRIEF |
| G9 | Each guide documents join keys and grain. | BRIEF |
| G10 | Each guide states at least one anti-pattern with its reasoning. | BRIEF |
| G11 | The revenue guide handles both ARR definitions. The pipeline guide handles the fan-out join. | BRIEF |
| G12 | Column and table names exist in the live schema (`b2b_demo_data.prod`). | REPO |
| G13 | Same numbers and rules in `hex.md`, guides and `evals.yaml` (see "Rules that span files" in `CLAUDE.md`). | REPO |
| G14 | A guide may @-mention projects. The agent can use mentioned projects as context. | HEX (optional) |

## 3. Sync configuration

| ID | Rule | Tag |
|---|---|---|
| C1 | Config is `hex_context.config.yaml` (default) or `.json`, at the repo root. A different location needs `--config-path <path>` on `hex context preview`. | HEX |
| C1b | The installed CLI (`hex context preview --help`) reads `hex_context.config.json` by default and also offers `--base <latest\|draft>`, `--force` (overwrite guides from another source), `--no-prune` (keep guides removed from the config) and `--title`/`--description`. This differs from the page, which names `.yaml` as the default. | HEX (CLI) |
| C2 | Documented top-level keys: `guides`, `semanticProjects`, `evals`. | HEX |
| C3 | A `guides` entry has `path` (single file, optional `hexFilePath`) or `pattern` (glob, optional `transform.stripFolders: true`). | HEX |
| C4 | `guides/*.md` matches only files directly in `guides/`. `guides/**/*.md` also matches subdirectories. | HEX |
| C5 | `hex.md` with no directory prefix is the reserved workspace context path. To use another repo file, map it with `hexFilePath: "hex.md"`. | HEX |
| C6 | `stripFolders: true` flattens uploaded paths to the file name, so two guides with the same name in different folders collide. | HEX (derived) |
| C7 | A `semanticProjects` entry needs `id` (the project UUID from Context Studio) and `path` (directory with the model and view files). | HEX |
| C8 | `evals.suites` entries take `path` or `pattern`. | HEX |
| C9 | Config is valid JSON or YAML (lint passes). | REPO |

## 4. Sync pipeline

| ID | Rule | Tag |
|---|---|---|
| P1 | The sync needs a workspace token with scopes "Guides: Read, Write" and "Semantic layer sync". | HEX |
| P2 | Pull requests run `hex context preview` (or the action) and publish nothing. Pushes to the default branch publish. | HEX |
| P3 | `hex context publish <previewId>` publishes a staged preview. The preview JSON has `previewId`, `previewLink`, `guides.upserted`, `guides.removed`, `semanticProjects`. | HEX |
| P4 | Synced guides are read-only in Hex. Edit them in git only. | HEX |
| P5 | Secrets `HEX_WORKSPACE_TOKEN` (prefix `hxtw_`) and `HEX_CLI_LOGIN_TOKEN` (prefix `hxtp_`) exist and are populated. | REPO |

## 5. Findings against this repo (as of commit `1a55ceb`)

1. **Config shape differs from the documented one (C2, C5).** `hex_context.config.json` uses `workspaceId` and a `context` block (`workspaceContextPath`, `guidesDir`, `semanticModelsDir`). The Hex pages document none of these keys. Only `guides[].pattern` and `evals.suites[].path` match the documented shape.
2. **`hex.md` may not sync (C4, C5).** The pattern `guides/**/*.md` does not match the root file `hex.md`. The documented way to include it is a `guides` entry with `path: "hex.md"`. The undocumented `workspaceContextPath` key may be ignored. Verify with `hex context preview --json` and check that `hex.md` appears in `guides.upserted`.
3. **No `semanticProjects` entry (C7).** `semantic_models/` is empty, so nothing syncs. When a model is added, the entry needs the project UUID.
4. **Token naming differs from the Hex example (P1).** The page uses the secret name `HEX_API_TOKEN`. This repo uses `HEX_WORKSPACE_TOKEN` and `HEX_CLI_LOGIN_TOKEN` with prefix checks. Scopes still need to include Guides read/write.
5. **Frontmatter is strict here (G2).** All four guides were fixed to start with `---` on line 1. Keep it that way.
6. **Size targets come from the brief, not Hex (G7).** Guides are about 40 to 55 lines. The brief target is about 150 lines and 350 words, so line count is below it and word count is close.

## 6. Suggested validation commands

```bash
# Structure and syntax
yamllint --strict -c .yamllint.yml .
python3 -m json.tool hex_context.config.json > /dev/null

# Frontmatter starts on line 1 for every guide (G2)
for f in guides/*.md; do head -1 "$f" | grep -qx -- '---' || echo "bad frontmatter start: $f"; done

# Sizes (W5, G7)
wc -lw hex.md guides/*.md

# What Hex would actually sync (C5, findings 1 and 2)
hex context preview --json
```
