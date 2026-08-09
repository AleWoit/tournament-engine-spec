# 05 — Seeding and Distribution

Turns a tournament's roster into a rank-ordered list, then (for multi-group formats) splits that list across N groups by one of three methods. All of this happens once, at `seeding → in_progress` (see [04](04-lifecycle-and-state-machine.md)), using each Participant's frozen `seed_rating`.

## 1. Canonical sort order

Every seeding method starts from the same stable sort. Given the roster, sort by, in order:

1. `seed_rating` **descending** (higher rating ranks first).
2. Tie → `rated_matches` **ascending** (fewer rated matches ranks *better* at equal rating — a newer, less-proven Participant is nudged slightly ahead of an established Participant sitting at the same number, on the reasoning that an established rating at that number is more "trustworthy" and shouldn't be assumed to be under-rated).
3. Tie → `last_name` alphabetical ascending (final deterministic tiebreak).

Missing/null fields default to `0` (numeric) or empty string (name) for sorting purposes only.

## 2. Snake distribution (`seeding: 'snake'`)

Boustrophedon ("snake draft") distribution across `groups` targets, preserving overall balance — group 1 doesn't get all the top seeds.

```
direction = +1
group_index = 0
for each participant, in canonical sort order:
    assign participant to groups[group_index]
    next_index = group_index + direction
    if next_index is out of range [0, groups):
        direction = -direction        // reverse, but do NOT move group_index this step
    else:
        group_index = next_index
```

Note the boundary behavior precisely: when the direction reverses, the **same** group receives two consecutive participants — the last of one sweep and the first of the reversed sweep. This is the standard snake-draft "double up at the turn."

**Worked example — 8 participants (seeds 1–8) into 2 groups:**

| Seed assigned | Group before | next_index | In range? | Group after (for next seed) | Direction after |
|---|---|---|---|---|---|
| 1 | 0 (G1) | 1 | yes | 1 | +1 |
| 2 | 1 (G2) | 2 | **no** | 1 (unchanged) | flips to −1 |
| 3 | 1 (G2) | 0 | yes | 0 | −1 |
| 4 | 0 (G1) | −1 | **no** | 0 (unchanged) | flips to +1 |
| 5 | 0 (G1) | 1 | yes | 1 | +1 |
| 6 | 1 (G2) | 2 | **no** | 1 (unchanged) | flips to −1 |
| 7 | 1 (G2) | 0 | yes | 0 | −1 |
| 8 | 0 (G1) | −1 | **no** | 0 (unchanged) | flips to +1 |

Result: **G1 = {1, 4, 5, 8}**, **G2 = {2, 3, 6, 7}** — the standard snake-draft pattern. The detail most likely to be implemented wrong is the "on reversal, stay at the same group index for the next assignment" rule (the natural-but-wrong instinct is to always advance to a new group); verify any reimplementation against this exact table before trusting it for 3+ groups.

Groups < 1 → no groups produced. Empty roster → all groups empty (valid, not an error).

## 3. Banded distribution (`seeding: 'banded'`)

Sequential contiguous blocks — produces strength **tiers**, not balanced parallel groups.

```
base_size = floor(count / groups)
remainder = count mod groups
offset = 0
for g in 0..groups-1:
    size = base_size + (1 if g < remainder else 0)
    groups[g] = participants[offset .. offset+size)
    offset += size
```

Earlier groups (lower index, i.e. Group 1) absorb the extra participant(s) when the field doesn't divide evenly. Since input is already sorted strongest-first, Group 1 is always the strongest band, Group 2 the next, and so on — this is what makes "banded" mean "tiers/divisions" rather than "parallel groups," and it's exactly the property [09-placement-resolution.md](09-placement-resolution.md) relies on when it ranks every Group 1 finisher above every Group 2 finisher.

## 4. Manual distribution (`seeding: 'manual'`)

Pure pass-through: the caller supplies the group assignment directly (e.g. from a UI where an organizer drags participants into groups by hand); this method does not compute anything, it just validates and stores what it's given. **There is no meaningful "sort order" applied here** — the canonical sort in §1 is not used for manual assignment, since the whole point is that a human overrode automatic ordering.

**Integration pitfall:** because this method needs an explicit payload (which participant goes in which group), a caller that requests `manual` seeding but doesn't supply an assignment has nothing to fall back on automatically — the seeding step should reject the request rather than silently substituting `snake` or any other method (see [04](04-lifecycle-and-state-machine.md)'s note on this same pitfall).

If a UI offers a live preview of manual seeding before it's committed, that preview must reimplement §1–§3 identically (same sort order, same snake/banded distribution math) — any divergence between a preview and the server-side seeder will show organizers one grouping and then silently commit a different one.

## Single-group / standalone-bracket case

When `groups == 1` (or the format is a standalone bracket, which is structurally "one group of everyone"), distribution is trivial: the canonical sort order from §1 *is* the seed order, position 1..N. No snake/banded/manual branching applies — feed this list straight into [06](06-group-round-robin.md) or [07](07-bracket-building.md)/[08](08-classification-bracket.md).
