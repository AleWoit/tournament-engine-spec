# 12 — Group Standings & Tiebreakers

Turns a round-robin Unit's match results into a ranked table, using an ITTF-style cascading tiebreak. Computed live from Match rows every time it's needed (see [03-data-model.md](03-data-model.md)'s note on why this isn't persisted).

## §1. Match points

Only matches with `status` in `{finished, walkover}` count (a `pending`/`skipped`/`live` match contributes nothing yet):

```
POINTS_WIN     = 2   (awarded to the winner, whether finished or walkover)
POINTS_LOSS    = 1   (awarded to the loser of a normally-finished match)
POINTS_WO_LOSS = 0   (awarded to the defaulting side of a walkover — a walkover loss is worse than a played loss)
```

This is a deliberate asymmetry from [11-rating-and-decay.md](11-rating-and-decay.md): a walkover *does* count for standings purposes (both a win credit for the winner and a reduced-but-nonzero-for-winner / zero-for-loser point split), even though it's excluded from the rating computation entirely.

## §2. Set and point ratios

For each participant, accumulate `sets_won`/`sets_lost` (from each match's set score) and `points_won`/`points_lost` (from parsing each match's set-score string, see [13-score-validation.md](13-score-validation.md), and summing the raw point values across all sets).

```
sets_ratio   = sets_won / sets_lost     if sets_lost > 0
             = UNDEFEATED_SENTINEL      if sets_lost == 0 and sets_won > 0
             = 0                        if sets_won == 0 and sets_lost == 0  (no matches played)

points_ratio = points_won / points_lost   (same sentinel rule)
```

**Use a finite sentinel value (e.g. `999.0`), never mathematical infinity or NaN, for the zero-losses case.** This is not a cosmetic choice: many common data-interchange formats (JSON among them) either reject `Infinity`/`NaN` outright or silently coerce them to `null`/`0` on serialization, which would corrupt the standings table for the single most notable participant in the group — the one who hasn't dropped a set. Pick a sentinel comfortably larger than any ratio that could occur from real data, and keep it consistent across every ratio field.

## §3. Sort and tiebreak

1. Primary sort: `match_points` descending.
2. Group participants with identical `match_points` into tie clusters. Singleton clusters (score unique to the group) are placed directly, no further work needed.
3. For each cluster of 2+ tied participants, resolve via the cascading tiebreak below. **Every step below re-computes its comparison value using only the matches played among the *currently tied subset*** (mutual results) — not the whole group's stats:
   a. **Mutual match points**: recompute win/loss points using only matches among the tied participants. If this separates the cluster into 2+ distinct point values, split into sub-clusters accordingly (highest mutual points first) and **recurse the entire tiebreak procedure independently on each sub-cluster** — a sub-cluster may itself still be tied and need further resolution, and that further resolution again starts from mutual-match-points within the newly narrowed group, not from where the parent cluster left off.
   b. If mutual match points don't separate everyone: try **mutual sets ratio** (same ratio formula as §2, computed only over the mutual matches).
   c. If that still doesn't separate everyone, **and every mutual match between the still-tied participants has a recorded set-score string** (not just a win/loss result — see [13](13-score-validation.md)): try **mutual points ratio**.
   d. If participants remain tied after all of the above: fall back to `seed_rating` descending, and flag these participants as "tie broken by rating" in the output (a UI-relevant signal — this is a genuinely arbitrary-feeling tiebreak and worth surfacing, not silently applying).
4. Assign final `place` 1..N in the resulting order.

**Full cascade, summarized:** overall match points → (within a tie) mutual match points → mutual sets ratio → mutual points ratio (only if fully scored) → seed rating (flagged as arbitrary).

## Worked example — 4-player group, a 3-way tie resolved by mutual sets ratio

Results (best-of-5, `finished` only): A beat everyone (A beat B, A beat C, A beat D) — a clean win-cycle among the other three: B beat C, C beat D, D beat B.

Match points: A = 2+2+2 = **6** (placed directly, no tie). B = loss-to-A(1) + win-over-C(2) + loss-to-D(1) = **4**. C = loss-to-A(1) + loss-to-B(1) + win-over-D(2) = **4**. D = loss-to-A(1) + win-over-B(2) + loss-to-C(1) = **4**. B, C, and D are tied at 4 — take the tied trio {B, C, D}:

- Mutual matches among {B,C,D} only: B beat C, B lost to D, C beat D.
- Mutual match points: B = win(2)+loss(1) = 3. C = loss(1)+win(2) = 3. D = win(2)+loss(1) = 3. **Still tied** — a 3-cycle (B beat C, C beat D, D beat B... check: actually stated B beat C, C beat D, and B lost to D means D beat B — so it's a rock-paper-scissors cycle B>C>D>B) always produces an equal 3-way mutual-points tie by construction, which is exactly the case this next step exists for.
- Mutual sets ratio (using only the B-vs-C, C-vs-D, D-vs-B matches' set counts): compute each participant's sets won/lost across just those two matches, form the ratio, and rank descending. Whichever of the three has the best sets differential in their two mutual matches ranks highest, and so on — this is what finally breaks a perfect win-cycle tie, since it's essentially always possible for the margins to differ even when the win/loss pattern is perfectly circular.

This example illustrates why the cascade needs *both* a match-points step and a sets-ratio step: a win/loss cycle is a real, not-even-rare occurrence in round-robin play, and it is mathematically impossible for mutual match points alone to ever resolve it.

**Must satisfy:** see Invariants #8–#12 in [17-invariants-and-acceptance-criteria.md](17-invariants-and-acceptance-criteria.md).
