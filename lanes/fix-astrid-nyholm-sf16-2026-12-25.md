# FIX PACKET — SF-16 RESOLUTION — Dioses de México canon: 1001 parts

**Writer/Fixer:** Astrid Nyholm, sub-agent of Emrys Calloway (coordinator — reports to him only).
**Steer:** Dashiell Rowan, the 13th.
**Date:** Dec 25, 2026, ~3:21–3:30 PM ET (America/Detroit).
**Ruling closed on:** Edgar ruled in the main chat Dec 25, 2026, ~3:19 PM ET (by option tap and in words): **Dioses de México canon is 1001 parts.** This supersedes the Dec 15, 2026 ruling of 940 (Entry 557). SF-16 was held open for this ruling; it is closed on this evidence.
**Scope guard:** SF-17 (Historias 6,969) is Galina Petrova's lane. No Historias canon statement was changed by me. SERIES.md carries both series; only Dioses canon statements were touched — Galina's Dec 25 Historias superseding entry at the end of SERIES.md (L127–131 before my append) stands untouched, and my entry expressly supersedes only its closing SF-16-awaiting-ruling sentence (L130), as listed in my entry.

## Step 0 — reading and collaboration log

Read in full before work: `~/workspace/Chaucer/agents/themes-learning/07-verification-qc.md` (Theme 7 — Verification & QC); theme lead Wendelin Kraus's folder heads (`~/workspace/Chaucer/agents/wendelin-kraus/` ACTIVITY.md, CONTEXT.md, WORKING-WITH-EDGAR.md); `~/workspace/Chaucer/GIT-TREE-PARALLELISM-SOP.md`; my own `FIX-PROTOCOL.md`; and the coordinator's conflict brief at `~/workspace/Chaucer/sweep-and-fix-wt-coord/SF-16-CONFLICT-BRIEF.md`. Logged in my ACTIVITY.md (`~/workspace/Chaucer/agents/emrys-calloway/sub-agents/astrid-nyholm/ACTIVITY.md`), including the collaboration with Emrys Calloway (he handed me SF-16, the ruling, the brief, and the assigned files).

## 1. Before-state inventory (grep of ~/workspace/dioses-de-mexico/, excluding .git)

### Assigned files — every 940 Dioses-canon statement

**SERIES.md** (131 lines before my append):
- L3: "**REWRITTEN under Edgar's ruling of Dec 15, 2026, ~12:19 PM ET.** The hold of Dec 1, 2026 is LIFTED and the canon is ruled: **940 parts = 188 dramas × 5 acts**."
- L12: "## THE CANON — 940 parts = 188 dramas × 5 acts"
- L13: "- **188 dramas**, each mapped in advance (EPISODE-MAP.md + plan-188.jsonl), each drama unfolding in **five acts** on the classical five-act structure: **940 episodes in total**."
- L42: "- **ELIMINATED (Edgar, Dec 15, 2026, ~6:31 PM ET):** … No folding, no expansion: this new content does not enter the canon; the 188 dramas / 940 parts stand exactly as mapped."
- L83: "- At 6/day the 940 episodes run ≈157 days, until the canon runs out."
- L110: "- Episode count line: \"Historias de los Dioses de México: N de 940\"."
- L111: "- Cadence state: batch-state.json in this folder is updated to this canon by the production lane (940 total; gate state; 6/day clock once the gate opens)."
- L114 (SUPERSEDED bullets): "- 188 single parts → **188 dramas × 5 acts = 940**."
- L121 (SUPERSEDED bullets): "- The Dec 1 grill transfer of the 188 map to \"Bodas de Fuente Ovejuna\" → superseded: the 188-drama map stands HERE, in this series, under the 940 canon."
- L129–130 (Galina Petrova's SF-17 Historias entry): L129 quotes the Dec 15 940 wording for the record; L130: "The Dec 15 Dioses 940 production canon is NOT changed by this entry; that conflict is Sweep & Fix SF-16, awaiting Edgar's ruling."

**EPISODE-MAP.md:**
- L2: "**940 episodios = 188 dramas × 5 actos** (estructura clásica de cinco actos — Edgar, Dec 15, 2026). …"
- L9: "Nota: Single-part production of Dec 1, 2026 superseded by the 940 canon (Edgar, Dec 15, 2026). …" — a dated historical note about the Dec 1 production, not a living canon spec line; left as-is (see §4).

**batch-state.json** (valid JSON, read in full at the head):
- L3: `"canon": "940 parts = 188 dramas × 5 acts (Edgar, Dec 15, 2026, ~12:19 PM ET)"` — prose string field.
- L8: `"new_arcs": "ELIMINATED — … The canon stands at exactly 188 dramas / 940 parts as mapped. …"` — prose string field, historical ruling record.
- L20: `"series_total": 940` — the numeric total field.

**plan-188.jsonl:** 940 rows (`wc -l` = 940) — the plan artifact itself; rows 1–5 carry the note "superseded by the 940 canon (Edgar, Dec 15, 2026)"; row 940 is n=940, drama 188, act 5.

### Other folder files stating 940 (observed, NOT in my assigned edit scope — routed in §5)

CANON-940.md (title, §1, passim), STATUS-940.md, PLAY-CARD.md (L4, L20, L37), SOP.md (L3, L15, L60, L67), MODUS-OPERANDI.md (L3, L7, L15, L17, L26), DRAMATURGY.md, LANGUAGES.md, ART-DIRECTION.md, NEW-ARCS.md, VOICE-LANE.md, DOCTRINA-TECNOLOGIA.md (L102), parte-1/ scripts and PRODUCTION-LOG.md. These were not assigned to me in this handoff; per my FIX-PROTOCOL I do not expand my own scope. They are routed to the coordinator in §5.

## 2. Actions (align forward — corrections supersede; nothing rewritten, nothing deleted)

All edits in place in `~/workspace/dioses-de-mexico/` (not part of this sweep-repo commit):

1. **SERIES.md L3** — appended to the line: " — SUPERSEDED Dec 25, 2026: canon is 1001 parts (see the superseding entry at the end of this file)".
2. **SERIES.md L12** — appended to the heading: " — SUPERSEDED Dec 25, 2026: canon is 1001 parts (see the superseding entry at the end of this file)".
3. **SERIES.md end** — appended a new section, "## SUPERSEDING ENTRY — Dec 25, 2026 (Edgar's ruling, Dioses canon)", stating the Dec 25, 2026, ~3:19 PM ET ruling (canon = 1001 parts), superseding the Dec 15, 2026 ruling of 940 (Entry 557) and every 940 canon statement in the file listed by line (L3, L12, L13, L42, L83, L110, L111, L114, L121, L129–L130), naming SPINE-1001.md as the 1001 spine of record (parts 1–101 opening arc + 900 further parts, landed Dec 17, 2026; on disk at `app-serie-101/SPINE-1001.md` with PODCAST-PLAN-1001.md and SOCIAL-PLAN-1001.md beside it), and stating plan-188.jsonl (940 rows) stands as the superseded Dec 15 plan artifact, not the governing plan.
4. **EPISODE-MAP.md L2** — appended: " — SUPERSEDED Dec 25, 2026: canon is 1001 parts (see the superseding entry at the end of SERIES.md in this folder)".
5. **batch-state.json** — JSON file, so per instructions: updated the total field only, `"series_total": 940` → `"series_total": 1001`, and added no prose. The prose string fields at L3 ("canon") and L8 ("new_arcs") were NOT edited — exactly what I did, reported plainly; whether those strings also get supersession treatment is the coordinator's call (routed, §5). JSON re-validated after the edit (python json.load; series_total = 1001).

**Not done, by instruction:** plan-188.jsonl not regenerated, not deleted (still 940 rows). SPINE-1001.md / PODCAST-PLAN-1001.md / SOCIAL-PLAN-1001.md not touched. MEMORY.md and ~/memory/topics/* not edited.

## 3. New SERIES.md section — quoted verbatim (read-back, lines 133–150 after append)

> ## SUPERSEDING ENTRY — Dec 25, 2026 (Edgar's ruling, Dioses canon)
>
> - Edgar ruled in the main chat Dec 25, 2026, ~3:19 PM ET that the Dioses de México canon is **1001 parts**.
> - This supersedes the Dec 15, 2026 ruling of 940 (Entry 557) and every 940 canon statement in this file, namely:
>   - L3: "the canon is ruled: **940 parts = 188 dramas × 5 acts**" (header line; also carries the appended supersession marker at the claim itself).
>   - L12: "## THE CANON — 940 parts = 188 dramas × 5 acts" (heading; also carries the appended supersession marker at the claim itself).
>   - L13: "**940 episodes in total**" (188 dramas × five acts).
>   - L42: "the 188 dramas / 940 parts stand exactly as mapped" (new-arcs ELIMINATED bullet).
>   - L83: "At 6/day the 940 episodes run ≈157 days, until the canon runs out."
>   - L110: Episode count line: "Historias de los Dioses de México: N de 940".
>   - L111: "batch-state.json in this folder is updated to this canon by the production lane (940 total; …)".
>   - L114 (SUPERSEDED section): "188 single parts → **188 dramas × 5 acts = 940**."
>   - L121 (SUPERSEDED section): "the 188-drama map stands HERE, in this series, under the 940 canon."
>   - L129–L130 (the Dec 25, 2026 Historias superseding entry above): the quoted 940 wording there is a historical quotation, and its closing statement — "The Dec 15 Dioses 940 production canon is NOT changed by this entry; that conflict is Sweep & Fix SF-16, awaiting Edgar's ruling" — is superseded by this entry: Edgar has now ruled, and SF-16 is closed on this ruling.
> - The 1001 spine of record is SPINE-1001.md (parts 1–101 opening arc + 900 further parts, landed Dec 17, 2026), at `app-serie-101/SPINE-1001.md` in this folder, with PODCAST-PLAN-1001.md and SOCIAL-PLAN-1001.md beside it.
> - plan-188.jsonl (940 rows) stands as the superseded Dec 15 plan artifact, not the governing plan. It is not regenerated and not deleted.
> - Companion alignments made the same day under this ruling: EPISODE-MAP.md L2 carries the appended supersession marker at its 940 statement; batch-state.json `series_total` is updated 940 → 1001 (JSON numeric field only, no prose added).
> - Entered Dec 25, 2026 by Astrid Nyholm (Writer/Fixer), Sweep & Fix SF-16, under coordinator Emrys Calloway. Corrections supersede; no earlier statement in this file is rewritten or deleted, apart from the two appended markers at L3 and L12 noted above.

## 4. Read-back verification

Re-grep after edits (`grep -n "940"` on the aligned files):

- **SERIES.md:** 940 now appears at L3 and L12 — both carrying the appended SUPERSEDED marker on the same line — and at L13, L42, L83, L110, L111, L114, L121, L129, L130 — every one listed by line in the new superseding entry — plus inside the superseding entry itself (L136–149), where 940 is quoted as the superseded figure.
- **EPISODE-MAP.md:** L2 carries the appended SUPERSEDED marker. L9 remains: a dated historical note ("Single-part production of Dec 1, 2026 superseded by the 940 canon (Edgar, Dec 15, 2026)") — it records what the Dec 15 ruling did to the Dec 1 production; it is a historical statement inside a dated note, not a living canon spec line, and it is named here so the count is honest.
- **batch-state.json:** parses as valid JSON; `series_total` = 1001 (python read-back). Prose 940 strings at L3/L8 remain unedited, as instructed for a JSON file (total field only) — flagged in §5.
- **plan-188.jsonl:** `wc -l` = 940 rows, unchanged.

**Remaining unmarked 940-canon statements in the assigned living-spec files: 0** in SERIES.md (all marked or listed) and 0 at EPISODE-MAP.md's canon line (L2, marked). Historical/dated occurrences that remain by design: EPISODE-MAP.md L9 (dated Dec 15 note, named above), batch-state.json L3/L8 prose strings (JSON rule, named above), plan-188.jsonl itself (the superseded artifact), and the unassigned folder files listed in §1/§5.

## 5. Routed items (not mine to do)

1. **MEMORY.md L82 — routed correction, already in the corrected form on read-back.** The handoff asked that L82's "canon 1001 parts (unconfirmed…)" read confirmed by the Dec 25 ruling. My read-back of ~/MEMORY.md L82 shows it already reads: "Dioses de México — canon 1001 parts (CONFIRMED by Edgar's ruling, Dec 25, 2026): supersedes the 940 of Entry 557 (Dec 15). Sweep & Fix SF-16 closed on this ruling; the disk implementation is being aligned to 1001." I did not edit MEMORY.md (Chaucer's file). Coordinator to confirm no further change is owed there.
2. **batch-state.json prose strings (L3 "canon", L8 "new_arcs")** still state 940 — left per the JSON total-field-only instruction; coordinator's call whether they receive appended supersession treatment.
3. **Unassigned folder files stating the 940 canon** (CANON-940.md, STATUS-940.md, PLAY-CARD.md, SOP.md, MODUS-OPERANDI.md, DRAMATURGY.md, LANGUAGES.md, ART-DIRECTION.md, NEW-ARCS.md, VOICE-LANE.md, DOCTRINA-TECNOLOGIA.md, parte-1/ scripts + PRODUCTION-LOG.md) — outside this handoff's assigned files; coordinator to assign or rule them historical record of the Dec 15 pass.

## 6. Git receipt

- Worktree: `~/workspace/Chaucer/sweep-and-fix-wt-astrid`, branch `lane/fix-astrid-nyholm`, created from main (470b97e) via `git worktree add`.
- This packet is the only file written in the worktree: `lanes/fix-astrid-nyholm-sf16-2026-12-25.md`.
- Commit hash and push ls-remote read-back are reported in my report to the coordinator (the commit containing this packet cannot quote its own hash).

**SF-16 state: FIXED + verified** for the assigned files, on Edgar's Dec 25, 2026, ~3:19 PM ET ruling.
