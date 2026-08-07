# Metrics trend

One line per snapshot, newest at the bottom. The full readings are in the dated
`.json` beside this file — this table is only the glance. A `?` means the source
that carries that number did not run that day; it never means zero.

Read across rows, never a row on its own — but not every column the same way.
`total $` and `sessions` are cumulative counters: subtract two rows to get the
period. `$/req`, `coord %` and `$/session` are ratios over the whole corpus, and
`ledger` / `drift` are that day's state: compare their LEVELS, subtracting them
means nothing. What each one is for:

- **total $** — API-equivalent value of everything measured so far.
- **$/req** — the marginal price of one step. It rises with context size, so a
  climbing figure means work is being done in longer sessions, not that more work
  is being done.
- **coord %** — the share spent coordinating (lead + orchestrator + coordinator)
  rather than building. This is the number a workflow change has to move; a
  change that leaves it flat did not change the workflow.
- **sessions / $/session** — how the work is being cut up. Many cheap sessions
  and few expensive ones are different operating styles with different bills.
- **ledger / drift** — whether the instruments are still reading a valid corpus.
  A `NOT CLEAN` ledger means every other number that day is unsafe to trust.

Per-session and per-role breakdowns are in the dated `.json` under
`sources.session_cost.text` — that is where "which session cost that" is
answered, and it is exact regardless of when the snapshot was taken.

| date | total $ | $/req | coord % | sessions | $/session | ledger | drift | notes |
|---|---|---|---|---|---|---|---|---|
| 2026-08-07 | ? | ? | ? | ? | ? | clean | 0 | ⚠ session_cost did not run |

<!-- notes below this line are preserved across snapshots -->
