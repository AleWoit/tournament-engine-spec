# 10 — Qualifier Seeding for Two-Phase Tournaments

When Phase 1 is round-robin groups and Phase 2 has a bracket Final ([02](02-tournament-formats.md), formats 6 and 8), the qualifiers gathered from every Phase-1 group need to be converted into a single seed-ordered list before [07-bracket-building.md](07-bracket-building.md) can build the Final. This is where that ordering comes from — and it is *not* simply "sort everyone by group standing" (see §3 for why).

## Why this needs its own algorithm

Naively seeding a Final by flattening groups (all group winners, then all runners-up, etc. — see §3) is *acceptable* but throws away useful information: it doesn't try to keep group winners apart from each other in round 1, nor does it try to avoid pairing a group's own winner against its own runner-up in round 1 (a rematch of two people from the same group, right after they finished 1–2 in that same group). §1's algorithm fixes this for the common case; §2 generalizes it.

## §1. The winner/runner-up adjacent-pair convention (top-2 qualifiers, power-of-2 group count)

Applies **only** when all of the following hold:
- `qualify_places`, sorted, is exactly `[1, 2]` (top 2 from each group advance).
- Group count `G ≥ 2` and `G` is a power of 2.
- Every one of the `G` groups actually produced both a 1st- and 2nd-place qualifier (no group had, say, a withdrawal that left it without a real runner-up).

If all hold:

```
winner[i]   = group i's 1st-place qualifier      (i = 1..G, in group order)
runnerup[i] = group i's 2nd-place qualifier

adjacent_partner(i) = i+1  if i is odd
                       i−1  if i is even            (pairs groups (1,2), (3,4), (5,6), ...)

seed[i]           = winner[i]                         for i = 1..G
seed[2G + 1 − i]  = runnerup[ adjacent_partner(i) ]    for i = 1..G
```

Then compact into dense 1-indexed `seed_position`s in ascending order of the raw seed number above (there are no gaps in this particular branch — every group contributed both qualifiers by precondition).

**Why this works:** feed the result into [07](07-bracket-building.md)'s fold, and round-1 opponents are always the pair of seed numbers `(i, 2G+1−i)` (this falls straight out of the fold construction — every top-level pairing sums to `bracket_size + 1`). Since seed `i` holds group `i`'s **winner** and seed `2G+1−i` holds a **different** group's runner-up (its "adjacent partner," never its own), this guarantees: (a) no group's winner meets its own runner-up in round 1, and (b) all group winners are kept apart from each other until round 2 or later (round 1 is always winner-vs-someone-else's-runner-up, never winner-vs-winner).

**Worked example, G = 4 groups, top-2 each (W1..W4 = winners, R1..R4 = runners-up):**

```
seed 1 = W1        seed 5 = R3   (adjacent_partner(4)=3 → group 4's slot pairs with group 3's runner-up)
seed 2 = W2        seed 6 = R4   (adjacent_partner(3)=4)
seed 3 = W3        seed 7 = R1   (adjacent_partner(2)=1)
seed 4 = W4        seed 8 = R2   (adjacent_partner(1)=2)
```

Feeding this 8-seed list into [07](07-bracket-building.md)'s fold (`seeds(8) = [1,8,4,5,2,7,3,6]`) gives round-1 pairings by seed number `{1,8}, {4,5}, {2,7}, {3,6}` → **W1 vs R2, W4 vs R3, W2 vs R1, W3 vs R4**. Every winner faces a runner-up from a different group; no self-group rematch.

## §2. Generalized tier-fold (any consecutive-place run, any group count ≥ 2)

Handles cases §1 doesn't: more than 2 qualifiers per group (e.g. `qualify_places: [1,2,3,4]`), a non-power-of-2 group count, or a run that doesn't start at place 1 (e.g. `[3,4]` for a "Final B" consolation ladder — see [02](02-tournament-formats.md) format 8).

**Precondition:** `qualify_places`, sorted and de-duplicated, must be a run of **consecutive integers** (`[1,2]`, `[3,4]`, `[2,3,4,5]`, etc. — not `[1,3]`). If it isn't, this method doesn't apply — fall through to §3.

Number each qualifying place as a **tier** `t = 0, 1, 2, ...` (tier 0 = the best/lowest-numbered place in the run). For each tier, for each group `i = 1..G` (1-indexed):

```
if group i has no qualifier at this tier's place: leave this raw seed number unassigned (a gap — see the callout below)

if G is even:
    raw = i                                    if t == 0
    raw = (t+1)×G + 1 − adjacent_partner(i)    if t ≥ 1
        (adjacent_partner as in §1 — re-derived fresh each tier, not chained pairwise)

if G is odd:  (no adjacent-pair structure available — straight reversal instead)
    raw = t×G + i          if t is even
    raw = (t+1)×G + 1 − i  if t is odd
```

Place the qualifier at raw seed number `raw` (do **not** compact/renumber — see the callout below). Setting `t=0` in the even-`G` branch reproduces exactly §1's `winner[i]`, and `t=1` reproduces exactly §1's `runnerup[adjacent_partner(i)]` — §1 is a special case of this general rule, not a separate algorithm.

**Confidence note:** the even-`G` branch and the `G = 3` odd case have been independently verified (by hand, against real tournament outcomes). The odd-`G` formula for `G > 3` is an extrapolation of the same pattern and has **not** been independently reconfirmed — treat it as lower-confidence; if you're implementing this for a real tournament with an odd group count greater than 3, verify the resulting bracket by hand before trusting it blindly.

**Worked example, G = 3 (odd), top-2 each:**
```
t=0 (even): raw = i        → seed1=W1(group1 winner), seed2=W2, seed3=W3
t=1 (odd):  raw = 2×3+1−i = 7−i  → seed6=R1(group1 runnerup), seed5=R2, seed4=R3
```
Result: seeds `1..6 = [W1, W2, W3, R3, R2, R1]`. Bracket size for 6 real entrants → `B=8` ([07](07-bracket-building.md)); round 1 pairs seed `{1,8}` (`W1` vs a BYE, since seed 8 doesn't exist), `{4,5}` (`R3` vs `R2` — two different groups' runners-up), `{2,7}` (`W2` vs a BYE), `{3,6}` (`W3` vs `R1`). No group's winner faces its own runner-up.

### Callout: raw seed numbers are not guaranteed dense

A group missing a qualifier at some tier (e.g. a group of only 3 players can't supply a 4th-place qualifier for a `qualify_places: [1,2,3,4]` Final) leaves a **gap** in the raw numbering — the gap is not compacted or renumbered away. This is deliberate and matches how [07-bracket-building.md](07-bracket-building.md) already expects sparse seed numbers: it looks entrants up *by seed number value*, and treats "no entrant at this seed number" exactly like a BYE. Any reimplementation of the qualifier seeder must preserve this — do not "helpfully" compact the seed list, or you will break the bracket-size derivation (`B` is based on the *highest* seed number present, so a compacted list changes `B` and silently changes the whole bracket shape).

## §3. Fallback: flatten by place, then rating

Used whenever §1 doesn't apply and §2's consecutive-run precondition fails (e.g. `qualify_places: [1,3]`, or an irregular combination). Flatten every qualifier from every group into one list, sorted by:

1. `group_place` ascending (every group's 1st-place finisher, across *all* groups, ranks above every group's 2nd-place finisher, across all groups — this is the key property: a weak group's 4th-place finisher can never outrank a strong group's 2nd-place finisher).
2. Tie → `match_points` (their group standing points) descending.
3. Tie → `seed_rating` descending.
4. Tie → `participant_id` ascending (final deterministic tiebreak).

Assign dense `seed_position = 1, 2, 3, ...` in that sorted order — no gaps here, since this method doesn't rely on the fold-pairing trick §1/§2 use.

## §4. Round-robin Finals: group-major flatten

When the Phase-2 Final itself is `round_robin` (not `bracket`), there's no fold-pairing concern to protect (round-robin plays everyone against everyone regardless of seed order) — just flatten qualifiers group-by-group, in group order, and within each group in already-place-ascending order, assigning `seed_position = 1, 2, 3, ...` sequentially. This ordering only matters for display/tiebreak-fallback purposes in the resulting round-robin ([12-standings-and-tiebreakers.md](12-standings-and-tiebreakers.md)), not for pairing — see [06-group-round-robin.md](06-group-round-robin.md), which pairs purely by position, not by seed strength.

**Must satisfy:** see Invariant #26 in [17-invariants-and-acceptance-criteria.md](17-invariants-and-acceptance-criteria.md).
