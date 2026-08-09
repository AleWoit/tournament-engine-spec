# 07 — Bracket Building (Single-Elimination)

Builds a fully-linked single-elimination bracket from a seed-ordered field: round 1 through the final, with automatic BYE handling for non-power-of-2 fields, best-effort avoidance of early-round rematches between participants who came from the same Phase-1 group, and optional 3rd-place decider.

This file covers `bracket_type: 'single_elim'`. For the "every place is played out" variant, see [08-classification-bracket.md](08-classification-bracket.md), which reuses everything in this file's §1–§3 and adds a different match-tree shape on top.

## Input

An ordered field where each entrant has: `participant_id`, `seed_position` (1 = strongest), and optionally `group_origin` (which Phase-1 group they qualified from, used only for clash avoidance — irrelevant/absent for a standalone bracket with no prior group stage). `seed_position` values are looked up by *value*, not by array index — they are not guaranteed to be dense/contiguous (see [10-qualifier-seeding-two-phase.md](10-qualifier-seeding-two-phase.md) for why a two-phase bracket can have gaps in its seed numbering). A gap (no entrant at some seed number) is treated exactly like a BYE.

If the field has fewer than 2 entrants, no bracket is built.

## §1. Bracket size and the seed-fold

**Bracket size** `B` = the smallest power of 2 that is ≥ the *highest seed number actually present* — not the entrant count. This matters when seed numbers are sparse (gaps count toward the size the same as real entrants would).

**Seed-to-slot order** — the standard recursive "fold" construction, defined for any bracket size that's a power of 2:

```
seeds(1) = [1]
seeds(2n) = for each s in seeds(n), in order:  append s,  then append (2n + 1 − s)
```

i.e. at every doubling, every seed already placed is paired with its complement relative to the new size. This is the standard construction used by essentially all bracket-seeding software; it guarantees, at every size:

- seed 1 and seed 2 can only meet in the final,
- seeds 1–4 are in four different quarters,
- seeds 1–8 are in eight different eighths,
- ...and so on recursively, for any power of 2.

**Worked fold, size 2 → 4 → 8:**
```
seeds(2) = [1, 2]
seeds(4): for s in [1,2]: append s, append(5−s)
        = [1,4, 2,3]                              →  [1, 4, 2, 3]
seeds(8): for s in [1,4,2,3]: append s, append(9−s)
        = [1,8, 4,5, 2,7, 3,6]                     →  [1, 8, 4, 5, 2, 7, 3, 6]
```

Reading `seeds(8) = [1,8,4,5,2,7,3,6]` as slot assignments (0-indexed slot → seed number): slot 0 holds seed 1, slot 1 holds seed 8, slot 2 holds seed 4, ..., slot 7 holds seed 6. Round-1 matches pair consecutive slots: `(1,8), (4,5), (2,7), (3,6)`.

`seeds(16)` continues the same way: `[1,16, 8,9, 4,13, 5,12, 2,15, 7,10, 3,14, 6,11]`.

**Verification note for implementers:** this construction is self-verifying — after computing `seeds(B)` for your target size, confirm that (a) every number 1..B appears exactly once, and (b) tracing the bracket tree, seeds 1 and 2 are on opposite sides of the very last split, seeds 1–4 are pairwise separated until at least the semifinal-equivalent round, etc. (formalized as Invariant checks in [17](17-invariants-and-acceptance-criteria.md)). If your own derivation of this fold produces a *different* but still fully-separated ordering (e.g. mirrored left/right at some branch), that is still a structurally valid bracket — there is more than one valid labeling convention, and matching a specific external reference tool's exact slot numbers byte-for-byte is a cosmetic goal, not a correctness requirement.

## §2. Placing entrants and BYEs

```
bracket_slots[i] = entrant_at_seed[ seeds(B)[i] ]   for i in 0..B-1
                    (null if no entrant exists at that seed number — a BYE)
```

Round-1 matches: for `i` in `0 .. B/2 − 1`: `player1 = bracket_slots[2i]`, `player2 = bracket_slots[2i+1]`.
- If either side is null → the match is a **BYE**: `status = 'skipped'`, and the real side (if any) automatically advances as the winner. If both sides are null (only possible with a very sparse/gappy seed list), the match never resolves and neither slot advances — a downstream match simply waits with a permanently-empty side.
- Otherwise → `status = 'pending'`, to be played normally.

Rounds 2 through the final start completely empty (`player1`/`player2` unset) and are filled in as earlier rounds resolve, via the progression links in §4. The number of rounds is `R = log2(B)`; round `r` has `B / 2^r` matches.

## §3. Same-group clash avoidance (best-effort)

If `group_origin` is present, the builder tries to avoid two entrants from the same Phase-1 group meeting in **round 1** (a rematch of two people who may have already played each other, and a wasted early elimination of two strong same-group entrants).

1. Define **seed bands**: consecutive seed pairs `{1,2}, {3,4}, {5,6}, ...`. Band membership for seed `s` is `⌈s/2⌉`.
2. For each round-1 match, if both sides are filled and share the same `group_origin`: look for another entrant *within the same seed band* (anywhere else in the bracket) to swap with one side of the clashing match.
3. Only accept a candidate swap if it does not **create** a new clash — i.e. neither (the candidate's original opponent vs. the entrant being moved in) nor (the clashing match's other original entrant vs. the candidate) would themselves share a `group_origin`.
4. Take the first valid candidate found; if none exists, leave the original clash in place.

This is explicitly **best-effort, not a guarantee** — with a sufficiently adversarial group composition (e.g. one group contributing far more than its "fair share" of a seed band), a same-group round-1 pairing can be structurally unavoidable and will remain. Do not build downstream logic that assumes round-1 is guaranteed clash-free.

## §4. Winner progression

```
match(round r, slot s)  →  next match (round r+1, slot ⌈s/2⌉)
                            filling position 1 if s is odd, position 2 if s is even
```

i.e. two sibling matches in one round always feed the same next-round match, one into each position, and which position is fully determined by whether the feeding slot number is odd or even. Wire this for every match in rounds `1 .. R−1`.

## §5. Optional 3rd-place match

If requested (`third_place_match: true`) and there are at least 2 rounds:
- Add **one extra match** at `round_no = R` (the same round number as the final) with `slot_no = 2` (the final itself is always `slot_no = 1` in its round).
- Every match in round `R−1` (the semifinal round) gets a **loser-progression link** to this match — the loser (not the winner) of each semifinal fills one of its two positions. This reuses the same "odd slot → position 1, even slot → position 2" rule as §4, applied to `loser_next_match_id` instead of `next_match_id`.
- This match is not itself linked forward — it decides places 3 and 4 directly (see [09-placement-resolution.md](09-placement-resolution.md)).

## Worked example — 5 real entrants, bracket size 8

Seeds 1–5 are real entrants (P1..P5); seeds 6, 7, 8 don't exist (max_seed = 5, so `B` = 8). `seeds(8) = [1,8,4,5,2,7,3,6]`.

| Slot (0-idx) | Seed | Entrant |
|---|---|---|
| 0 | 1 | P1 |
| 1 | 8 | — BYE |
| 2 | 4 | P4 |
| 3 | 5 | P5 |
| 4 | 2 | P2 |
| 5 | 7 | — BYE |
| 6 | 3 | P3 |
| 7 | 6 | — BYE |

Round 1 (4 matches): `P1 vs BYE` (skipped, P1 advances), `P4 vs P5` (real match), `P2 vs BYE` (skipped, P2 advances), `P3 vs BYE` (skipped, P3 advances). Only 1 of 4 round-1 matches is actually played.

Round 2 (2 matches): `P1 vs (winner of P4/P5)`, `P2 vs P3`.
Round 3 (final, 1 match): winners of round 2.

## Worked example — 6 real entrants, bracket size 8

Seeds 1–6 real (P1..P6), same `B=8` fold. Slot 7 (seed 6) is now real instead of a BYE.

Round 1: `P1 vs BYE` (skip), `P4 vs P5` (real), `P2 vs BYE` (skip), `P3 vs P6` (real) — 2 of 4 round-1 matches are played this time. As the field fills toward the next power of 2, byes shrink from the "outer" slots inward, following exactly the fold order — this is why the fold is computed once for the whole bracket size rather than per-round.

## What this file does not decide

Turning a completed bracket's match results into final place numbers (including the shared-placement rule for everyone eliminated before the final/3rd-place match) is [09-placement-resolution.md](09-placement-resolution.md), not this file — building the bracket and reading its outcome are deliberately separate concerns.

**Must satisfy:** see Invariants #13, #14 in [17-invariants-and-acceptance-criteria.md](17-invariants-and-acceptance-criteria.md).
