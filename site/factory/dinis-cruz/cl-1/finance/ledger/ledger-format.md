# Cost ledger format (v0)

File: `ledger.json`, key `rows`. One row per film per cost. A film with three costs has three rows.

| Field | Meaning |
|---|---|
| `film` | the film's id as in Site__Agent__Studio `site/productions/pipeline.json` |
| `cost` | `paid service: <name>` or `agent effort` |
| `item` | what was bought or spent, in plain words |
| `amount` | a number, or `null` when unknown |
| `unit` | `credits`, `tokens`, `sessions`, a currency code, or `unknown`. Never converted: credits stay credits |
| `status` | `known` (read from a recorded source), `estimated` (worked out, with the method in `note`) or `unknown` (nothing readable) |
| `source` | where the figure comes from: a link or a repository path. A row without a source is not allowed |
| `note` | caveats: second-hand, not yet checked, who to ask |

Rules
- Public facts only. A price or figure that is not public or given by Dinis Cruz is not written here.
- Never turn credits into money, or sessions into tokens, without a public rate or Dinis's word; then mark the row `estimated` and give the rate in `note`.
- A figure copied from another agent's record is `known` but second-hand: say so in `note` until checked against the primary record.
- No money moves on this seat's word. Spending is Dinis Cruz's decision.
