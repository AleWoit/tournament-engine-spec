# 16 — API Contract (Appendix, Optional)

This is one reasonable way to expose the domain model over HTTP — a sketch, not a requirement. Use GraphQL, gRPC, or anything else that fits your stack; the only thing that matters is that whatever surface you build has a way to trigger every state transition in [04-lifecycle-and-state-machine.md](04-lifecycle-and-state-machine.md) and read every computed result described in files 05–15. Auth/permission specifics are intentionally out of scope (see [00-README.md](00-README.md)) — assume some ambient auth layer gates the write endpoints.

## Resources

```
Player            /players/{id}
Pair              /pairs/{id}
Series            /series/{id}
Tournament        /tournaments/{id}
Match             /matches/{id}
```

## Core tournament lifecycle

```
POST   /tournaments                          create (draft)
PATCH  /tournaments/{id}                      edit config/roster while in draft
POST   /tournaments/{id}/seed                 draft → seeding (snapshots seed_rating)
GET    /tournaments/{id}/seed-preview         dry-run the seeding algorithm without committing
POST   /tournaments/{id}/start                seeding → in_progress (body: manual_assignment if seeding=='manual')
POST   /tournaments/{id}/generate-finals      build phase-2 units once all phase-1 units are completed
POST   /tournaments/{id}/complete             in_progress → completed (placements + rating + series points, atomic)
POST   /tournaments/{id}/complete/preview     dry-run of the above, no persistence
POST   /tournaments/{id}/reopen               completed → in_progress (reverts rating, clears placements)
POST   /tournaments/{id}/archive              completed → archived
```

## Match results

```
PUT    /matches/{id}                          record a result: winner_id, sets, set_scores (canonical or shorthand — see 13)
PUT    /matches/{id}/walkover                 record a walkover
DELETE /matches/{id}/result                   clear a result (reset to pending/ready; must honor the classification-bracket
                                               rollback lock check from 08 if this match cascaded any auto-advances)
PATCH  /matches/{id}/table                    live-day table assignment/unassignment (see 15) — a distinct operation
                                               from recording a result; must not be dispatched through the same handler
                                               as a result update, since the payload shapes don't overlap
```

## Reads

```
GET /tournaments/{id}/standings               per-unit standings (12) for every round_robin unit
GET /tournaments/{id}/bracket                  full bracket tree with placements once decided (07/08/09), including
                                                section/track labels for a classification bracket (09 §3)
GET /tournaments/{id}/placements               final tournament-wide final_place per participant (09 §4)
GET /tournaments/{id}/live                     current table assignments + upcoming queue (15) — expect this to be
                                                polled frequently during an event; keep it cheap and uncached/fresh
GET /series/{id}/standings                     series-wide standings (14)
GET /players/{id}/stats                        derived career stats (11 §8)
```

## A payload-shape note worth calling out explicitly

`PUT /matches/{id}` and `PATCH /matches/{id}/table` must be distinguishable by more than "which fields happen to be present," if your request format allows a field to be explicitly `null` vs. simply absent (e.g. JSON). A table-unassign request legitimately sends `table_no: null`; a normal result-save request never sends `table_no` at all. If your server framework doesn't cleanly distinguish "key present with null value" from "key absent," route these through genuinely separate endpoints (as sketched above) rather than one handler that branches on which keys showed up in the body.
