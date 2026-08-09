# 03 — Data Model

This is a **reference** entity model, described abstractly (not tied to any particular database engine or ORM). An implementer may normalize, denormalize, or represent this differently in a different stack, as long as the relationships and invariants below still hold and the checklist in [17](17-invariants-and-acceptance-criteria.md) is satisfiable.

## Entities

### Player
Singles participant, persistent across tournaments.

| Field | Type | Notes |
|---|---|---|
| id | identifier | primary key |
| first_name, last_name | string | |
| slug | string | unique, URL-safe |
| rating | integer | current live rating, default 1500 |
| rated_matches | integer | count of matches that have contributed to this rating, default 0 |
| birth_year | integer, nullable | drives youth K-factor bonuses |
| gender | string, nullable | |
| last_played_at | datetime, nullable | most recent rated match date |
| is_active | boolean | default true |
| comeback_matches_left | integer | default 0; counts down as "comeback bonus" matches are consumed, see [11](11-rating-and-decay.md) |
| photo_url | string, nullable | |
| created_at, updated_at | datetime | |

### Pair
Doubles participant. Two Players, normalized (store the pair with the smaller-ID player first, or equivalent) to prevent a duplicate reversed-order row for the same two people.

| Field | Type | Notes |
|---|---|---|
| id | identifier | primary key |
| player1_id, player2_id | FK → Player | normalized order; unique together |
| name | string | display name |
| slug | string | unique |
| rating | integer | independent from either member's singles rating; initialized to the rounded average of both members' ratings at pair-creation time |
| rated_matches | integer | default 0 |
| last_played_at | datetime, nullable | |
| is_active | boolean | default true |
| comeback_matches_left | integer | default 0 |
| photo_url | string, nullable | |
| created_at, updated_at | datetime | |

### Series
| Field | Type | Notes |
|---|---|---|
| id | identifier | primary key |
| title | string | |
| slug | string | unique |
| status | enum | `active` \| other terminal states |
| starts_on, ends_on | date | |
| points_scheme | JSON | see [14](14-series-and-cups.md) — `{ by_place: {place: points, ...}, participation: points }` |
| best_n_results | integer, nullable | if set, only a Participant's top-N tournament results count toward Series standings |
| created_at, updated_at | datetime | |

### Tournament
| Field | Type | Notes |
|---|---|---|
| id | identifier | primary key |
| series_id | FK → Series, nullable | a doubles tournament cannot belong to a Series in the reference implementation |
| title | string | |
| slug | string | unique |
| status | enum | `draft` \| `seeding` \| `in_progress` \| `completed` \| `archived` — see [04](04-lifecycle-and-state-machine.md) |
| discipline | enum | `singles` \| `doubles` |
| config | JSON | see below and [02](02-tournament-formats.md) |
| venue | string, nullable | |
| played_on | date | |
| completed_at | datetime, nullable | |
| rating_applied | boolean | default false — guards against double-applying rating deltas |
| created_at, updated_at | datetime | |

### TournamentParticipant (a.k.a. "tournament_players")
The roster: who is entered in this Tournament, and their frozen seed rating.

| Field | Type | Notes |
|---|---|---|
| id | identifier | primary key |
| tournament_id | FK → Tournament | |
| participant_id | FK → Player or Pair | **polymorphic on `tournament.discipline`** — see the callout below |
| seed_rating | integer | default 1500 until snapshotted, see [04](04-lifecycle-and-state-machine.md) |
| final_place | integer, nullable | set once the tournament completes |
| final_place_shared | boolean | default false |
| series_points | integer, nullable | set once the tournament completes and belongs to a Series |
| status | enum | `active` \| `withdrawn` |

Unique constraint: `(tournament_id, participant_id)`.

### Phase
| Field | Type | Notes |
|---|---|---|
| id | identifier | primary key |
| tournament_id | FK → Tournament | |
| phase_no | integer | 1 or 2 |
| status | enum | `pending` \| `in_progress` \| `completed` |

### Unit
| Field | Type | Notes |
|---|---|---|
| id | identifier | primary key |
| phase_id | FK → Phase | |
| type | enum | `round_robin` \| `bracket` — **never** `group`; "group" is UI vocabulary for a `round_robin` unit, not a stored value |
| name | string | e.g. "Group A", "Final", "Final B" |
| config | JSON | `bracket_type`, `carry_over`, `third_place_match`, etc. — the Phase-2-unit-level slice of the config shown in [02](02-tournament-formats.md) |
| status | enum | `pending` \| `in_progress` \| `completed` |
| sort_order | integer | display/processing order among sibling units |

### UnitParticipant (a.k.a. "unit_players")
Which Participants belong to which Unit, and their seed position within it.

| Field | Type | Notes |
|---|---|---|
| id | identifier | primary key |
| unit_id | FK → Unit | |
| participant_id | FK → Player or Pair | polymorphic, same rule as TournamentParticipant |
| seed_position | integer | 1 = strongest; **may be sparse** (see [07](07-bracket-building.md) and [10](10-qualifier-seeding-two-phase.md)) — a missing seed number at some position is a valid state, not an error |

No `place` or `match_points` columns here by design — see the callout below.

### Match
| Field | Type | Notes |
|---|---|---|
| id | identifier | primary key |
| tournament_id | FK → Tournament | denormalized for query convenience |
| unit_id | FK → Unit | |
| round_no | integer | default 1 |
| slot_no | integer | default 1 |
| player1_id, player2_id | FK → Player/Pair, nullable | polymorphic; null = not yet filled (bracket) or BYE |
| winner_id | FK → Player/Pair, nullable | |
| sets_p1, sets_p2 | integer | default 0 |
| set_scores | string, nullable | canonical format `"11:7 9:11 ..."` — see [13](13-score-validation.md) |
| status | enum | `pending` \| `ready` \| `live` \| `finished` \| `walkover` \| `skipped` — see state notes below |
| table_no | integer, nullable | live/day-of-event table assignment |
| next_match_id | FK → Match, nullable, self | winner-progression target, see [07](07-bracket-building.md) |
| next_match_slot | integer, nullable | 1 or 2 — which side of the target match the winner fills |
| loser_next_match_id | FK → Match, nullable, self | loser-progression target (3rd-place match, or Classification-bracket consolation routing) |
| planned_order, planned_table_no, planned_time | integer/integer/datetime, nullable | live scheduling output, see [15](15-scheduling-and-live-queue.md) |
| live_since | datetime, nullable | when this match became `live` |

**Match status notes:**
- `pending` → not yet ready to play (bracket slot not yet filled by upstream progression).
- `ready` → both sides known, not yet assigned a table / not yet started.
- `live` → currently being played at an assigned table. A match becomes `live` when given a table assignment and reverts to `ready` (never back to `pending`) when unassigned or when its result is cleared.
- `finished` → played to completion, `winner_id` set.
- `walkover` → decided without play, `winner_id` set, counts toward standings/rating with special-cased point values (see [12](12-standings-and-tiebreakers.md), [11](11-rating-and-decay.md)).
- `skipped` → structurally unplayable (a round-1 BYE pairing, or a downstream Classification-bracket slot rendered unreachable). **A `skipped` match can still carry a real, non-null `winner_id`** if it was a one-real-Participant-vs-BYE match whose real side auto-advances — see [08](08-classification-bracket.md). Anywhere a check filters matches to "still undecided," use `status NOT IN (finished, walkover, skipped)`, not an allowlist — a skipped match with a winner is *decided*.

### RatingHistory
| Field | Type | Notes |
|---|---|---|
| id | identifier | primary key |
| player_id | FK → Player | (a parallel `PairRatingHistory` table/entity mirrors this exactly for Pairs, with `pair_id` and an extra `reason` value `pair_created`) |
| tournament_id | FK → Tournament, nullable | null for non-tournament reasons (e.g. `import`) |
| rating_before, rating_after | integer | |
| delta | integer | `rating_after - rating_before` |
| reason | enum | `tournament` \| `import` \| (Pairs only) `pair_created` |
| detail | JSON | per-match breakdown + a `pre_state` snapshot enabling exact revert — see [11](11-rating-and-decay.md) |
| created_at | datetime | |

## Relationships

```
Series 1───* Tournament
Tournament 1───* TournamentParticipant ───* Player | Pair   (polymorphic, see below)
Tournament 1───* Phase
Phase 1───* Unit
Unit 1───* UnitParticipant ───* Player | Pair                (polymorphic)
Unit 1───* Match
Match *───1 Player | Pair  (player1, player2, winner — all polymorphic)
Match 1───1 Match  (next_match_id, loser_next_match_id — self-referencing, forms the bracket progression graph)
Player 1───* RatingHistory
Pair 1───* PairRatingHistory
Pair *───2 Player  (player1_id, player2_id)
```

## The polymorphic participant callout

`TournamentParticipant.participant_id`, `UnitParticipant.participant_id`, and `Match.player1_id`/`player2_id`/`winner_id` hold either a Player id or a Pair id, depending on the owning Tournament's `discipline`. **Player ids and Pair ids are independent identifier spaces and can collide** (Player #7 and Pair #7 can both exist). Any query or join across these columns must additionally scope by the owning Tournament's `discipline`, or it will silently mix the two entity spaces. An implementer on a stack with real foreign keys should strongly consider either (a) two fully separate schemas/tables for singles vs. doubles tournaments, or (b) a discriminated union / sum type at the language level, rather than reproducing this untyped-polymorphic-FK pattern — it is called out here as a documented *source* pattern, not a recommended one.

No cross-entity foreign-key constraints are assumed to exist at the storage layer in the reference implementation (relationships are enforced in application code) — an implementer with real FK support should feel free to add them, except across the polymorphic columns above, which structurally can't be single-target FKs anyway.

## Why Unit standings aren't persisted

`UnitParticipant` intentionally has no `place` or `match_points` column. Standings ([12](12-standings-and-tiebreakers.md)) and bracket placements ([09](09-placement-resolution.md)) are **computed live** from Match rows every time they're needed, not persisted redundantly. This avoids a second source of truth that can silently drift from the actual match data (e.g. after a score correction or a match reset). An implementer may cache this computation (with invalidation keyed on the relevant Match/Unit rows changing) but should not treat "persist the standings table" as the default design.

## Tournament `config` JSON — full shape

```
config = {
  phases: 1 | 2,
  phase1: {
    type: 'round_robin' (default) | 'bracket',
    groups: integer (default 1),                    // round_robin only
    seeding: 'snake' | 'banded' | 'manual',          // round_robin only, groups > 1
    bracket_type: 'single_elim' (default) | 'classification',  // bracket only
    third_place_match: boolean                        // bracket + single_elim only
  },
  phase2: {                                           // present only when phases === 2
    units: [
      {
        type: 'round_robin' (default) | 'bracket',
        qualify_places: integer[],   // e.g. [1,2] = top 2 of each phase-1 group advance here
        carry_over: boolean,         // round_robin only
        bracket_type: 'single_elim' (default) | 'classification',
        third_place_match: boolean   // bracket + single_elim only
      },
      ...
    ]
  },
  tables_count: integer,   // live-day scheduling, see 15
  step_minutes: integer    // live-day scheduling, see 15
}
```

See [02](02-tournament-formats.md) for how each combination maps to a named format, and [10](10-qualifier-seeding-two-phase.md) for exactly how `qualify_places` is consumed.
