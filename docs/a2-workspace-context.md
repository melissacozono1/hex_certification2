# A2. Workspace context (`hex.md`): evidence and split rationale

## Evidence (captured 2026-11-30)
| Requirement | Check | Result |
|---|---|---|
| Four required sections | `grep -n '^#' hex.md` | Business Context; Data Conventions and Structure; Recurring Mistakes; Analysis Preferences (plus the `# Workspace Context` title) |
| Under 300 lines and 800 words | `wc -l -w hex.md` | See "Re-run" below. 29 lines and 341 words after the edit |
| Direct enforceable language | Count of "Never / Always / Do not / Must" | 9 lines |
| Universal rules only | Manual review | Domain metric rules (ARR source, win rate, MQL unit) are not in `hex.md` |
| At least two traps in `hex.md` | Manual review | Two: customers vs accounts, and `CLOSED_MONTH`/`CLOSED_QUARTER` without year |
| At least two traps in guides | Manual review | Three: ARR in two places, fan-out join, stage and boolean flags |
| Syncs to Hex | `hex context preview --force` (run by the user, 2026-11-30) | `hex.md` result `updated`, no warnings. Preview ID `01a22d2e-9929-72d0-858f-86b3a8cc528d` |

Re-run before submitting:
```bash
wc -l -w hex.md
grep -n '^#' hex.md
hex context preview
```

The first preview without `--force` failed: the workspace already held `hex.md` and the four guide paths authored by another repo (`hex_certification`). The user re-ran with `--force`. This only stages the overwrite. The preview was then published with `hex context publish` on 2026-11-30, which replaced those older guides in the workspace.

## Where each trap lives
| # | Data trap | Placed in | Why |
|---|---|---|---|
| 1 | Customers vs accounts (1,368 vs 20,000) | **`hex.md`** | Every domain asks "how many customers". A wrong denominator breaks retention, revenue and pipeline questions. The agent always reads `hex.md`. |
| 2 | `CLOSED_MONTH` / `CLOSED_QUARTER` have no year | **`hex.md`** | Any multi-year time question in any domain can collapse years. It is a convention about the data, not one domain's metric. |
| 3 | Two ARR definitions | `revenue-arr` guide (cross-referenced in `pipeline-funnel`) | Only matters for revenue and ARR questions. Needs a decision table, formulas and examples that are too long for `hex.md`. |
| 4 | Fan-out join `DIM_CUSTOMERS` x `DIM_OPPORTUNITIES` | `pipeline-funnel` guide (and `revenue-arr`, `retention-expansion`, `marketing-attribution` as anti-patterns) | Needs the CTE pattern and the 1,368 to 1,615 numbers. Only relevant when a question crosses customers and opportunities. `hex.md` keeps only the general grain rule ("aggregate each table first, then join"). |
| 5 | Three stage fields and six undocumented flags | `pipeline-funnel` guide | Pipeline-only vocabulary. Loading it for every question would waste context. |

## Defense of the split
- `hex.md` is always loaded, so it must be short and true for every question. A rule belongs there only if a wrong answer in one domain would also be wrong in another (traps 1 and 2).
- A guide is loaded by its `description` keywords, so it can hold long, domain-specific detail: formulas, join keys, grain, example SQL (traps 3 to 5).
- Putting domain traps in `hex.md` would push it toward the 800-word cap and dilute the universal rules. Leaving universal traps only in guides risks a missed load: if the agent answers "how many customers" without loading a guide, it would hit the 15x error.
- Trap 4 shows the boundary: the principle ("aggregate before joining") is universal and short, so it is in `hex.md`. The specific table pair and fix are in the guides.

## Change made while evidencing
Removed the line "Do not mix `DIM_CUSTOMERS.TOTAL_ARR` and `DIM_OPPORTUNITIES.ARR` in one total" from `hex.md`. It is a revenue-only rule (trap 3) and already lives in the `revenue-arr` guide. Keeping it would have placed trap 3 in both places and weakened the split.
