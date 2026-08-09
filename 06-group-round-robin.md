# 06 — Group / Round-Robin Scheduling

Generates a complete round-robin schedule for one Unit (one group) using the classic **circle method** (a.k.a. Berger tables). Produces every unordered pair exactly once, spread evenly across rounds.

## Algorithm

Input: an ordered list of participant ids for this group (order doesn't affect correctness, only which pairings happen in which round).

```
n = count(participant_ids)
if n < 2: return []           // nothing to schedule

if n is odd:
    participant_ids.append(BYE)     // synthetic placeholder, id = 0 / sentinel
    n += 1

num_rounds = n − 1
half = n / 2
positions = copy(participant_ids)   // positions[0] is fixed all tournament; positions[1..n-1] rotate

for round in 1..num_rounds:
    for i in 0..half-1:
        home = positions[i]
        away = positions[n-1-i]
        is_bye = (home == BYE) or (away == BYE)
        emit Match(round_no = round, slot_no = i+1,
                    player1_id = home, player2_id = away,
                    status = 'skipped' if is_bye else 'pending')

    // rotate for next round: position 0 stays fixed; every other position
    // shifts one step toward higher index, and whatever falls off the end
    // wraps around to position 1 (not position 0)
    last = positions[n-1]
    for i from n-1 down to 2:
        positions[i] = positions[i-1]
    positions[1] = last
```

This is the textbook circle method: position 0 is the pivot and never moves; all other positions rotate one step per round; round `r`'s pairings are position `i` vs position `n-1-i`. Because every non-pivot position eventually rotates through every non-pivot slot, and the pivot meets every other position exactly once across the `n-1` rounds, every unordered pair of the (possibly BYE-padded) field meets exactly once.

**Odd field handling:** the BYE is a synthetic (n+1)-th participant. Every round, exactly one real participant is paired against it; that Match is emitted as `status: 'skipped'` (never played — no result is needed or expected) and that participant effectively sits out that round. No participant sits out twice, and every participant sits out exactly once across the full schedule when the field is odd.

**Round-robin needs no seeding-aware pairing logic.** Because every pair meets exactly once regardless of who's "seed 1," there is no clash-avoidance concern within a group the way there is for a bracket ([07](07-bracket-building.md)) — seeding only matters *before* this step, in how participants were split into groups ([05](05-seeding-and-distribution.md)).

## Worked example — 5 participants (A, B, C, D, E)

Pad to 6 with BYE. `positions = [A, B, C, D, E, BYE]`, `half = 3`, `num_rounds = 5`.

| Round | Pairings (position i vs n-1-i) | Skipped (BYE) |
|---|---|---|
| 1 | A–BYE, B–E, C–D | A sits out |
| 2 | A–E, BYE–D, B–C | D sits out |
| 3 | A–D, E–C, BYE–B | B sits out |
| 4 | A–C, D–B, E–BYE | E sits out |
| 5 | A–B, C–BYE, D–E | C sits out |

Every one of the 10 unordered pairs among {A,B,C,D,E} appears exactly once across rounds 1–5; each participant sits out exactly one round.

## Worked example — 6 participants (A–F), no BYE needed

`positions = [A,B,C,D,E,F]`, `half=3`, `num_rounds=5`.

| Round | Pairings |
|---|---|
| 1 | A–F, B–E, C–D |
| 2 | A–E, F–D, B–C |
| 3 | A–D, E–C, F–B |
| 4 | A–C, D–B, E–F |
| 5 | A–B, C–F, D–E |

All 15 pairs among 6 participants covered exactly once in 5 rounds, 3 matches per round, no byes.

Feed the resulting Match list into [12-standings-and-tiebreakers.md](12-standings-and-tiebreakers.md) once results are recorded.
