# 04 — Tournament Lifecycle & State Machine

## States and transitions

```
draft ──────────► seeding
seeding ────────► draft            (revert, e.g. roster changed your mind)
seeding ────────► in_progress      (locks the field, generates Phase-1 matches)
in_progress ────► completed        (all Phase-1 [+ Phase-2] units done; computes placements, applies ratings, awards series points)
completed ──────► in_progress      ("reopen" — reverts rating deltas, clears placements/series points)
completed ──────► archived         (terminal-ish; historical record)
archived ───────► (no transitions out, in the reference implementation)
```

## What each transition does

### `draft`
Holds the roster only (`TournamentParticipant` rows with `status: active`, `seed_rating` still at its placeholder default). No `Phase`/`Unit`/`Match` rows exist yet. Participants may be freely added, removed, or withdrawn.

**Precondition to leave `draft` → `seeding`:** at least 3 active participants (a round-robin of fewer than 3 is degenerate, and a bracket of fewer than 2 is meaningless; 3 is the practical floor used by the reference implementation for all formats — an implementer targeting a different domain may relax this, but should pick and document an explicit floor rather than allowing 0–2).

### `seeding`
**First action on entering this state: snapshot `seed_rating` for every `TournamentParticipant` from each Participant's current live rating.** This must happen *before* any seeding/sorting/distribution algorithm runs. If a later entry point re-reads or re-triggers seeding logic while already in this state, it must re-snapshot first, or the seeding algorithms will silently fall back to whatever the placeholder default (e.g. 1500 for everyone) sorts to — effectively alphabetical or arbitrary, not rating-based. This is the single most common integration bug in this subsystem; treat "seed before snapshot" as a hard sequencing rule, not a suggestion.

A preview/dry-run of the seeding outcome may be computed and shown here without committing anything.

Can revert to `draft`, discarding the snapshot (it will be retaken next time `seeding` is entered).

### `seeding → in_progress`
1. Sort/distribute the roster per [05](05-seeding-and-distribution.md), using the frozen `seed_rating`.
2. Build Phase 1's Unit(s) and Match(es):
   - `round_robin` type: one Unit per group, matches from [06](06-group-round-robin.md).
   - `bracket` type: one Unit, matches from [07](07-bracket-building.md) or [08](08-classification-bracket.md) depending on `bracket_type`.
3. Phase 1's `status` becomes `in_progress`.
4. If manual seeding was requested, the caller must supply an explicit assignment payload (which Participant goes in which group/seed slot) — **without it, the `manual` seeding method must not silently substitute another method**; either reject the transition or explicitly document the fallback if one is chosen. (The reference implementation's known behavior is a silent fallback to `snake` here — flagged as a design smell to avoid replicating without an explicit warning to the caller.)

### `in_progress`
Matches are played and results recorded (see [13](13-score-validation.md) for what a valid result looks like). As Phase-1 units complete:

- If `phases == 1`: once the (single) Phase-1 unit's matches are all decided, the whole tournament is eligible to move to `completed`.
- If `phases == 2`: once **every** Phase-1 unit is `completed`, Phase 2 becomes buildable:
  1. For each configured Final, gather qualifiers from every Phase-1 group per its `qualify_places` (see [10](10-qualifier-seeding-two-phase.md)).
  2. Seed-order the qualifiers ([10](10-qualifier-seeding-two-phase.md)).
  3. Build that Final's matches the same way Phase 1's bracket/round-robin was built ([06](06-group-round-robin.md)/[07](07-bracket-building.md)/[08](08-classification-bracket.md)).
  4. If the Final is `round_robin` with `carry_over: true`, immediately fill in results for any pairing whose two qualifiers already played each other in the same Phase-1 group, from that Phase-1 match's recorded result — oriented correctly for whichever seat each qualifier landed in this Final (the winner/loser and set scores must be re-oriented, not just copied verbatim, if the two qualifiers land in the opposite player1/player2 order this time). Do this via whatever your "set a result" pathway is for a *walkover-equivalent already-known* result, not a path that would try to re-validate it as a freshly played match, if a carried-over result was itself a walkover.
  5. Phase 2's `status` becomes `in_progress`.

Once every Unit in every Phase in play is `completed`, the tournament is eligible for `in_progress → completed`.

### `in_progress → completed`
Performed as a single atomic operation (if your storage supports transactions, wrap this in one — a partial application here is worse than not starting):
1. Compute final placements for every Participant via [09](09-placement-resolution.md).
2. Apply the rating batch update via [11](11-rating-and-decay.md), using every Match across every Unit/Phase, each counted exactly once (a Phase-2 round-robin match that was filled in via `carry_over` must **not** also be counted as its original Phase-1 match — that would apply a rating delta for the same physical result twice).
3. If the Tournament belongs to a Series, compute and store `series_points` per Participant via [14](14-series-and-cups.md).
4. Set `tournaments.rating_applied = true`, `completed_at = now`, `status = completed`.

### `completed → in_progress` (reopen)
Exact inverse of step 2–4 above: revert every rating delta this tournament applied (see [11](11-rating-and-decay.md)'s revert-by-negation), clear `final_place`/`final_place_shared`/`series_points` on every `TournamentParticipant`, set `rating_applied = false`, `status = in_progress`. Matches and their scores are left untouched — this is for fixing a mistake (wrong score entered, wrong qualifier advanced) and replaying the placement/rating computation, not for undoing match results.

### `completed → archived`
Bookkeeping-only transition; no computation. Once archived, no further transitions are defined.

## Cross-Cutting Invariants

These span more than one algorithm doc, so they're collected here rather than repeated in each:

1. **`seed_rating` must be snapshotted before it is read for seeding, at every entry point that can trigger seeding** — not just the primary `seeding` transition. If your implementation adds a second way to (re-)compute a seeding preview, it must re-snapshot too, or it will seed against stale/placeholder ratings. Relevant to [05](05-seeding-and-distribution.md) and [10](10-qualifier-seeding-two-phase.md).
2. **A single physical match result must produce exactly one rating delta, ever** — the `carry_over` mechanism above is the one place a match's result appears twice in the data (once as the original Phase-1 match, once as the filled-in Phase-2 match), and rating batch application ([11](11-rating-and-decay.md)) must filter to avoid double-counting it.
3. **Rating application and reversal must be exact inverses.** Everything needed to undo a tournament's rating impact (each Participant's `rating_before` and enough pre-state to restore counters like `rated_matches`/`comeback_matches_left`/`last_played_at`) must be captured at apply time, in the `RatingHistory` `detail`/`pre_state` payload — see [11](11-rating-and-decay.md). Don't reconstruct this after the fact from other data; snapshot it going forward.
4. **`status NOT IN (finished, walkover, skipped)` is the correct "still undecided" filter for a Match — never an allowlist of just `pending`/`ready`/`live`.** A `skipped` Classification-bracket match can carry a real winner (see [03](03-data-model.md), [08](08-classification-bracket.md)); code that treats `skipped` as always-safe-to-ignore will silently drop decided results.
5. **Withdrawing a Participant mid-tournament** is not given a fully generic algorithm in this spec (it is format- and UI-dependent how a withdrawal after brackets/schedules are built should be handled — e.g. as a standing walkover-forfeit of all remaining matches). An implementer should pick one consistent policy (commonly: all of the withdrawn Participant's remaining unplayed matches become walkovers in their opponents' favor) and apply it uniformly across [06](06-group-round-robin.md)/[07](07-bracket-building.md)/[08](08-classification-bracket.md) rather than leaving it undefined per format.
