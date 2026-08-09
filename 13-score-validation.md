# 13 — Match Score Validation

Table-tennis scoring rules, plus the two textual score-string formats used at different points in the system and the hazard of mixing them up.

## §1. Legal set score

A single set's score `(winner_score, loser_score)` is legal iff:

```
winner_score > loser_score, AND (
    (winner_score == 11 AND loser_score <= 9)          // straightforward 11-point win
    OR
    (winner_score >= 12 AND winner_score - loser_score == 2)   // deuce: win by exactly 2, past 10-10
)
```

I.e. first to 11 wins outright if the opponent has 9 or fewer; at 10–10 or beyond, the set continues until one side leads by exactly 2 (12–10, 13–11, 14–12, ...). A score like `12:9` (margin of 3 with the loser under 10) is illegal — that situation can't arise from real play. A score like `11:10` is illegal (margin of only 1 past a 10-10 line — the set must continue).

## §2. Legal match score

Given a configured `best_of` (default 5, must be odd):

```
sets_to_win = ceil(best_of / 2)
```

1. The declared match winner's set count must equal exactly `sets_to_win` — not more (the match would have ended already) and not less.
2. The declared match loser's set count must be strictly less than `sets_to_win`.
3. Total sets played (`sets_won + sets_lost`) must be between `sets_to_win` (a clean sweep) and `best_of` (every possible set played) inclusive.
4. If a full set-by-set score string is supplied (§3), it must be internally consistent: the number of sets it lists must equal the total from step 3, the win/loss count recomputed from it must match the declared set counts from steps 1–2, and **every individual set score in it must independently pass §1's legality check**.
5. The declared winner id must actually be one of the two match participants.

Any violation should be reported with a specific, distinct error condition per rule (invalid set count, sets/score mismatch, an individual illegal set score, an unknown winner id) rather than one generic "invalid match" error — this makes it possible for a UI to point at exactly what's wrong.

## §3. Two textual score-string formats — do not cross-feed

Two different compact representations of a set-by-set score exist, used at different points, and **a string in one format must never be parsed by the other format's parser** — they are not distinguishable by pattern alone in every case, so a wrong-parser mistake fails silently rather than throwing.

**Canonical format** (the one actually stored, e.g. in the `Match.set_scores` field): space-separated `"winner:loser"` pairs, one per set, always from the perspective of whoever is listed as player 1 in that particular match: `"11:7 9:11 11:8 11:5"`.

**Shorthand format** (an input-boundary convenience, e.g. for fast manual entry): space-separated single signed numbers, one per set, always from **player 1's perspective, magnitude = the *loser's* score of that set**:

```
positive N  → player 1 won this set. If N >= 10, player 1 scored (N + 2) — i.e. a deuce set where the loser got N.
                                       Otherwise player 1 scored 11.
negative N  → player 1 lost this set. Same magnitude/deuce rule, but scores are attributed to player 2 as the winner.
```

Example: shorthand `"7 -9"` (player 1 won set 1 by 11–7, then lost set 2 by 9–11) expands to canonical `"11:7 9:11"`. Shorthand `"11 -12"` (player 1 won a deuce set 13–11, then lost a deuce set 10–12) expands to canonical `"13:11 10:12"`.

**The hazard, concretely:** feed the canonical string `"9:11"` (a set player 1 lost 9–11) into a *shorthand* parser, and it will misread the leading digits as the shorthand token `+9` (a set player 1 supposedly *won*, 11-7-equivalent) — silently flipping a loss into a win. This is exactly backwards and produces a completely wrong, but structurally still-"valid"-looking, result. Keep the two parsers, and the code paths that call each, clearly separated; a shorthand parser should only ever be invoked at genuine input boundaries (a form field, an import row) that are documented to use shorthand, never on a value already read back out of storage.

**Must satisfy:** see Invariant #17 in [17-invariants-and-acceptance-criteria.md](17-invariants-and-acceptance-criteria.md).
