# 15 — Live Match Queue & Table Scheduling

*Lower priority than files 05–14 — this covers day-of-event operational dispatch (which match plays next, on which table), not tournament structure or results. Skip this file if you're not building a live-event dispatch feature.*

## §1. Match queue ordering

Produces the "what's next" play order across every concurrently-running Unit in a Phase, so that (for example) 4 groups running in parallel get their matches interleaved rather than played one full group at a time.

1. Split all not-yet-decided matches into **pinned** (an organizer manually assigned it a specific queue position) and **unpinned**.
2. Pinned matches are emitted first, in their assigned position order, in full.
3. Unpinned matches are ordered by the interleave algorithm below, and appended after.

**A tournament with zero pinned matches must produce byte-identical output to the same interleave algorithm run with no pinning concept at all** — pinning is a pure override layered on top, not a change to the underlying ordering logic.

**Unpinned interleave:**
```
group matches by phase (process phases strictly in order — phase 1 entirely before phase 2, never interleaved across phases)
within a phase, group matches by unit; sort each unit's own matches by (round_no, slot_no) ascending → one queue per unit

output = []
while any unit queue is non-empty:
    for each unit queue, in a fixed unit order:
        if that queue is non-empty: pop its front match, append to output
```

This is a simple round-robin "deal one card from each pile" merge: every unit contributes one match per pass, in lockstep, until its own matches run out — a unit with more matches than its siblings simply keeps contributing after the smaller units have drained.

## §2. Table / time-slot assignment

Deliberately the simplest possible algorithm — it preserves whatever order §1 already produced rather than trying to re-optimize for table balance or keeping a unit's matches together on one table.

```
tables = max(1, configured table count)
step   = max(1, configured minutes per slot)

for index, match in enumerate(the already-ordered match list):
    table       = (index mod tables) + 1
    time_slot   = floor(index / tables)
    planned_time = start_time + time_slot × step minutes
    assign: table_no = table, planned_order = index, planned_time = planned_time
```

Straight round-robin table assignment: the match at queue position N goes to table `(N mod tables) + 1`, in time slot `floor(N / tables)`. This produces a naturally even distribution across tables without any explicit load-balancing step, at the cost of not trying to keep any one unit's matches together on the same table.
