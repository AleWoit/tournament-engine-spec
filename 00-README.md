# Tournament Engine Spec

A stack-agnostic specification of a table-tennis (or any racquet/court-sport) **tournament management and rating system**: tournament formats, group/round-robin scheduling, seeded bracket building — including a "clean" bracket variant that plays out *every* place, not just the top few — qualifier seeding between phases, an ELO-family rating engine, and a Series/cup points system.

**Goal:** hand this folder to a developer or AI coding agent working in a completely different codebase, language, or stack, with no other context, and have them implement an equivalent engine in one pass — without needing to read any prior implementation.

## Scope

**In scope:** domain logic and algorithms (formats, seeding, brackets, standings, ratings, placements, series), a generic entity/data model, and a thin optional API contract sketch for exposing it.

**Out of scope:** UI/admin-panel design, any particular framework's plumbing, SEO, internationalization mechanics, build tooling, and authentication/authorization design (beyond assuming *some* permission layer exists — see [16-api-contract.md](16-api-contract.md)). None of that is domain logic, and baking any of it in here would undermine the "any stack" goal.

## Read order

1. [01-glossary.md](01-glossary.md) — every term used consistently everywhere else. Read this first; nothing below redefines a term already given here.
2. [02-tournament-formats.md](02-tournament-formats.md) — the format matrix. This is the spine: it tells you which of the algorithm files (05–15) a given tournament configuration actually invokes.
3. [03-data-model.md](03-data-model.md) — the entities and the `config` JSON shape referenced throughout.
4. [04-lifecycle-and-state-machine.md](04-lifecycle-and-state-machine.md) — when each algorithm fires, and the cross-cutting invariants that span more than one file.
5. [05](05-seeding-and-distribution.md) → [15](15-scheduling-and-live-queue.md), in file-number order — the algorithms themselves. [07](07-bracket-building.md) should be read before [08](08-classification-bracket.md) (08 only describes its delta from 07). [09](09-placement-resolution.md) depends on both.
6. [16-api-contract.md](16-api-contract.md) — optional, thin, read last or skip.
7. [17-invariants-and-acceptance-criteria.md](17-invariants-and-acceptance-criteria.md) — a flat checklist to self-verify an implementation against, after building it. Every algorithm file's trickiest claims are cross-linked back into this list.

## The eight supported formats, in one paragraph

A tournament is either single-phase or two-phase. Single-phase options: one round-robin group; several independent round-robin groups with no playoff between them; several round-robin groups run as strength tiers/divisions; a standalone single-elimination bracket; or a standalone "classification" bracket that plays out every place. Two-phase options layer a bracket or round-robin "Final" (or several Finals, forming a consolation-ladder structure) on top of round-robin groups, fed by a qualifier-seeding step. See [02-tournament-formats.md](02-tournament-formats.md) for the full matrix and exactly which config knobs produce each one.

## What makes this worth documenting carefully

Two things are easy to get subtly wrong and hard to notice you've gotten wrong until real tournament data exposes it:

- **The classification bracket** ([08](08-classification-bracket.md)) — the mechanism by which every place from 1st to last is decided by a real match, via a recursive winner/loser-splitting progression and a "static BYE cascade" that has to be computed for the whole tree before any match is played. This was the top priority for this spec and gets the most thorough worked-example treatment of any file.
- **The rating engine's batch semantics** ([11](11-rating-and-decay.md)) — every match in a tournament is scored against *frozen* pre-tournament ratings, not a running/sequential rating, and the whole operation must be exactly reversible.

## Provenance

Extracted from a working WordPress plugin implementation (pure-PHP domain classes, zero framework dependencies) and cross-checked against that project's own canonical requirements/design specification. Rewritten from scratch here in language-neutral form — no class names, framework idioms, or storage-engine specifics from the source implementation should appear anywhere in this folder. If you find any, treat it as a bug in this spec.
