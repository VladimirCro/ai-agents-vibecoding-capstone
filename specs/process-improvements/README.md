# process-improvements

Findings that outlived one session. This directory is **tracked** — it is in git
and it survives a fresh clone. The dated snapshots under `specs/sessions/` are
not: the installer gitignores that filename pattern, so a finding recorded only
there exists on one disk and nowhere else.

**What belongs here:** something that has now happened a **second** time,
written up once, with the evidence that it happened — the measurement, the
command that produced it, and what the recurrence cost. One file per finding,
`<date>-<short-name>.md`.

**What does not:** today's narrative — that is the session snapshot. Working
state — `specs/sessions/loop-state*.json`, the daily metrics snapshot. A first
occurrence — fix it in place; one incident is a fix, not a pattern. Anything an
ADR, a task or a review of record already owns. A directory every session writes
to is noise, and noise gets skipped.

**Who writes it:** a human. Agents surface candidates — the orchestrator routes a
`TWO_STRIKE:` recurrence here, and `/save-session` names one in the snapshot it is
already writing — but the write-up is the owner's, because judging that a pattern
deserves a permanent record is a decision, not a status change.

Empty is a legitimate state. It means nothing has failed twice yet.
