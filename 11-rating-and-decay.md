# 11 — Rating Engine, Decay & Derived Stats

An ELO-family rating system, applied once per completed tournament as a **batch** (not incrementally after each match), plus a scheduled decay for inactive participants and a handful of read-only derived career stats.

## §1. Expected score

```
P(A beats B) = 1 / (1 + 10 ^ ((R_B − R_A) / spread))
```

`spread` (default **150**) plays the role a traditional ELO system's "400" divisor plays — it controls how strongly a rating gap translates into win probability. A smaller spread makes rating gaps matter *more* (the favorite is expected to win more decisively at a given rating gap than in a spread=400 system).

## §2. K-factor (per-participant, per-tournament, additive)

Starting from a base value, add bonuses, then cap:

```
k = k_base                                    (default 16)
if age < 21 (age = tournament_year − birth_year, only if birth_year known):
    k += k_youth_u21                          (default 4)
if age < 16:
    k += k_youth_u16                          (default 4, additional — a <16 player gets BOTH bonuses)
if rated_matches < k_new_player_matches (default 30):
    k += k_new_player_bonus                   (default 4)
if comeback_matches_left > 0:
    k += k_comeback_bonus                     (default 4)
k = min(k, k_max)                             (default 32)
```

A brand-new, under-16 player returning from a long break could stack base(16) + u21(4) + u16(4) + new-player(4) + comeback(4) = 32, hitting the cap exactly — the cap exists so no combination of bonuses pushes a single result's impact unreasonably high.

## §3. Per-match delta

```
delta = K × (result − P_expected)
```

`result` is `1` for a win, `0` for a loss. Each side's `K` is computed independently (§2), so a big favorite and a big underdog in the same match can have different `K` values, and thus asymmetric-magnitude deltas even though their `P_expected` values are complementary (`P_B = 1 − P_A`).

## §4. Batch application to a completed tournament

Applied once, across every counted match in the tournament (see [04-lifecycle-and-state-machine.md](04-lifecycle-and-state-machine.md)'s note on not double-counting a `carry_over` match):

1. Exclude matches with `status` in `{walkover, skipped}` from the *rating* computation itself — a match that wasn't actually played contributes no rating signal. (Contrast with [12-standings-and-tiebreakers.md](12-standings-and-tiebreakers.md), where a walkover *does* count toward standings — the two systems intentionally treat walkovers differently.)
2. Exclude matches referencing a participant who isn't part of this rating run (shouldn't normally happen, but guard against it).
3. **Use each participant's frozen `seed_rating` for every match in the tournament, for both sides, not their live/current rating and not a running/sequential rating that updates match-by-match.** This is a deliberate "simultaneous" batch design: every match in the tournament is scored against the same starting-point ratings, so the order matches happen to be recorded in cannot bias the result, and mid-tournament rating drift from a *different* concurrent tournament can never leak in.
4. For each match: compute both sides' `K` (§2), both sides' `P_expected` (§1, symmetric), and both sides' `delta` (§3). Record a per-match breakdown for both participants (opponent id, opponent's `seed_rating`, expected score, result, delta) — this breakdown is what makes an exact revert possible later, and what powers "biggest upset win/loss" stats (§6).
5. **Sum** every match-delta for each participant (a participant with multiple matches in the tournament — i.e. every round-robin participant — accumulates across all of them), then round the **total** using half-away-from-zero rounding: `sign(total) × floor(|total| + 0.5)`. Round the summed total, not each individual match's delta — rounding per-match first and summing the rounded values can produce a different (usually off-by-one) final integer.
6. Apply: `rating += total_delta`, `rated_matches += matches_counted_this_tournament`, `last_played_at = tournament_date`, and decrement `comeback_matches_left` by the number of matches just played (floored at 0) if it was already positive.
7. Persist enough state to exactly reverse step 6 later (see §5).

### Worked reference example

Player A: rating 1510, `K_A = 16`. Player B: rating 1470, `K_B = 24` (B is younger/newer, hence the higher K). `spread = 150`.

```
P(A beats B) = 1 / (1 + 10^((1470−1510)/150)) = 1 / (1 + 10^(−0.2667)) ≈ 0.6538
P(B beats A) = 1 − 0.6538 = 0.3462
```

If A (the favorite) wins: `delta_A = 16 × (1 − 0.6538) ≈ +5.54 → rounds to +6`. `delta_B = 24 × (0 − 0.3462) ≈ −8.31 → rounds to −8`. **Result: A +6, B −8.**

If A loses instead (the upset): `delta_A = 16 × (0 − 0.6538) ≈ −10.46 → rounds to −10`. `delta_B = 24 × (1 − 0.3462) ≈ +15.69 → rounds to +16`. **Result: A −10, B +16.**

An implementer should reproduce this exact example (both outcomes) as a regression test before trusting a from-scratch implementation of §1–§3.

## §5. Reverting a tournament's rating impact

Because rating history is stored per-participant with `rating_before`/`rating_after`/`delta` plus a `pre_state` snapshot (see [03-data-model.md](03-data-model.md)'s `RatingHistory` entity), reverting is: for every affected participant, `rating = rating_before`, restore `last_played_at`/`comeback_matches_left`/`rated_matches` from the snapshot, then delete the history row(s). Reverting a batch that touched N participants must restore all N atomically — a partial revert leaves the field in a state no single "apply" or "revert" operation could have produced.

A **full recalculation** (rebuilding every participant's rating from scratch, e.g. after fixing a bug in the engine itself) is: reset every participant to their most recent non-tournament baseline rating (an "import" or initial-assignment history row — see the callout below), zero their counters, then replay every completed tournament in chronological order (`played_on` ascending, ties broken by completion time then id) via §4.

**Callout — every rating-bearing entity needs an explicit baseline row.** A full recalculation can only restore a participant to a sensible starting point if some `reason: import` (or equivalent "this is where their rating started, not derived from a tournament") history row exists for them. Any creation path that assigns a starting rating (manual entry, CSV import, API creation, demo/seed data) must write this baseline row at creation time — otherwise a later full recalculation has nothing to reset to and will silently fall back to the system default (e.g. 1500), discarding a deliberately-set starting rating. This applies identically to Pairs, whose baseline reason is "pair created," with the pair's initial rating set to the rounded average of its two members' ratings at the moment the pair was formed.

**Callout — editing a rating directly bypasses history.** If your implementation allows an admin to directly edit a participant's `rating` field (as opposed to it only ever changing via §4/§5), that edit must *also* write a history row, or the next full recalculation will silently revert it back to the last real baseline — a manual correction with no paper trail cannot survive a recalc.

## §6. Rating decay (inactivity)

Applied independently of tournament results — typically by a scheduled job, not by any user action.

```
months_inactive = whole months between last_played_at and current_date
if current_date < last_played_at (clock skew / bad data): decay = 0
if months_inactive < 12: decay = 0
else:
    decay = decay_first (default 40)
             + decay_step (default 20) × floor((months_inactive − 12) / 6)
```

I.e. no decay for the first year of inactivity; a flat 40-point hit at the 12-month mark; an additional 20 points for every full 6-month period beyond that (18mo → 60, 24mo → 80, 30mo → 100, ...).

## §7. Comeback bonus trigger

When a participant with `comeback_matches_left ≤ 0` and a known `last_played_at` enters a new tournament, and the gap since `last_played_at` exceeds a threshold (default **365 days**), set `comeback_matches_left = k_comeback_matches` (default **15**) *before* computing this tournament's K-factors (§2) — so the comeback bonus applies to this tournament and the next several, decrementing match-by-match (§4 step 6) until it reaches zero again.

## §8. Derived career stats (read-only, computed from match + rating history)

- **Win/loss record, win %**, **sets won/lost** — straightforward tallies over finished matches.
- **Current streak** — walk backward from the most recent match while the result type (win/loss) stays constant; report the type and length.
- **Recent form** — the last N results (commonly N=5), newest first.
- **Peak rating** — the highest `rating_after` ever recorded in history, with its date.
- **Best win** ("biggest upset win") — among matches this participant won, the one with the **lowest** `P_expected` (they were least likely to win it) — tie-break by higher `delta`, then earliest date.
- **Worst loss** ("biggest upset loss") — among matches this participant lost, the one with the **highest** `P_expected` (they were most likely to win it) — tie-break by more-negative `delta`, then earliest date.

**Must satisfy:** see Invariants #1–#7, #16, #23 in [17-invariants-and-acceptance-criteria.md](17-invariants-and-acceptance-criteria.md).
