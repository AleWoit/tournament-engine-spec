# 09 — Placement Resolution

Turns raw match results into place numbers — first per-Unit (§1–§2), then labeled for display (§3), then stitched into a tournament-wide `final_place` per Participant (§4).

## §1. Single-elimination bracket placements

Given a fully-linked bracket ([07](07-bracket-building.md)) with results recorded:

1. Find the final round (`max round_no`) and its match at `slot_no = 1` — the final. If it has no decided winner yet, **stop and return nothing** — a bracket in progress produces no partial placement output.
2. Final winner → **place 1**. Final loser → **place 2**.
3. If a 3rd-place match exists (`slot_no = 2` in the final round) and is decided: its winner → **place 3**, its loser → **place 4**. Next unassigned place starts at 5. Otherwise, next unassigned place starts at 3.
4. Walk earlier rounds from `(final round − 1)` down to round 1. For each round, collect the losers of every *decided, non-BYE* match whose loser hasn't already been placed (a semifinal loser who already got 3rd/4th via the 3rd-place match is excluded here).
   - If a round produces zero newly-eliminated losers (e.g. every match that round was a BYE), skip to the next round without changing the running place counter.
   - Otherwise, **every loser eliminated in that round shares the same place number** — assign the current running place to all of them, then advance the counter by the *count* of losers just placed (not by 1). E.g. 4 quarterfinal losers all get place 5, and the next tier (round of 16 losers, if any) starts at place 9 — not 6.

This is the classic "single-elimination doesn't fully separate the field" convention: only the top handful of finishers get unique places; everyone else ties within their elimination round.

## §2. Classification bracket placements

Given a fully-built classification bracket ([08](08-classification-bracket.md)) with results recorded:

1. Find the final round and its matches (one per slot, ordered by `slot_no` ascending). Every match in the final round must be decided *or* `skipped` (a `skipped` match may still carry a real, auto-advanced winner — see [08](08-classification-bracket.md)'s static-BYE cascade). If any non-skipped final-round match still lacks a winner, **stop and return nothing** — not fully decided yet.
2. Walk the final round's matches in slot order, `place` starting at 1:
   - If the match's winner is null (a fully unreachable, all-BYE placeholder — see [08](08-classification-bracket.md) §4 case b), skip it entirely: no place is consumed.
   - Otherwise: the winner gets the current `place`, then `place += 1`. If a genuine loser exists (the match had two real sides), the loser gets the next `place`, then `place += 1` again. If the match was a one-sided BYE (auto-advance, no real opponent), there is no loser to place — only `place` advances once for that slot.
3. Result: a dense, gapless `1..n` place list (`n` = number of real entrants), with **no shared places** — every place has exactly one occupant. See [08](08-classification-bracket.md)'s worked example for a full trace producing exactly this.

## §3. Display labeling (section / track) — classification brackets only

Purely cosmetic; has no effect on match structure or placement values. **Only valid for classification brackets** — a single-elimination bracket's round sizes halve rather than staying constant, so this section math does not apply to it.

- **Section place-range** for a match at `(round r, slot s)` in a bracket of size `B`: identical formula to [08](08-classification-bracket.md) §1 (`section = ⌈s/m_r⌉`, `place_from`/`place_to` from `range_r = B/2^(r-1)`). Used to generate labels like "Places 5–8" or "3rd place decider" (`place_from = 3, place_to = 4`).
- **Track** (splits the bracket into at most two rendering groups — "main" and "secondary"):
  - Round 1 is always **main** (it's the shared seed round, not yet split into consolation branches).
  - If `B ≤ 4`: there is never a secondary track — with only one round after round 1, the round-1-losers' single match resolves in the same round as the final itself, so it renders as one more column inside the main track (this is the bracket-size-4 case where the "3rd place decider" and the final happen in the same round, both covering places within `[1, B]`, so both land in "main" per the rule below).
  - Otherwise (round ≥ 2, `B > 4`): compute this match's section place-range; if `place_to ≤ B/2`, it's in the **main** track (top half of the field); otherwise it's in the **secondary** track (bottom half, `[B/2+1, B]`).
  - Any further nested split *inside* one track (e.g. a "5th–8th place" sub-bracket nested inside a large main track) stays visually inside that same track as additional columns — a third top-level track is never created.

## §4. Placement Resolver — assembling tournament-wide `final_place`

Takes every Unit's placements (from §1/§2 for a bracket Unit, or [12-standings-and-tiebreakers.md](12-standings-and-tiebreakers.md) for a round-robin Unit) and produces one `final_place`/`final_place_shared` per tournament Participant. Dispatches on the tournament's `config`:

### Two-phase tournaments (`phases == 2`)

Process the Phase-2 Finals **in their configured order** (Final A, then Final B, ...), with a running `offset` starting at 0:

```
for each final, in order:
    for each of its placements:
        final_place = offset + place
        final_place_shared = placement.shared
    offset += size(this final's placements)
```

**Decide explicitly what "size" means before implementing this**: either the *count* of placement rows, or the *maximum place value reached* (these usually agree, but can diverge when a Unit has fewer entrants than its nominal capacity — e.g. a withdrawal shrank the field — or when shared places make the max value exceed the row count). Pick one, document it, and apply it consistently; do not leave it ambiguous, since it directly determines every subsequent Final's place numbering.

After every configured Final is processed, any tournament Participant who never qualified for any Final (Phase-1 group participants who didn't finish high enough) is placed **after all finalists**, ordered by: their own group's standing place ascending → their group match points descending → their `seed_rating` descending. These get sequential, non-shared places continuing from the offset.

### Single-phase tournaments (`phases == 1`)

Branch on `phase1.groups` and `phase1.seeding`:

- **`groups == 1`** (includes the standalone-bracket case): use that single Unit's placements directly as `final_place`/`final_place_shared`. (If for some reason no placements were computed — e.g. a bracket Unit whose placement step wasn't run yet — fall back to ordering entrants by whatever partial standing is available; this is a defensive fallback, not the normal path.)
- **`seeding == 'banded'`** (tiers/divisions, groups > 1): every participant in Group 1 outranks every participant in Group 2, who outranks every participant in Group 3, etc. — process groups in order and assign one continuously-incrementing `final_place` counter across all of them (no per-group offset math needed beyond "process groups in strength order, keep incrementing"). Never shared.
- **`seeding == 'snake'` or `'manual'`** (independent parallel groups, groups > 1, no playoff): each group's own in-group standing position (1..N within that group) *is* the participant's `final_place`, **with no offset applied between groups** — every group's own 1st-place finisher is reported as overall `final_place = 1`. This is intentional: these groups never competed against each other, so there is no meaningful global ranking to construct. `final_place_shared` is always `false` here (sharing is a within-bracket concept from §1, not a cross-group tie).

## Worked example — two-phase, two-final tournament

Format 8 from [02](02-tournament-formats.md): Final A (`qualify_places: [1,2]`) produces placements `{P1:1, P2:2, P3:3, P4:4}` (a 4-entrant single-elim bracket, no shared places since it went all the way to a 3rd-place match). Final B (`qualify_places: [3,4]`) produces `{P5:1, P6:2, P7:3, P8:3}` (shared 3rd place, no 3rd-place match). Resolver output:

```
offset = 0
Final A: P1→final_place 1, P2→2, P3→3, P4→4      (size = 4, offset becomes 4)
Final B: P5→final_place 5, P6→6, P7→7 (shared), P8→7 (shared)   (size = 4, offset becomes 8)
non-finalists (didn't qualify for A or B): final_place 9, 10, 11, ... in group-standing order
```

**Must satisfy:** see Invariants #13, #15, #24, #25 in [17-invariants-and-acceptance-criteria.md](17-invariants-and-acceptance-criteria.md).
