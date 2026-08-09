# 08 — Classification Bracket ("Play Every Place")

The user-facing pitch for this format: **every entrant's final place is decided by an actual played match** — 1st, 2nd, 3rd, ... down to last — with no shared/tied placements the way a plain single-elimination bracket has (see [07](07-bracket-building.md)'s "all four quarterfinal losers share 5th place" behavior). This is the highest-priority algorithm in this spec; read [07-bracket-building.md](07-bracket-building.md) first — this file only describes the *delta* from it.

## What's identical to §1–§3 of the single-elimination bracket

- Bracket size `B` = smallest power of 2 ≥ the highest seed number present.
- The seed-to-slot fold (`seeds(B)`) — identical algorithm, identical round-1 seeding.
- Same-group clash avoidance for round 1 — identical, same best-effort caveat.
- `third_place_match` is **not applicable** here and is ignored if passed — deciding 3rd/4th place is inherent to the format, not an option.

## What's structurally different

In a single-elimination bracket, the number of matches halves every round (losers are simply gone). In a classification bracket, **every round has exactly `B/2` matches** — losers don't disappear, they drop into a parallel consolation branch that keeps splitting winners from losers, recursively, until every place is resolved. Total rounds: `R = log2(B)`, same as single-elim, but round `r`'s `B/2` matches are numbered consecutively `1 .. B/2` for the *entire bracket*, not per-branch.

Only round 1 is seeded directly from the fold; every match in rounds 2..R starts empty and is filled purely by the progression rule below.

## §1. Section / place-range math

Round `r` divides the bracket into `2^(r-1)` **sections**, each responsible for `m_r = B / 2^r` matches and covering a contiguous **place range** of size `range_r = B / 2^(r-1)`:

```
section(round r, slot s) = ⌈ s / m_r ⌉                     (which section this match belongs to)
place_from = (section − 1) × range_r + 1
place_to   = place_from + range_r − 1
```

Round 1 is always one section covering the full place range `[1, B]` (everyone is still undifferentiated). Each subsequent round doubles the number of sections and halves each section's place range, until the final round (`r = R`) has `B/2` sections of size 1 — one match per section, each deciding exactly two adjacent places.

## §2. Winner + loser progression (rounds `1 .. R−1`)

For a match at `(round r, slot s)`, with `m_r = B/2^r` and `m_{r+1} = B/2^{r+1}`:

```
k = section(r, s) = ⌈s / m_r⌉
j = local index within the section = s − (k−1)×m_r

winner_slot = (2k − 2) × m_{r+1} + ⌈j/2⌉      // drops into the "upper" half of this section, round r+1
loser_slot  = (2k − 1) × m_{r+1} + ⌈j/2⌉      // drops into the "lower" (consolation) half of this section, round r+1

destination side = 1  if j is odd
                    2  if j is even
```

The winner continues toward the top of this section's place range; the loser drops into a sibling branch that decides the *bottom* of this section's place range — which itself recursively splits into winner/loser sub-branches next round. This is the entire mechanism: a round-1 loser is never "out," they're rerouted into an ever-narrowing consolation ladder until their exact place is pinned down.

## §3. Final round (`r = R`)

`m_R = 1`, so every match is its own section of size 1. Match at slot `k` decides:

```
winner  →  place  2k − 1
loser   →  place  2k
```

directly — no further progression links needed.

## §4. Static BYE cascade

A slot can be permanently unreachable ("a static BYE") for three distinct reasons, and this must be computed **before** any matches are played, by walking rounds `1..R` in order (each round's feeders are fully known before you need them, since links only ever point forward):

- **(a) Seeded-empty**: a round-1 slot with no entrant behind it (seed number beyond the real field, or a gap — see [07](07-bracket-building.md) §2).
- **(b) All-BYE-winner-unreachable**: if *both* sides of a match are static BYEs, that match produces no winner ever (nothing to play) — its **winner** destination slot is therefore also a static BYE.
- **(c) One-side-BYE-loser-unreachable**: if *either* side of a match is a static BYE (whether or not the other side is real), that match auto-advances its real side (if any) as a "winner" without being played — so it produces no genuine loser — its **loser** destination slot is therefore always a static BYE, regardless of whether the match itself is all-BYE or just one-sided.

Any match with at least one static-BYE side is marked `status = 'skipped'`. If it has exactly one real side, that real participant is auto-advanced as its winner (the match still carries a real, non-null `winner_id` despite being `skipped` — see [03-data-model.md](03-data-model.md)'s match-status notes). If both sides are static BYEs, the match permanently has no winner and no result.

## Worked example — 5 real entrants, bracket size 8

Continuing directly from [07](07-bracket-building.md)'s 5-entrant worked example (`B=8`, seeds(8) = `[1,8,4,5,2,7,3,6]`, entrants P1–P5 at seeds 1–5, seeds 6/7/8 empty):

**Round 1** (`m_1 = 4`, one section, places 1–8): matches are `(seed1,seed8)`, `(seed4,seed5)`, `(seed2,seed7)`, `(seed3,seed6)` — i.e. `(P1, BYE)`, `(P4, P5)`, `(P2, BYE)`, `(P3, BYE)`. Three of the four are one-sided BYEs (case a): P1, P2, P3 all auto-advance without playing. Only `P4 vs P5` is a real match.

Applying §2 to each round-1 match (`m_2 = 2`):

| Match (s) | j | winner→(slot,side) | loser→(slot,side) |
|---|---|---|---|
| 1: P1 vs BYE | 1 | (1, side 1) | (3, side 1) |
| 2: P4 vs P5 | 2 | (1, side 2) | (3, side 2) |
| 3: P2 vs BYE | 3 | (2, side 1) | (4, side 1) |
| 4: P3 vs BYE | 4 | (2, side 2) | (4, side 2) |

Case (c) fires for every match that had a BYE side (1, 3, and 4) — their **loser** destinations become static BYEs: round-2 slot 3 side 1, round-2 slot 4 side 1, round-2 slot 4 side 2. Round-2 slot 3 side 2 is *not* a static BYE (match 2 was fully real) — it will eventually hold the real loser of `P4 vs P5` once that match is played.

**Round 2** (`m_2 = 2`, two sections: slots 1–2 → places 1–4, slots 3–4 → places 5–8):
- Slot 1 = `P1 vs (winner of P4/P5)` — real match.
- Slot 2 = `P2 vs P3` — real match.
- Slot 3 = `BYE vs (loser of P4/P5)` — one-sided BYE (case c from above): the real loser-of-P4/P5 auto-advances once known.
- Slot 4 = `BYE vs BYE` — **both** sides static BYE (case b triggers from here): this match will never be played and produces no winner.

Applying §2 again (`m_3 = 1`):

| Match (s) | j | winner→(slot,side) | loser→(slot,side) |
|---|---|---|---|
| 1 | 1 | (1, side 1) | (2, side 1) |
| 2 | 2 | (1, side 2) | (2, side 2) |
| 3 | 1 | (3, side 1) | (4, side 1) |
| 4 | 2 | (3, side 2) | (4, side 2) |

Because round-2 slot 4 is all-BYE, case (b) marks its winner destination — **round-3 slot 3, side 2** — as a static BYE. Case (c) also marks its loser destination — round-3 slot 4, both sides — as static BYEs (slot 4 side 1 from match 3 having a BYE side, slot 4 side 2 from match 4 being all-BYE).

**Round 3 (final round, decides places 1–8 in principle):**
- Slot 1 = `P1 vs (winner of P4/P5)` → **place 1** (winner), **place 2** (loser). Real match.
- Slot 2 = `(loser of slot-1-round-2) vs (loser of P2/P3)` → **place 3** (winner), **place 4** (loser). Real match.
- Slot 3 = `(loser of P4/P5, auto-advanced) vs BYE` → one-sided BYE: that real participant is auto-advanced as the slot's "winner" → **place 5**. There is no opponent, so **place 6 is never assigned** — there is no 6th person to assign it to.
- Slot 4 = `BYE vs BYE` → never played, **places 7 and 8 are never assigned**.

**Result: exactly 5 places are decided (1 through 5) for exactly 5 real entrants — no gaps, no shared places, no phantom places.** This is the general invariant: a classification bracket with `n` real entrants (regardless of how sparse the seeding was, or how many BYEs were needed to pad to the next power of 2) always resolves to exactly the dense sequence of places `1..n`. See [09-placement-resolution.md](09-placement-resolution.md) for how a completed bracket's matches are read back into that exact place list.

## Reversibility (rollback)

Because a static-BYE match can auto-advance a winner without being "played" in the normal sense, undoing/resetting a result must cascade the same way it propagated: if resetting a match would invalidate an auto-advance that a downstream `skipped`-with-winner match already consumed, that downstream match's auto-advance must also be rolled back, recursively, following the same winner/loser links forward. **A rollback must refuse to proceed if anything reachable downstream (through any number of these auto-advance hops) has already been decided by a genuinely played match** (`finished` or a real walkover) — otherwise the reset would silently discard a real result. Implement this as a downstream reachability/lock check before allowing any reset, not just a single-hop check on the immediate match.

**Must satisfy:** see Invariants #24, #25 in [17-invariants-and-acceptance-criteria.md](17-invariants-and-acceptance-criteria.md).
