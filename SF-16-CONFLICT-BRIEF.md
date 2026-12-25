# SF-16 — CONFLICT BRIEF FOR EDGAR'S RULING — Dioses de México canon: 940 vs 1001

**Prepared by:** Emrys Calloway, coordinator, Dec 25, 2026 (follow-on run, Edgar's order ~3:15 PM ET).
**State of the finding:** OPEN — AWAITING EDGAR'S WORD. This brief does not resolve SF-16 and no lane has changed any canon number under it.
**Note on scope:** SF-17 (Historias canon) was settled by Edgar's Dec 25, 2026, ~09:21 ET ruling (6,969 parts governs for Historias) and is being aligned separately. This lane does NOT read that ruling as settling the question below: whether the Dioses de México production canon is 940 or 1001. SERIES.md is one file carrying both series' statements, which is part of how the conflict persists.

## Position A — 940, implemented on disk (the only canon actually built)

Source: `~/workspace/dioses-de-mexico/SERIES.md`, line 3 (read Dec 25, 2026):

> "REWRITTEN under Edgar's ruling of Dec 15, 2026, ~12:19 PM ET. The hold of Dec 1, 2026 is LIFTED and the canon is ruled: 940 parts = 188 dramas × 5 acts."

Same file, lines 12–13:

> "## THE CANON — 940 parts = 188 dramas × 5 acts
> - 188 dramas, each mapped in advance (EPISODE-MAP.md + plan-188.jsonl), each drama unfolding in five acts on the classical five-act structure: 940 episodes in total."

Corroborating disk state, re-verified Dec 25, 2026, ~3:20 PM ET by the coordinator:
- `~/workspace/dioses-de-mexico/EPISODE-MAP.md` line 2: "**940 episodios = 188 dramas × 5 actos** (estructura clásica de cinco actos — Edgar, Dec 15, 2026)."
- `~/workspace/dioses-de-mexico/plan-188.jsonl` = **940 rows** (wc -l, this run).
- SERIES.md line 110: 'Episode count line: "Historias de los Dioses de México: N de 940".'

## Position B — 1001, recorded as the superseding ruling (Dec 17, 2026)

Source: `~/memory/topics/creative-posting-dioses.md`, line 3:

> "Canon is 1001 parts (Edgar, Dec 17, 2026); 101 = opening arc; 940 (=188×5), 564 and 6,969 are superseded totals."

Source: `~/memory/topics/creative-posting.md`, line 30:

> "Canon 1001 parts (Edgar, Dec 17, ~5:32 PM ET): "I want to make Dioses a podcast and social media series… post 1001… histories and just on the cultures of the Mayans and the Aztecs and anything that's known about pre-Hispanic America." 1001 is the spine (settles 101-vs-940); the 101 stands as the opening arc, extended not rewritten. 940, 564 and 6,969 are superseded totals."

Landed work under Position B (same topic file, line 15): SPINE-1001.md (494,528 B; parts 1–101 verbatim diff-verified; 900 new parts in nine 100-part cycles; verification 5/5 PASS), PODCAST-PLAN-1001.md, SOCIAL-PLAN-1001.md — commit a9a7a26 pushed to the private dioses repo, remote HEAD verified (Dec 17 record). Production under 1001 is held; Part 1 stands as pilot.

## Position C — the standing memory holds BOTH, flagged unconfirmed

Source: `~/MEMORY.md`, line 82:

> "Dioses de México — canon 1001 parts (unconfirmed, other sources disagree): Entry 557 records a Dec 15 ruling of 940; Edgar's ruling owed."

## The exact conflict, in one paragraph

The production spec and plan file on disk implement **940** under a Dec 15, 2026 ruling, and say the canon "is ruled." The topic files record a later ruling, Dec 17, 2026, making **1001** the canon and expressly superseding 940 — and a 1001 spine was actually built and pushed on that basis. MEMORY.md carries 1001 as *unconfirmed* with "Edgar's ruling owed." No file records Edgar choosing between the Dec 15 and Dec 17 positions after Dec 17. A production lane opening SERIES.md builds 940; a lane opening the topic files builds 1001.

## What Edgar's ruling needs to answer

1. Is the Dioses de México canon **940** (Dec 15 position; the Dec 17 1001 spine then stands superseded) or **1001** (Dec 17 position; SERIES.md, EPISODE-MAP.md and plan-188.jsonl then get a superseding rewrite)?
2. Does your Dec 25 Historias ruling (6,969) bear on this question at all, or is it Historias only?

Until he rules: production follows the disk (940 implemented), reporting follows neither. — Emrys Calloway, coordinator.
