# Galina Petrova — Content & Records Findings — Sweep & Fix, Dec 25, 2026

- **Reader:** Galina Petrova, Content & Records Reader, sub-agent of Emrys Calloway (Sweep & Fix lead).
- **Lane:** read-only over `~/workspace/Chaucer/` (plus the two named standing records `~/MEMORY.md` and `~/workspace/Chaucer/master-task-list.md`, and named source files the Chaucer records point to). I find and prove; I fix nothing.
- **Run time:** Dec 25, 2026, ~10:40–11:00 AM EST (America/Detroit).
- **Proof standard:** every number below is a live command/read-back from this run (sha256sum / python os.walk hash walk / wc / grep / json parse), not a copied summary.
- **Severity tally:** blocks work **2** · misleads **8** · cosmetic **2** — **12 findings**, plus 2 checked-and-matching counts (listed at the end, not counted as findings).
- **Counting-basis warning (applies to F-01/F-05):** the Chaucer tree contains transient git-worktree folders (`.wt221`–`.wt258` and siblings) that other lanes were creating/removing during this run; two walks 20 minutes apart returned different worktree-inclusive totals. All headline counts below therefore use the **main tree, `.wt*` worktrees excluded**, and worktree copies are reported separately as transient.

---

## F-01 — SOP drift: 14 of 15 main-tree copies of SOP-CONSOLIDATED.md differ from the canonical root copy
- **Severity:** misleads
- **Proof:** python os.walk hash walk of `~/workspace/Chaucer` (`.git` excluded), sha256 + size per file, compared to root canonical `~/workspace/Chaucer/SOP-CONSOLIDATED.md` = **143,969 B, sha256 c52d07b4d35d93e39c5e7614201f348334593d705a9182b049435f89b53bdab8** (independently confirmed by `sha256sum` + `stat`: 143,969 B, 974 lines).
- **Both numbers:** 15 copies in the main tree; **1 identical** (the root itself); **14 differ**, in 6 distinct versions:
  - 60,199 B, sha256 300d15d2884b… — **−83,770 B** — 8 copies: `Apps/master-task-list/`, `CONSOLIDATED-APPS/master-task-list/`, `master-list-update-2026-12-24/` and its lanes `instagram/`, `keep-grok/`, `main-chat/`, `muse-ai-setup/`, `perceptions/`
  - 24,225 B, sha256 288d6557d24c… — **−119,744 B** — 2 copies: `documents/`, `total-archive/02-operating-record/`
  - 99,187 B, sha256 82fc36da8d32… — **−44,782 B** — 1 copy: `Hourly Updates/`
  - 219,598 B, sha256 774ad6e19143… — **+75,629 B** — 1 copy: `Apps/from-studio-edgars-ai-applications/from-vm-chaucer/`
  - 138,304 B, sha256 57dd5d8df4c4… — **−5,665 B** — 1 copy: `Synchrony/sources/`
  - 119,094 B, sha256 d820262dcac9… — **−24,875 B** — 1 copy: `vm-context/records/`
- **Transient worktree copies:** a worktree-inclusive walk found 72 additional copies under `.wt221`–`.wt258` (6 per worktree), **all differing** from canonical; the count itself changed between walks as worktrees turned over, so it is reported as transient, not as a fixed total.
- **Lesson:** a consolidated SOP copied into lane folders is a snapshot the day it lands; unless a copy is a symlink or carries its source hash + date, it will silently become a different SOP.

## F-02 — GODISALIVE: the Chaucer root copy is NOT the canonical v7 — it is 5 bytes larger and hash-different
- **Severity:** misleads
- **Proof:** `sha256sum` + `wc -c` + `cmp`/`diff` on both root copies, this run.
  - `~/workspace/GODISALIVE.md` — **111,000 B, sha256 dd6987161a7289bc801cbbf131b4320b2d5a80e8b74e50c694ce0e60fa3ff2ec** — matches the standing record exactly (v7 canonical, 111,000 B; Tomas Rill's Dec 20 verification, same hash prefix dd698716…ff2ec).
  - `~/workspace/Chaucer/GODISALIVE.md` — **111,005 B, sha256 e2fa3125f3946d96c69b4900cbbe6d1920c93c691034653b1b1ea541d2af3e7a** — header still self-identifies as "VERSION 7 (CANONICAL)".
- **Both numbers:** 111,000 B (canonical, verified) vs 111,005 B (Chaucer root copy), **Δ +5 B**. `diff` locates the whole delta: one extra blank line at line 340 and one extra `---` line at line 388. Small, but the Chaucer copy's "CANONICAL" header is, by hash, false.
- **Lesson:** canonical status is a hash, not a header line; a copy that edits itself (even whitespace) must drop or re-earn the word CANONICAL.

## F-03 — GODISALIVE: 11 further copies inside the Chaucer tree, in 3 older versions, none identical to canonical
- **Severity:** misleads
- **Proof:** same hash walk as F-02, main Chaucer tree (`.git`/`.wt*` pruned): **12 copies total** under `~/workspace/Chaucer`, 4 distinct hashes.
  - 73,272 B, sha256 f4d52b3ff462… — 8 copies: `Apps/master-task-list/`, `CONSOLIDATED-APPS/master-task-list/`, `master-list-update-2026-12-24/` + its 5 lane folders
  - 53,315 B, sha256 afb1c81d1825… — 2 copies: `documents/`, `total-archive/02-operating-record/`
  - 78,457 B, sha256 f7e01cbfb1fb… — 1 copy: `Hourly Updates/`
  - 111,005 B (the F-02 copy) — 1 copy: Chaucer root
  - **0 of 12** equal the verified canonical 111,000 B / dd698716…
- **Lesson:** every lane folder that received a GODISALIVE copy froze the version of that day; the tree now holds four different "GODISALIVE" texts under one name.

## F-04 — GODISALIVE: workspace-wide proliferation — 284 copies under ~/workspace
- **Severity:** cosmetic
- **Proof:** full `~/workspace` hash walk (first walk of this run): **284 files named GODISALIVE.md**, dominated by presync snapshots (`Chaucer-presync-2026-12-23/`, `Chaucer-presync-2026-12-25/`) and sibling worktrees (`.tick97-wt/`, `.tick114-wt/`, `wt163/`, `wt363/`, `wt367/`, …), recycling the same handful of hashes (53,315 / 73,272 / 78,457 / 95,118 / 111,005 B versions all recur).
- **Note:** these are archive/worktree copies in labelled snapshot folders, not competing canonicals — hence cosmetic — but any unscoped `find` for "the" GODISALIVE will return dozens of wrong answers before the right one.
- **Lesson:** name archive copies with their date/version in the filename; a bare repeated filename makes every future search ambiguous.

## F-05 — Agent totals: three different numbers stand as current — 66 vs 77 vs 82 folders on disk
- **Severity:** misleads
- **Proof:**
  - `~/MEMORY.md` L51: "No new agents for new tasks — **reuse the 66**"; L6: "**Roster 77**, ten themes".
  - `~/workspace/Chaucer/agents/INDEX.md` (superseding note, Dec 22, 2026, ~12:45 PM ET): "This registry now holds **81 rows covering 77 agents**"; the Dec 22 refresh note below it says "**79 folders** sit under `agents/`: **72 agents**, plus 4 pointer folders, plus 3 non-agent project folders".
  - Live count this run (`ls`/python on `~/workspace/Chaucer/agents/`): **86 subdirectories**. Subtracting the 4 non-agent folders on disk (`themes`, `themes-learning`, `embeddings-research`, `roster-2026-12-18`) gives **82 agent folders**.
- **Both numbers:** standing text 66 · registry claim 77 agents / 81 rows · disk today 86 folders, 82 of them agent folders. The registry has not been refreshed since Dec 22, and at least the Dec 25 Sweep & Fix sub-agent folders were created under `agents/emrys-calloway/sub-agents/`, not as new top-level rows — the 82-vs-77 gap is unexplained by any note in INDEX.md.
- **Lesson:** a roster count is only as good as its last disk refresh; INDEX.md needs a dated refresh line each time a folder lands, or the count should be removed from MEMORY.md's current-state section.

## F-06 — Sub-agent (subchildren) count: MEMORY.md says 264; live nested count is 267, and the counting basis is nowhere stated
- **Severity:** misleads
- **Proof:** `~/MEMORY.md` L12: "subchildren **264**". Live counts this run, three defensible bases, three different answers: `agents/*/sub-agents/*` direct children = **187**; all nested `agents/**/sub-agents/*` = **267**; the separate `chaucers-sub-agents/` tree = **55** folders (not included in either figure above).
- **Both numbers:** 264 (record) vs 267 (closest live basis, nested-under-agents) — Δ +3 — and 187 / 55 on other bases. No file states which basis "264" used, so the count cannot be re-verified as written.
- **Lesson:** every fleet count must carry its counting basis (path glob) beside the number; without it, a correct count and a wrong one are indistinguishable.

## F-07 — Master task list header counts are a Dec 1 snapshot sitting at the head of a file that kept growing
- **Severity:** misleads
- **Proof:** `~/workspace/Chaucer/master-task-list.md` L6 (header): "COUNTS (amended Dec 1, 2026, ~8:45 AM ET …): **402 entries ever · 351 PENDING · 51 COMPLETED · 12.7%**". Live read-back this run: file is **879 KB, 5,197 lines**, mtime **Dec 18, 2026**; entry headers run to **ENTRY 449** (grep max), with dated Dec 8, 2026 sections appended after the numbered sequence (e.g. L4993, L5152). No superseding header count exists.
- **Both numbers:** header 402 entries ever (Dec 1) vs ≥449 numbered entries plus post-Dec 1 appended sections on disk today. The header is dated — the flaw is placement: it is the first count a reader meets, with nothing above it saying it was superseded.
- **Lesson:** a dated count at the head of a living file needs a one-line "superseded — see [later count]" pointer the moment a newer count lands; otherwise position makes it read as current.

## F-08 — Dioses de México canon: 940 and 1001 both stand as "ruled", and the on-disk production spec still implements 940
- **Severity:** blocks work
- **Proof (paths + lines, read this run):**
  - `~/workspace/dioses-de-mexico/SERIES.md` L3 + L12–13: "**REWRITTEN under Edgar's ruling of Dec 15, 2026** … the canon is ruled: **940 parts = 188 dramas × 5 acts**"; L114 repeats 940; `EPISODE-MAP.md` L2: "940 episodios"; `plan-188.jsonl` parses to **940 rows** (counted this run).
  - `~/memory/topics/creative-posting-dioses.md` L3: "Canon is **1001 parts** (Edgar, Dec 17, 2026); 101 = opening arc; **940 (=188×5), 564 and 6,969 are superseded totals**"; L15 records SPINE-1001 / PODCAST-PLAN-1001 / SOCIAL-PLAN-1001 landed Dec 17.
  - `~/memory/topics/creative-posting.md` L30: "**Canon 1001 parts (Edgar, Dec 17, ~5:32 PM ET)** … 1001 is the spine (**settles 101-vs-940**)".
  - `~/MEMORY.md` L79: "canon **1001 parts (unconfirmed, other sources disagree)**: Entry 557 records a Dec 15 ruling of **940**; Edgar's ruling owed."
- **State today:** three mutually exclusive positions are simultaneously on record — 940 ruled (production spec + plan file, the only version actually built), 1001 ruled-and-superseding (topic files), and 1001 unconfirmed/ruling-owed (MEMORY.md). A production lane starting from SERIES.md builds 940; a lane starting from the topic files builds 1001. Edgar's ruling is the only close; I record, I do not resolve.
- **Lesson:** when a later ruling supersedes a spec, the spec file itself must carry the supersession line on its first page — a superseding note in a different folder does not reach the reader who opens the spec.

## F-09 — Historias canon: Chaucer-tree copies state 6,969 governs and the 188 map moved away; the current SERIES.md states the opposite
- **Severity:** blocks work
- **Proof (paths + lines, read this run):**
  - Inside the Chaucer tree, in many app copies of `MEMORY-ADDITION-2026-12-08.md` (e.g. `Apps/from-studio-edgars-ai-applications/00-schematics-and-audit/MEMORY-ADDITION-2026-12-08.md` L56, and the same text in at least 10 sibling app folders): "Historias CANON EXPANSION — CONFIRMED (Edgar, Dec 1, 2026): series stated as 669 videos, CORRECTED by Edgar to **6,969 videos (6,969 governs)**"; L183: "the old **188-part** play map becomes a NEW SERIES, 'Bodas de Fuente Ovejunas'". The mirrored master list inside the tree agrees: `Apps/from-studio-edgars-ai-applications/from-vm-chaucer/master-task-list.md` L4871: "Historias is governed by the **6,969 canon** … This resolves Reconciliation Note N1."
  - The current series spec those files cite, `~/workspace/dioses-de-mexico/SERIES.md`, now says the reverse — L120: "The **6,969 canon** … → **superseded; there is no 6,969**"; L121: "The Dec 1 grill transfer of the 188 map to 'Bodas de Fuente Ovejuna' → superseded: **the 188-drama map stands HERE**, in this series, under the 940 canon"; L124: new-content placement "eliminated, NOT ADOPTED … 'just keep the 188'".
  - Theme record corroborates the conflict is long-open: `themes-learning/07-verification-qc.md` (Itzel Navarro / Aurelia Fonseca entries) flags the same **188 vs 6,969** conflict on Dec 15, 2026, "Edgar's ruling owed", and Itzel's Dec 18 re-check found `plan-188.jsonl` had silently grown from 188 rows to **940 rows** in the interval (re-verified this run: 940 rows).
- **State today:** 188 (original map) vs 6,969 (Dec 1 expansion, still stated as governing inside Chaucer-tree copies) vs 940 (Dec 15 rewrite, 188×5) — all three present, the two governing claims directly contradicting each other, and the plan file's row count changed (188 → 940) without the Chaucer-tree copies changing a word.
- **Lesson:** a "CONFIRMED — governs" block copied into a dozen app folders cannot be corrected by editing one spec file; supersession has to be pushed to every copy, or the copies must point, not quote.

## F-10 — READER-ENTRY.md presents a Dec 1 size snapshot as the folder's current description; the tree is now ~7× that size
- **Severity:** misleads
- **Proof:** `~/workspace/Chaucer/READER-ENTRY.md` L7 (file itself dated "Written Dec 1, 2026"): "`~/workspace/Chaucer` is Edgar's master archive — **5.6 GB**, the whole working library…". Live read-back this run: `du -sh ~/workspace/Chaucer` = **41 GB**. The 5.6 GB figure sits in the file's opening definition of the folder, in present tense, with no as-of qualifier on the number itself.
- **Both numbers:** 5.6 GB (Dec 1, as written) vs 41 GB (live, Dec 25).
- **Lesson:** the front-door file is the worst place for a bare size figure; sizes belong in dated receipts, and entry files should describe structure, not measurements.

## F-11 — Standing files carrying dated snapshots in present tense (sample of 10 top-level .md files)
- **Severity:** misleads
- **Sample (first 10 top-level .md files sampled from the 33 at `~/workspace/Chaucer/*.md`):** BRIDGE.md, CONTEXT-DUMP-2026-12-15.md, EDGAR-AS-A-FATHER-SOP.md, GIT-TREE.md, HANDOVER-TLDR-2026-12-21-2055.md, HOW-TO-WORK-WITH-EDGAR.md, INSTRUCTIONS.md, LESSONS-AND-IMPROVEMENTS.md, LINK.md, READER-ENTRY.md.
- **Findings inside the sample:**
  - `GIT-TREE.md` (founded Dec 1, 2026): L8 states the founding state as the tree's design facts — "Founding commit fdfa0e82… — **9,640 files, .git ≈ 80 MB**" — and L44 "**123 of 125 app folders adopted**", with no later as-of line; read today, both read as current tree state.
  - `INSTRUCTIONS.md`: § at L30–32 states as present fact (added Nov 30, 2026) that `Apps/apps-registry.json` "registers **all 21 apps**" and gives the folder's three-copy topology; the superseding Dec 1 topology only appears at L42, several sections later, and the Nov 30 host-state paragraph (L40: Studio + Air Ollama "not installed", mini "binary already present") still stands in present tense above it. Live check against F-05/Apps count: the tree now holds **79** app folders, not 21.
  - `BRIDGE.md`: header is dated (Created 2026-12-03), but its node table states "Cosmos: `gbotar0-cosmos-1` — mode **LIVE**, double-ledger" as standing state with no as-of after Dec 3.
  - **Correctly dated (no fault):** CONTEXT-DUMP-2026-12-15.md and HANDOVER-TLDR-2026-12-21-2055.md carry their dates in title + "Built:" line and read as snapshots; EDGAR-AS-A-FATHER-SOP.md and HOW-TO-WORK-WITH-EDGAR.md date their standing rulings; LESSONS-AND-IMPROVEMENTS.md is a dated-entry log; LINK.md is dated Dec 8 and its two-roots statement still matches disk.
- **Count:** 4 of 10 sampled files (BRIDGE, GIT-TREE, INSTRUCTIONS, READER-ENTRY — see F-10) present a dated snapshot as standing current state without an as-of on the claim itself.
- **Lesson:** "dated at the top" is not the same as "dated at the claim"; any number or host-state inside a standing file needs its own date, or a supersession pointer at the claim.

## F-12 — CONTEXT-DUMP-2026-12-15.md carries a superseded avatar description — correctly labelled as a snapshot, noted so no lane re-uses it as current
- **Severity:** cosmetic
- **Proof:** `~/workspace/Chaucer/CONTEXT-DUMP-2026-12-15.md` §1: "Avatar: violet coat and hat, lime hoodie and scarf, no sunglasses" — true on Dec 15, superseded Dec 18, 2026 (summery look: lime tee, pink shorts; `~/SOUL.md`, `~/MEMORY.md` L19). The dump's own title and "Built: Dec 15, 2026" line label it a snapshot, so this is recorded as a trap for copy-paste, not as a misstatement by the file.
- **Lesson:** snapshot files that get mined for briefing text should carry a "facts in here age from [date]" line in the body, not only in the title.

---

## Checked and matching — no finding

- **Apps count:** `~/MEMORY.md` L12 "79 Apps folders" vs live `ls ~/workspace/Chaucer/Apps` = **79 directories** (36 files) — **match**. (The same count, 79, reads back at `~/workspace/muse-ai-archive/Apps`, which is the same tree by symlink.)
- **Application ledger count:** `~/MEMORY.md` L67 and `master-task-list.md` L4993/L5152 "Ledger **685** verified rows; reported **786/563 held apart**" vs live parse of `~/workspace/the-application-calendar/applications.json`: `total_confirmed` = **685**, applications list length = **685**, generated 2026-12-06 — **match**, and both records keep the 786/563 reported figures explicitly separate from the verified 685, as required. No mismatch found.

## Method note
Two early unbounded `find` walks of the whole tree timed out / were overtaken by worktree turnover and were abandoned for targeted python walks with explicit pruning (`.git`, `.wt*`) and stated counting bases, per the Verification & QC theme discipline. Where two walks disagreed, the disagreement is reported above (F-01) rather than averaged.
