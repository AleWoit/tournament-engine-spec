# 14 — Series & Cups

A Series (see [01-glossary.md](01-glossary.md), [03-data-model.md](03-data-model.md)) awards its own points per tournament placement, independent of rating and independent of in-tournament match points, then ranks participants across the whole Series.

## §1. Points scheme

A scheme is a sparse lookup table plus a flat bonus:

```
scheme = {
  by_place: { place_number: points, ... },   // sparse — need not list every place
  participation: points                       // flat bonus, added for every placement, if present
}
```

**Lookup rule for a given finishing `place`:** find the **largest key in `by_place` that is ≤ `place`**, and use its value as the base points. This lets a scheme define points at a handful of breakpoints and have every place in between inherit the same value as the breakpoint just above it, rather than requiring an entry for every single place number.

```
compute_points(place, scheme):
    base = 0
    for key in by_place, sorted descending:
        if key <= place:
            base = by_place[key]
            break
    return base + (scheme.participation or 0)
```

**Worked example:** `by_place = {1: 100, 3: 50, 5: 30, 9: 25, 13: 18}`, `participation = 5`.

| Place | Base (largest key ≤ place) | + participation | Total |
|---|---|---|---|
| 1 | 100 (key 1) | +5 | 105 |
| 2 | 100 (key 1 — no key at exactly 2, falls through to 1) | +5 | 105 |
| 4 | 50 (key 3) | +5 | 55 |
| 8 | 30 (key 5) | +5 | 35 |
| 20 | 18 (key 13, the largest key that's still ≤ 20) | +5 | 23 |

A human-readable "breakdown" view of a scheme can be produced by walking `by_place` ascending and, for each key, reporting the place range it covers (`[key, next_key − 1]`, or open-ended for the last/highest key) alongside its point value plus participation — useful for displaying "how points work" to organizers without exposing the raw lookup table.

## §2. Series standings

For each participant who has at least one placement in a `completed`/`archived` tournament belonging to the Series:

1. Gather their `tournament_points` (the per-tournament total from §1) and `places` (their raw finishing place) from every qualifying tournament.
2. If the Series has a `best_n_results` cap: sort `tournament_points` descending and keep only the top N — points from tournaments beyond the cap don't count toward the total (but see the note below about what still uses the *uncapped* list).
3. `total_points` = sum of the (possibly capped) `tournament_points`.
4. `first_places` = count of `1` in the participant's **uncapped** `places` list. `second_places` = count of `2`, same uncapped list. (These counters intentionally use the full history, not just the best-N tournaments that fed `total_points` — a participant's 1st-place finishes should count as tiebreak evidence even if that particular tournament's points happened to be capped out of the total.)
5. Sort the Series standings by: `total_points` descending → `first_places` descending → `second_places` descending → current rating descending.
6. Assign `place` 1..N.

This "most-medals-as-tiebreak" ordering means a participant who won fewer total points but has more 1st-place finishes than a rival with the same points total ranks above them — worth calling out explicitly since it's not the only reasonable tiebreak convention, and an implementer should confirm this is the desired one before assuming it.
