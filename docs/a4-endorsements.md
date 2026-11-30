# A4. Endorsements and Endorsed Mode: evidence and decision

Sources (Hex docs, UI paths may have changed since indexing):
- https://learn.hex.tech/docs/organize-content/statuses-categories
- https://learn.hex.tech/docs/explore-data/threads
- https://learn.hex.tech/docs/agent-management/evals (governedMode thread option)

## Terminology
Endorsed Mode is superseded by **Governed mode**. The "Endorsed data" option in Governed mode keeps the old behavior: the agent only uses warehouse data, semantic models and projects that carry an endorsed status. Existing Endorsed Mode setups carry over as a Governed mode config that allows only endorsed data. In `evals.yaml`, `endorsedMode` is a deprecated alias of `governedMode`, so the suite uses `governedMode: true`.
Governed mode controls what the agent uses, not what people can access. Warehouse permissions are still the real boundary (see A1).

## Evidence captured (CLI, 2026-11-30)
`hex statuses list --json` on workspace `epam`:

| Status | Endorsed | Id |
|---|---|---|
| Endorsed | **true** | `01a0b0ab-7fe6-7016-9a59-7874bf75bf43` |
| Completed | false | `01a0b0ab-7fe6-7016-9a59-779953935d9b` |
| In development | false | `01a0b0ab-7fe6-7016-9a59-71c61a9ddf1c` |

Only one status counts as endorsed. Applying "Endorsed" is what makes an asset visible to Explorers in Governed mode. Endorsing needs the Admin or Manager role.

## Assets to endorse (canonical)
| Asset | Endorse? | Reason |
|---|---|---|
| `PROD.DIM_CUSTOMERS` | Yes | Canonical source for customer count and customer ARR. |
| `PROD.DIM_OPPORTUNITIES` | Yes | Canonical source for pipeline ARR, win rate, loss reasons. |
| `PROD.DIM_CAMPAIGN_MEMBERS` | Yes | Canonical source for MQLs and campaign questions. |
| `PROD.DIM_ACCOUNTS` | Yes | Needed for segment, industry and owner joins. The guides already warn it is not the customer base. |
| Semantic project `demo_hex_b2b` | **Not yet** | Shipping sample contains the fan-out join (1,368 to 1,615 rows) and no canonical ARR. Decide in A5 first. Endorsing it now would send Explorers to a project that gives the wrong answer. |
| `B2B_SEMANTIC_VIEW` | Not yet | Inspect against the four domains (A5) before endorsing. |
| Sample project with the fan-out join | Never | It reproduces the trap. |

Why the tables must be endorsed: with Governed mode on and nothing endorsed, the agent has no data to use. The guides and eval cases all point at these four tables.

## Governed mode configuration for ~200 Explorers
- Use the **Endorsed data** option (status "Endorsed") for warehouse data, semantic models and projects.
- Make Governed mode the default for new Threads for Explorers.
- Keep the semantic model access at endorsed only until A5 decides the project is safe.

## Decision: Admin enforcement of Explorer Endorsed Mode
**Proposed: leave enforcement ON.** To be confirmed in the UI.

Justification:
1. The audience is about 200 non-technical Explorers. They cannot judge which of two ARR columns or which join is right, and the scenario's five traps each produce a plausible wrong answer.
2. With enforcement off, an Explorer can switch Governed mode off and the agent can reach any synced table, including anything not curated. That undoes the benefit of the guides and of A1.
3. Curated assets are only four tables, so the cost of enforcing is low. If an Explorer needs another asset, an Admin or Manager endorses it, which is the intended review point.
4. The eval suite has a Governed-mode case (`baseline-governed-explorer`) that shows the Explorer experience still passes with enforcement on.

Trade-offs to state in the write-up: enforcement slows exploration of new data, and it is not a security boundary, so warehouse grants still decide access. Editors and Admins are not the audience, so they can stay un-enforced.

## Evidence still to capture (UI)
| Check | Action | Result | Screenshot / run ID |
|---|---|---|---|
| Endorsed status exists | `hex statuses list --json` | Done (above) | terminal output |
| Four tables endorsed | Data browser, set status Endorsed | TODO | TODO |
| Governed mode config | Settings, Governed mode, Endorsed data | TODO | TODO |
| Enforcement toggle | Settings, Governed mode / AI & agents | TODO (record on/off) | TODO |
| Explorer experience | Thread as Explorer, only endorsed assets used | TODO | TODO |
| Eval proof | `baseline-governed-explorer` passes | TODO (run ID, after A8 baseline) | TODO |
