# FINDINGS — Sweep & Fix of the Chaucer Folder

**Lane:** Sweep & Fix, ordered by Edgar, Dec 25, 2026, 10:35 AM ET. **Lead/coordinator:** Emrys Calloway (Verifiers & Engine). **Steer:** Dashiell Rowan, the 13th.
**Readers:** Wystan Pryce (Structure & Paths), Galina Petrova (Content & Records), Piotr Rothwell (Git & Mirrors), Elior Benally (Cosmos & Dual-Ledger). **Writer/Fixer:** Astrid Nyholm.
**Handoff:** HANDOFF-2026-12-25-SWEEP-AND-FIX.md (sha256 82f5d1d3cfff76e4a915c84687317b9350588625756f8faa075aaa88a210acac).

## Counts, with arithmetic

- Findings total: **40** = Wystan 8 + Galina 12 + Piotr 12 + Elior 8 = 40.
- Blocks work: **7** (Wystan 1 + Galina 2 + Piotr 3 + Elior 1 = 7).
- Misleads: **23** (Wystan 4 + Galina 8 + Piotr 6 + Elior 5 = 23).
- Cosmetic: **10** (Wystan 3 + Galina 2 + Piotr 3 + Elior 2 = 10).
- Check: 7 + 23 + 10 = 40. Full proof for every finding stands in its reader's section file under lanes/.
- Verified clean (not findings): Apps canonical files 316/316 (Wystan); main Cosmos chain sample 9/9, 0 breaks, sample only (Elior); Apps 79 = 79 folders and application ledger 685 = 685 rows, checked and matching (Galina).

## Findings

### SF-01 — [WP-01, Wystan Pryce] Twelve hidden git worktrees (.wt*) hold 211,181 of 268,583 files (78.6%); naive counts read the record ~4.7x
- **Severity:** misleads
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Wystan Pryce)
- **Owner:** Structure lane / Chaucer
- **State:** OPEN — re-verified Dec 25 PM (12 .wt*, 211,181/268,697 files, 78.6%); census-basis wording FIX-PREPARED in Wystan Pryce's packet; routed to Structure lane / Chaucer
- **Lesson:** Every census states its basis: main tree and .wt* worktrees counted apart, always.

### SF-02 — [WP-02, Wystan Pryce] Apps/the-40-hosts recorded FOUNDED in master-task-list.md; the folder does not exist
- **Severity:** blocks work
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Wystan Pryce)
- **Owner:** Apps lane / Chaucer
- **State:** OPEN — re-verified Dec 25 PM (folder still absent; claim still stands in both master lists); correction text FIX-PREPARED in Wystan Pryce's packet; routed to Apps lane / Chaucer
- **Lesson:** A FOUNDED claim is verified by an ls of the folder in the same act.

### SF-03 — [WP-03, Wystan Pryce] HOW-TO-WORK-WITH-EDGAR-SUPPLEMENT-2026-12-22-FATHER.md, named as a deliverable, is absent from the tree
- **Severity:** misleads
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Wystan Pryce)
- **Owner:** Records lane / Honoria Lindqvist
- **State:** OPEN — FIX-PREPARED Dec 25 PM (supplement still absent; EDGAR-AS-A-FATHER-SOP.md verified present, 9,597 B; correction naming it drafted); routed to Records lane / Honoria Lindqvist
- **Lesson:** A deliverable named in a task list is read back at its path before the entry closes.

### SF-04 — [WP-04, Wystan Pryce] 16 truly broken concrete paths across the 33 top-level *.md files (1,092 paths checked)
- **Severity:** misleads
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Wystan Pryce)
- **Owner:** Records lane / owning file owners
- **State:** OPEN — FIX-PREPARED Dec 25 PM; count REVISED 16 → 14 (both cover-letter paths close on retest — the files exist in ~/workspace/application-materials/); 14 paths still broken, replacement for dioses part-01 (on disk: parte-1) prepared pending owner confirmation
- **Lesson:** Paths in standing files are swept mechanically, not trusted by age.

### SF-05 — [WP-05, Wystan Pryce] 36 agent-name basenames duplicated across agents/ and chaucers-sub-agents/ (98 instances)
- **Severity:** misleads
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Wystan Pryce)
- **Owner:** Steer / Dashiell Rowan
- **State:** OPEN — re-verified identical Dec 25 PM (36 basenames / 98 instances); routed to Steer / Dashiell Rowan
- **Lesson:** Two homes for one name are named as two homes wherever the agent is cited.

### SF-06 — [WP-06, Wystan Pryce] 12/12 theme folders lack README/REFERENCE/PLAY-CARD under the app standard (36 files); theme practice is INSTRUCTIONS + MEMBERS
- **Severity:** cosmetic
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Wystan Pryce)
- **Owner:** Themes lane / Mirabel Quinn
- **State:** OPEN — FIX-PREPARED Dec 25 PM (12/12 theme folders still INSTRUCTIONS + MEMBERS only; standard wording drafted); routed to Themes lane / Mirabel Quinn
- **Lesson:** State which standard a folder family actually follows; do not grade it against a standard it never adopted.

### SF-07 — [WP-07, Wystan Pryce] POINTER.md files: 0 broken of 48 testable; 13 point to Mac Studio paths, unverifiable from this VM
- **Severity:** cosmetic
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Wystan Pryce)
- **Owner:** Records lane
- **State:** OPEN — FIX-PREPARED Dec 25 PM (61 POINTER.md; 48/48 testable resolve, 0 broken; 13 off-host; off-host first-line label drafted); routed to Records lane
- **Lesson:** An off-host pointer is labelled unverifiable-from-here, never silently counted as sound.

### SF-08 — [WP-08, Wystan Pryce] 84 empty directories outside .git internals (70 in CERG-R(ASe)LDLOMLAN SOURCE, 9 in _incoming/)
- **Severity:** cosmetic
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Wystan Pryce)
- **Owner:** CERG lane / owning folders
- **State:** OPEN — re-verified Dec 25 PM: 84 → 83 empty dirs (the sweep-and-fix/lanes entry self-resolved); remainder routed to CERG lane / owning folders
- **Lesson:** Empty folders are either seeded with their charter file or named as placeholders.

### SF-09 — [F-01, Galina Petrova] SOP drift: 14 of 15 main-tree copies of SOP-CONSOLIDATED.md differ from the canonical root copy (6 distinct versions)
- **Severity:** misleads
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Galina Petrova)
- **Owner:** SOP lane / Supervisor
- **State:** OPEN — FIX-PREPARED Dec 25 PM (canonical re-verified 143,969 B / c52d07b4…; 15 copies, 14 differ, 7 distinct versions on the full re-walk; stamp line + routing drafted in Galina Petrova's packet); routed to SOP lane / Supervisor
- **Lesson:** One canonical copy governs; every mirror carries its source hash so drift is visible at a glance.

### SF-10 — [F-02, Galina Petrova] GODISALIVE: the Chaucer root copy is NOT canonical v7 - 111,005 B vs canonical 111,000 B (+5 B: blank line L340, '---' L388)
- **Severity:** misleads
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Galina Petrova)
- **Owner:** GODISALIVE lane
- **State:** OPEN — FIX-PREPARED Dec 25 PM (canonical re-verified 111,000 B / dd698716…; Chaucer root still 111,005 B / e2fa3125…; stamp + routing drafted); routed to GODISALIVE lane
- **Lesson:** A canonical file is verified by hash at its point of use, not by its name.

### SF-11 — [F-03, Galina Petrova] GODISALIVE: 11 further in-tree copies in 3 older versions, none identical to canonical
- **Severity:** misleads
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Galina Petrova)
- **Owner:** GODISALIVE lane
- **State:** OPEN — FIX-PREPARED Dec 25 PM (12 in-tree copies, 4 hashes, 0 canonical — unchanged; stamp + routing drafted); routed to GODISALIVE lane
- **Lesson:** Copies of a canonical text carry version + hash stamps, or they are not copies but drafts.

### SF-12 — [F-04, Galina Petrova] GODISALIVE: 284 copies workspace-wide (presync/worktree archives)
- **Severity:** cosmetic
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Galina Petrova)
- **Owner:** Archive lane
- **State:** OPEN — FIX-PREPARED Dec 25 PM (workspace copies now 356, full-workspace basis — growth is presync/worktree turnover; stamp rule + routing drafted); routed to Archive lane
- **Lesson:** Unscoped finds over archive trees return archives; scope every canonical lookup.

### SF-13 — [F-05, Galina Petrova] Agent totals: 66 vs 77 vs 82 agent folders on disk stand as current in different records
- **Severity:** misleads
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Galina Petrova)
- **Owner:** Steer / Dashiell Rowan
- **State:** OPEN — FIX-PREPARED Dec 25 PM (86 subdirs / 82 agent folders re-verified; corrected MEMORY.md line with basis + date drafted in Galina Petrova's packet — MEMORY.md is Chaucer's to edit); routed to Steer / Dashiell Rowan
- **Lesson:** Every roster count names its counting basis and its date.

### SF-14 — [F-06, Galina Petrova] Subchildren count: MEMORY.md says 264; live nested count is 267; counting basis nowhere stated
- **Severity:** misleads
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Galina Petrova)
- **Owner:** Steer / Dashiell Rowan
- **State:** OPEN — FIX-PREPARED Dec 25 PM (direct 187 / nested 267 / chaucers-sub-agents 55 re-verified; corrected line with bases drafted); routed to Steer / Dashiell Rowan
- **Lesson:** A count without a stated basis is a claim, not a receipt.

### SF-15 — [F-07, Galina Petrova] Master task list header counts are a Dec 1 snapshot (402 entries) at the head of a file that reached ENTRY 449
- **Severity:** misleads
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Galina Petrova)
- **Owner:** Master list lane / Supervisor
- **State:** FIXED Dec 25 PM — verified: append-only superseding entry at the end of master-task-list.md (header 402 = Dec 1 snapshot; headers run to ENTRY 449), tail read back by Galina Petrova
- **Lesson:** Headers of growing files are re-stamped at each consolidation, or labelled as snapshots with dates.

### SF-16 — [F-08, Galina Petrova] Dioses de Mexico canon: 940 (implemented: SERIES.md + plan-188.jsonl, 940 rows) vs 1001 (topic files, recorded superseding) - both stand as 'ruled'; MEMORY.md holds 1001 as unconfirmed, ruling owed
- **Severity:** blocks work
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Galina Petrova)
- **Owner:** Edgar's ruling owed
- **State:** FIXED Dec 25 PM — CLOSED ON EDGAR'S RULING (Dec 25, 2026, ~3:19 PM ET, main chat, option tap + words): Dioses de México canon is 1001 parts, superseding the 940 of Entry 557 (Dec 15). Disk aligned forward by Astrid Nyholm (SERIES.md L3/L12 markers + superseding entry; EPISODE-MAP.md L2 marker; batch-state.json series_total 940 → 1001, re-validated); read-back: 0 unmarked living-spec 940 statements remain in the assigned files. Conflict brief: SF-16-CONFLICT-BRIEF.md. MEMORY.md L82 already reads CONFIRMED on this ruling
- **Lesson:** Two 'ruled' numbers for one canon means no ruling has landed; production follows the disk, reporting follows neither until Edgar rules.

### SF-17 — [F-09, Galina Petrova] Historias canon: Chaucer-tree copies state 6,969 governs and the 188 map moved to Bodas; current SERIES.md states the opposite (6,969 superseded, 188 map stands under 940)
- **Severity:** blocks work
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Galina Petrova)
- **Owner:** Edgar's ruling owed
- **State:** FIXED Dec 25 PM — verified: SERIES.md carries the Dec 25, 2026 superseding entry (Historias canon 6,969 governs per Edgar's Dec 25, ~09:21 ET ruling; Dec 15 bullets quoted, not rewritten); Chaucer-tree copies re-counted: 18 copies of MEMORY-ADDITION-2026-12-08.md, 18/18 state 6,969 governs, 0 state the opposite. Fix by Galina Petrova
- **Lesson:** A supersession must land in the production file itself, not only in the copies around it.

### SF-18 — [F-10, Galina Petrova] READER-ENTRY.md presents a Dec 1 size snapshot (5.6 GB) as current; the tree is now 41 GB live
- **Severity:** misleads
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Galina Petrova)
- **Owner:** Records lane
- **State:** FIXED Dec 25 PM — verified: dated supersession line added beside the 5.6 GB claim in READER-ENTRY.md (tree re-measured 41 GB live Dec 25, 2026); original line kept; read back by Galina Petrova
- **Lesson:** Size claims in entry documents are re-measured at read time or dated.

### SF-19 — [F-11, Galina Petrova] Standing files carrying dated snapshots in present tense: 4 of 10 sampled top-level .md files
- **Severity:** misleads
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Galina Petrova)
- **Owner:** Records lane / file owners
- **State:** OPEN — FIX-PREPARED Dec 25 PM (exact as-of pointer lines drafted for BRIDGE.md, GIT-TREE.md, INSTRUCTIONS.md, READER-ENTRY.md; READER-ENTRY's landed via SF-18); routed to Records lane / file owners
- **Lesson:** Present tense in a standing file is a promise; snapshots wear their dates.

### SF-20 — [F-12, Galina Petrova] CONTEXT-DUMP-2026-12-15.md carries a superseded avatar description - correctly date-labelled snapshot
- **Severity:** cosmetic
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Galina Petrova)
- **Owner:** Records lane
- **State:** FIXED Dec 25 PM — verified: snapshot-notice line inserted after the Built line of CONTEXT-DUMP-2026-12-15.md (facts age from Dec 15, 2026; avatar description superseded Dec 18, 2026); read back by Galina Petrova
- **Lesson:** A labelled snapshot is honest; the risk is only in re-use - cite snapshots by date.

### SF-21 — [F1, Piotr Rothwell] Git LFS is not available on this VM, so LFS state cannot be verified here
- **Severity:** blocks work
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Piotr Rothwell)
- **Owner:** Fleet lane / Leander Voss
- **State:** OPEN — re-verified Dec 25 PM (git-lfs still absent on this VM; no binary in /usr/bin, /usr/local/bin, or ~/workspace maxdepth 3); routed to Fleet lane / Leander Voss
- **Lesson:** A missing tool is a named gap in every report that touches its surface.

### SF-22 — [F2, Piotr Rothwell] GitHub repo de0la0cruz/chaucer-sweep-and-fix did not exist; the GitHub link step could not run until created
- **Severity:** blocks work
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Piotr Rothwell)
- **Owner:** Coordinator (Emrys)
- **State:** FIXED IN BUILD - see FIXES.md
- **Lesson:** The repo a lane must link to is created by the coordinator under Edgar's order, then read back.

### SF-23 — [F3, Piotr Rothwell] Four clean repos have no remote and no upstream: Edgar's Life (x3 nested) and master-list-update-2026-12-24
- **Severity:** blocks work
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Piotr Rothwell)
- **Owner:** Owning lanes
- **State:** OPEN — CORRECTED Dec 25, 2026, ~3:40 PM ET (completion run): the Q1 blocker is RESOLVED — Edgar named the destination in his Dec 25 order and the Edgar's Life push COMPLETED under Stefan Kovac's lane (receipt: `git ls-remote` on chaucer-archive → `01573a6e8a2d72b686c4a48bd792ee28f5c2b7b1 refs/heads/edgars-life`; re-verified this run: Life origin = de0la0cruz/chaucer-archive, local main at 01573a6, no upstream set). Remaining, exactly: (a) upstream tracking not set on the Edgar's Life top-level repo; (b) the 2 nested Life repos + master-list-update-2026-12-24 still have no remote. Owner: Git & Mirrors lane / Piotr Rothwell with the owning lanes. No longer dependent on Edgar.
- **Lesson:** A repo with no remote is one disk failure from loss; its local-only state is stated wherever it is cited.

### SF-24 — [F4, Piotr Rothwell] Main Chaucer repo is dirty: 34 porcelain lines (0 staged, 8 unstaged modified, 26 untracked), HEAD bfc723a1
- **Severity:** misleads
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Piotr Rothwell)
- **Owner:** Main repo lane / Chaucer
- **State:** OPEN — re-verified Dec 25 PM with NEW count: 63 porcelain lines (0 staged / 13 unstaged / 50 untracked), HEAD bfc723a1 (was 34 at the morning sweep); routed to Main repo lane / Chaucer
- **Lesson:** Dirt in the main tree is reported as a count with classes, never as 'some changes'.

### SF-25 — [F5, Piotr Rothwell] Nested independent repos appear in the main repo only as single untracked directories
- **Severity:** misleads
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Piotr Rothwell)
- **Owner:** Main repo lane
- **State:** OPEN — re-verified Dec 25 PM (the same 4 nested-repo untracked lines persist in main status); routed to Main repo lane
- **Lesson:** A nested repo is named as a repo wherever the parent tree is described.

### SF-26 — [F6, Piotr Rothwell] voice-transcripts-clone has two unstaged deletions
- **Severity:** misleads
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Piotr Rothwell)
- **Owner:** Voice transcripts lane
- **State:** OPEN — re-verified Dec 25 PM (both unstaged deletions still present in voice-transcripts-clone @ 949daac); routed to Voice transcripts lane — deletions sit only with a named reason/owner, still owed
- **Lesson:** Deletions sit unstaged only with a named reason and owner.

### SF-27 — [F7, Piotr Rothwell] Synchrony repo has one unstaged modification (INDEX.md)
- **Severity:** misleads
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Piotr Rothwell)
- **Owner:** Synchrony lane
- **State:** OPEN — re-verified Dec 25 PM (Synchrony @ e3bee6b still carries the unstaged INDEX.md modification); routed to Synchrony lane
- **Lesson:** One-file dirt is still dirt; it is named, not rounded away.

### SF-28 — [F8, Piotr Rothwell] Mirror state on other hosts / iCloud is not readable from this VM - gap, not a verified state
- **Severity:** misleads
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Piotr Rothwell)
- **Owner:** Mirror lane / Honoria Lindqvist
- **State:** OPEN — FIX-PREPARED Dec 25 PM with new evidence: iCloud still unreadable from the VM, but the Studio transfer queue IS readable — sweep-and-fix job 20261225-121910-sweep-and-fix-11036 (re-queued 14:44 ET on Edgar's approval) rsynced exit=0 then FAILED read-back-mismatch (19:44:46 UTC) and sits in failed/. Next act: re-queue under the fixed directory read-back logic at the transfer-queue durable-fix cutover (owner: transfer-queue lane). NOT resubmitted in this run, per orders
- **Lesson:** Unreachable surfaces are reported as gaps with the route that failed.

### SF-29 — [F9, Piotr Rothwell] Edgar's relationships/ - not checked by order (execution-risk flag); no git run inside it
- **Severity:** misleads
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Piotr Rothwell)
- **Owner:** Coordinator
- **State:** OPEN — unchanged Dec 25 PM: folder confirmed present by plain listing only (4 files + 3 subfolders); NOT-CHECKED-BY-ORDER stands; no git run inside it
- **Lesson:** A not-checked surface stays labelled not-checked; the flag is part of the record.

### SF-30 — [F10, Piotr Rothwell] Twelve detached-HEAD worktrees .wt221-.wt258 inside the Chaucer tree, all clean, none with upstream; two share HEAD e689886b
- **Severity:** cosmetic
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Piotr Rothwell)
- **Owner:** Git-tree lanes
- **State:** FIXED-BY-RECORD Dec 25 PM — census re-verified identical (12 .wt* dirs, all clean, HEADs unchanged, .wt256/.wt258 share e689886b; worktree list 53 lines bounded) and the 12 worktrees now stand named with HEADs in Piotr Rothwell's packet, per this finding's lesson; no state changed on disk
- **Lesson:** Detached worktrees carry their lane name in the record, or they read as debris.

### SF-31 — [F11, Piotr Rothwell] master-list-update-2026-12-24 lane worktrees have no remote and no upstream
- **Severity:** cosmetic
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Piotr Rothwell)
- **Owner:** Master list lane
- **State:** OPEN — re-verified Dec 25 PM (all 5 master-list lane worktrees clean, HEADs unchanged, no remote/upstream on any); routed to Master list lane — record must state local-only-by-design or link them
- **Lesson:** Lane worktrees are local-only by design or linked; the record says which.

### SF-32 — [F12, Piotr Rothwell] sweep-and-fix/ was not yet its own git repo at sweep time (expected; coordinator builds it)
- **Severity:** cosmetic
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Piotr Rothwell)
- **Owner:** Coordinator (Emrys)
- **State:** FIXED IN BUILD - see FIXES.md
- **Lesson:** A lane folder becomes a git tree at build time, with the build recorded.

### SF-33 — [F1, Elior Benally] Sweep & Fix's own COSMOS-LEDGER.md (and FINDINGS.md / FIXES.md) did not exist at sweep time, so findings could not be dual-entered into the lane chain as ordered
- **Severity:** blocks work
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Elior Benally)
- **Owner:** Coordinator (Emrys)
- **State:** FIXED IN BUILD - see FIXES.md
- **Lesson:** A lane's ledger files are created in the same act as its first finding, not at integration.

### SF-34 — [F2, Elior Benally] Main Cosmos ledger is stale: head seq 9176, Dec 18, 11:47 AM ET - no Dec 19-25 entries
- **Severity:** misleads
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Elior Benally)
- **Owner:** Cosmos lane
- **State:** OPEN — re-verified Dec 25 PM (main Cosmos ledger still 4,512,855 B / 9,176 lines; head seq 9176, 2026-12-18 11:47 ET, hash 05e91962…); routed to Cosmos lane; no append made by this run
- **Lesson:** A ledger whose head is a week old is reported as stale wherever its counts are quoted.

### SF-35 — [F3, Elior Benally] Cosmos 'working mirror' (Apps copy) diverges from canonical: 7,166 lines / 3,395,776 B vs 9,176 / 4,512,855 B - gap 2,010 entries, despite the record saying it is kept identical
- **Severity:** misleads
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Elior Benally)
- **Owner:** Cosmos lane
- **State:** OPEN — FIX-PREPARED Dec 25 PM (canonical 9,176 lines vs Apps mirror 7,166 — gap 2,010 — re-measured unchanged; CONSOLIDATED-APPS 1,123; total-archive 123; exact stamp/read-back line per copy drafted in Elior Benally's packet); routed to Cosmos lane; no mirror overwritten
- **Lesson:** 'Kept identical' is a claim that survives only with a same-day size + line-count read-back.

### SF-36 — [F4, Elior Benally] Dual-ledger spot check: 4 of 5 Dec 24 day-log actions have no twin in master-task-list.md
- **Severity:** misleads
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Elior Benally)
- **Owner:** Double-ledger lane / Supervisor
- **State:** FIXED Dec 25 PM — verified: the four missing Dec 24 twins appended verbatim to master-task-list.md by the coordinator at integration (grep count of 'Twin — Dec 24 day log' = 4); lines drafted by Elior Benally
- **Lesson:** The day log and the master list are reconciled nightly; a missing twin is a defect the same day.

### SF-37 — [F5, Elior Benally] Both standing blocks absent from all 4 in-scope handoffs/ files (they predate the Dec 22 rule; 0 agents/*/HANDOFF*.md exist)
- **Severity:** misleads
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Elior Benally)
- **Owner:** Handoff lanes
- **State:** OPEN — FIX-PREPARED Dec 25 PM (all 4 in-scope handoffs/ files still 0 for both standing blocks; 0 agents/*/HANDOFF*.md; exact PRE-RULE label line drafted in Elior Benally's packet); routed to Handoff lanes
- **Lesson:** Files predating a standing-block rule are labelled pre-rule, so absence is not mistaken for compliance or breach.

### SF-38 — [F6, Elior Benally] None of the five new Sweep & Fix sub-agents (Wystan Pryce, Galina Petrova, Piotr Rothwell, Elior Benally, Astrid Nyholm) appears in agents/INDEX.md or the ALL-SPAWNS registry
- **Severity:** misleads
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Elior Benally)
- **Owner:** Steer / Chaucer registry lane
- **State:** FIXED Dec 25 PM — verified: 5 RECORD files created in chaucers-sub-agents/ALL-SPAWNS-REGISTRY/ (Wystan Pryce 952 B, Galina Petrova 952 B, Piotr Rothwell 936 B, Elior Benally 970 B, Astrid Nyholm 941 B) in the registry's existing format; registry INDEX carries a dated superseding note + 5 rows; Registered 264 → 269; RECORD-*.md on disk = 271 (269 + 2 UNNAMED). Disposition: sub-agents register in ALL-SPAWNS, not as rows in agents/INDEX.md. Fix by Elior Benally
- **Lesson:** A spawn is registered in the same act as its folder creation; an unregistered agent is invisible to the next search.

### SF-39 — [F7, Elior Benally] Agents INDEX header counts stale by one (claims 81 rows / 77 agents; parsed 82 rows / 78 unique slugs; the 4 duplicate slugs are documented re-spawn rows, no collision)
- **Severity:** cosmetic
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Elior Benally)
- **Owner:** Registry lane
- **State:** FIXED Dec 25 PM — verified: agents/INDEX.md header corrected 81 rows / 77 agents → 82 rows / 78 agents (re-parse after edit: 82 rows / 78 unique slugs; the 4 duplicate slugs are the documented re-spawn rows, no collision). Fix by Elior Benally
- **Lesson:** Registry headers are recomputed at each registration, not carried forward.

### SF-40 — [F8, Elior Benally] Ledger proliferation: 55 files / 242,419,439 B in the canonical Cosmos ledger folder, plus dozens of staging copies outside Chaucer
- **Severity:** cosmetic
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Elior Benally)
- **Owner:** Cosmos lane
- **State:** OPEN — FIX-PREPARED Dec 25 PM (ledger folder re-counted: 55 files / 242,419,439 B, unchanged; NOT-LIVE marker README text drafted in Elior Benally's packet); routed to Cosmos lane; nothing written into that folder
- **Lesson:** A ledger folder holds the ledger; staging copies live under a staging name.

## Standing fact appended Dec 25, 2026, ~3:35 PM ET (Edgar's ruling; superseding note, appended only)

- **This folder is essential canon.** The sweep-and-fix folder (~/workspace/Chaucer/sweep-and-fix/) is the repair crew's canonical record — the findings catalog and the fix receipts for the whole Chaucer tree — and it stays within the tree as canon.
- **The Studio-side nested copy is its designated backup mirror.** The copy at CloudDocs/Chaucer/sweep-and-fix/sweep-and-fix/ on the Studio (landed one level deep by the rsync-nesting bug) is NOT a defect to remove: by Edgar's ruling it is kept as this folder's backup mirror, refreshed daily by the sharding run. Never move it, never delete it, never treat its nested location as a finding.
- **Bearing on SF-28:** SF-28's mirror leg stands as recorded (the Dec 25 queue job failed read-back on the nesting cause); the refresh route for the designated mirror is the daily sharding run, and the re-queue at the transfer-queue durable-fix cutover remains the transfer-queue lane's step. The nested copy's existence and location are settled by this ruling, not by SF-28.
