# 02 — Tournament Formats

This is the spine document. There is no single "format" enum field in the data model — a format is the *combination* of a handful of independent config knobs (see [03-data-model.md](03-data-model.md) for the full JSON shape). This file lists every combination that is meaningful, what it structurally means, and which other files implement its mechanics.

## The config knobs that define a format

```
config.phases              1 | 2
config.phase1.type         'round_robin' | 'bracket'
config.phase1.groups       integer ≥ 1        (round_robin only)
config.phase1.seeding      'snake' | 'banded' | 'manual'   (round_robin only, groups > 1)
config.phase1.bracket_type 'single_elim' | 'classification' (bracket only)
config.phase1.third_place_match  boolean       (single_elim only)
config.phase2.units[]      array of Final configs, each with:
  .type                    'round_robin' | 'bracket'
  .qualify_places          int[] — which Phase-1 finishing places feed this Final
  .carry_over              boolean  (round_robin Finals only)
  .bracket_type            'single_elim' | 'classification'  (bracket Finals only)
  .third_place_match       boolean  (single_elim Finals only)
```

**Hard constraint:** if `phase1.type == 'bracket'`, then `phases` must be `1`. A standalone bracket already produces a complete ranking of every entrant (via [07](07-bracket-building.md) + [09](09-placement-resolution.md), or completely via [08](08-classification-bracket.md)) — there is nothing left for a second phase to qualify into.

## The format matrix

| # | Format | Config shape | Mechanics |
|---|---|---|---|
| 1 | **Single round-robin** | `phases:1, phase1:{type:'round_robin', groups:1}` | Everyone in one group, one round-robin schedule, final standings = group standings directly. → [06](06-group-round-robin.md), [12](12-standings-and-tiebreakers.md) |
| 2 | **Multiple independent groups, no playoff** | `phases:1, phase1:{groups:N>1, seeding:'snake'\|'manual'}` | Field split into N parallel round-robins that never play each other. Each group's own 1st place is reported as overall place 1 (place numbers are *not* made globally unique across groups — this is intentional, see [09](09-placement-resolution.md)). | → [05](05-seeding-and-distribution.md), [06](06-group-round-robin.md), [09](09-placement-resolution.md) |
| 3 | **Banded multi-group (tiers/divisions)** | `phases:1, phase1:{groups:N>1, seeding:'banded'}` | Field split into contiguous strength bands — Group 1 is the strongest division, Group 2 the next, etc. Every player in Group 1 outranks every player in Group 2 in the final standings, regardless of points. → [05](05-seeding-and-distribution.md), [09](09-placement-resolution.md) |
| 4 | **Standalone single-elimination bracket** | `phases:1, phase1:{type:'bracket', bracket_type:'single_elim'}` | Straight knockout from the full seeded field. Optionally decides 3rd place. Everyone below the semifinals shares tiered placements. → [07](07-bracket-building.md), [09](09-placement-resolution.md) |
| 5 | **Standalone classification bracket** | `phases:1, phase1:{type:'bracket', bracket_type:'classification'}` | "Play every place" knockout — every entrant gets a unique, fully-earned final place, no sharing. → [08](08-classification-bracket.md), [09](09-placement-resolution.md) |
| 6 | **Groups + single-elimination final** | `phases:2, phase1:{type:'round_robin', groups:N}, phase2.units:[{type:'bracket', bracket_type:'single_elim', qualify_places:[...]}]` | Classic "group stage then knockout." Top-K of each group advance into one seeded bracket. → [06](06-group-round-robin.md), [10](10-qualifier-seeding-two-phase.md), [07](07-bracket-building.md), [09](09-placement-resolution.md) |
| 7 | **Groups + round-robin final (with optional carry-over)** | `phases:2, phase2.units:[{type:'round_robin', carry_over:true\|false, qualify_places:[...]}]` | Qualifiers from all groups play one more round-robin. `carry_over:true` reuses a Phase-1 result instead of replaying it, for two qualifiers who already met in the same Phase-1 group. → [06](06-group-round-robin.md), [10](10-qualifier-seeding-two-phase.md), [12](12-standings-and-tiebreakers.md) |
| 8 | **Multi-final "consolation ladder" tournaments** | `phases:2, phase2.units:[{qualify_places:[1,2]}, {qualify_places:[3,4]}, {qualify_places:[5,6]}, ...]` | Several independently-seeded Finals run in parallel — Final A for the top finishers, Final B for the next band, etc. Each is built exactly like format 6 or 7, and overall placement stacks the Finals sequentially (Final A's places 1..k, then Final B's places k+1..k+m, ...). → same as 6/7, plus [09](09-placement-resolution.md)'s two-phase offsetting rule |

## Reading a format off the config, worked

`{phases:1, phase1:{type:'round_robin', groups:4, seeding:'snake'}}` → format 2. Build: [05](05-seeding-and-distribution.md) snake-splits the field into 4 groups → [06](06-group-round-robin.md) schedules each group → [12](12-standings-and-tiebreakers.md) ranks each group → [09](09-placement-resolution.md) reports each group's own standing position as `final_place`, unshared across groups.

`{phases:2, phase1:{type:'round_robin', groups:4, seeding:'snake'}, phase2:{units:[{type:'bracket', bracket_type:'single_elim', qualify_places:[1,2], third_place_match:true}]}}` → format 6. Build phase 1 as above, wait for all 4 groups to complete, then [10](10-qualifier-seeding-two-phase.md) gathers the 1st- and 2nd-place finisher of each of the 4 groups (8 qualifiers), seeds them, and [07](07-bracket-building.md) builds an 8-slot single-elimination bracket with a 3rd-place match. [09](09-placement-resolution.md) assigns places 1–8 to the bracket's outcome, then places 9+ to the non-qualifying group participants ordered by their group standing.

`{phases:1, phase1:{type:'bracket', bracket_type:'classification'}}` → format 5. The entire field goes straight into [08](08-classification-bracket.md); every place from 1 to N is decided by a real match; [09](09-placement-resolution.md) reads placements directly off the bracket with no further computation needed.

## Discipline (singles vs. doubles)

Every format above works identically for `discipline: singles` (Participants = Players) or `discipline: doubles` (Participants = Pairs) — the structural algorithms never care which. The only difference is which entity type populates rosters, seeding inputs, and rating updates. See [11](11-rating-and-decay.md) for the one wrinkle specific to Pairs (independent Pair rating, seeded from member average at creation).

## Deliberately unsupported format ideas (called out so an implementer doesn't accidentally "helpfully" add ambiguity)

- **Double-elimination** (winners/losers bracket with a grand final) is not one of the supported formats. A Classification bracket ([08](08-classification-bracket.md)) achieves the more general goal (every place decided) with a single, uniform structure; double-elimination was deliberately not built as a separate format.
- **Swiss-system pairing** is not supported. Round-robin ([06](06-group-round-robin.md)) is used for "everyone plays everyone," and brackets for knockout; there is no dynamic pairing-by-current-score format.
- A **third top-level bracket Track** (beyond "main" and "secondary") is never created — see [08](08-classification-bracket.md)'s Track rules. Deeper nested consolation sections stay visually inside one of the two tracks.
