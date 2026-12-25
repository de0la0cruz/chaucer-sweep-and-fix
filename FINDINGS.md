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
- **State:** OPEN
- **Lesson:** Every census states its basis: main tree and .wt* worktrees counted apart, always.

### SF-02 — [WP-02, Wystan Pryce] Apps/the-40-hosts recorded FOUNDED in master-task-list.md; the folder does not exist
- **Severity:** blocks work
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Wystan Pryce)
- **Owner:** Apps lane / Chaucer
- **State:** OPEN
- **Lesson:** A FOUNDED claim is verified by an ls of the folder in the same act.

### SF-03 — [WP-03, Wystan Pryce] HOW-TO-WORK-WITH-EDGAR-SUPPLEMENT-2026-12-22-FATHER.md, named as a deliverable, is absent from the tree
- **Severity:** misleads
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Wystan Pryce)
- **Owner:** Records lane / Honoria Lindqvist
- **State:** OPEN
- **Lesson:** A deliverable named in a task list is read back at its path before the entry closes.

### SF-04 — [WP-04, Wystan Pryce] 16 truly broken concrete paths across the 33 top-level *.md files (1,092 paths checked)
- **Severity:** misleads
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Wystan Pryce)
- **Owner:** Records lane / owning file owners
- **State:** OPEN
- **Lesson:** Paths in standing files are swept mechanically, not trusted by age.

### SF-05 — [WP-05, Wystan Pryce] 36 agent-name basenames duplicated across agents/ and chaucers-sub-agents/ (98 instances)
- **Severity:** misleads
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Wystan Pryce)
- **Owner:** Steer / Dashiell Rowan
- **State:** OPEN
- **Lesson:** Two homes for one name are named as two homes wherever the agent is cited.

### SF-06 — [WP-06, Wystan Pryce] 12/12 theme folders lack README/REFERENCE/PLAY-CARD under the app standard (36 files); theme practice is INSTRUCTIONS + MEMBERS
- **Severity:** cosmetic
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Wystan Pryce)
- **Owner:** Themes lane / Mirabel Quinn
- **State:** OPEN
- **Lesson:** State which standard a folder family actually follows; do not grade it against a standard it never adopted.

### SF-07 — [WP-07, Wystan Pryce] POINTER.md files: 0 broken of 48 testable; 13 point to Mac Studio paths, unverifiable from this VM
- **Severity:** cosmetic
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Wystan Pryce)
- **Owner:** Records lane
- **State:** OPEN
- **Lesson:** An off-host pointer is labelled unverifiable-from-here, never silently counted as sound.

### SF-08 — [WP-08, Wystan Pryce] 84 empty directories outside .git internals (70 in CERG-R(ASe)LDLOMLAN SOURCE, 9 in _incoming/)
- **Severity:** cosmetic
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Wystan Pryce)
- **Owner:** CERG lane / owning folders
- **State:** OPEN
- **Lesson:** Empty folders are either seeded with their charter file or named as placeholders.

### SF-09 — [F-01, Galina Petrova] SOP drift: 14 of 15 main-tree copies of SOP-CONSOLIDATED.md differ from the canonical root copy (6 distinct versions)
- **Severity:** misleads
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Galina Petrova)
- **Owner:** SOP lane / Supervisor
- **State:** OPEN
- **Lesson:** One canonical copy governs; every mirror carries its source hash so drift is visible at a glance.

### SF-10 — [F-02, Galina Petrova] GODISALIVE: the Chaucer root copy is NOT canonical v7 - 111,005 B vs canonical 111,000 B (+5 B: blank line L340, '---' L388)
- **Severity:** misleads
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Galina Petrova)
- **Owner:** GODISALIVE lane
- **State:** OPEN
- **Lesson:** A canonical file is verified by hash at its point of use, not by its name.

### SF-11 — [F-03, Galina Petrova] GODISALIVE: 11 further in-tree copies in 3 older versions, none identical to canonical
- **Severity:** misleads
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Galina Petrova)
- **Owner:** GODISALIVE lane
- **State:** OPEN
- **Lesson:** Copies of a canonical text carry version + hash stamps, or they are not copies but drafts.

### SF-12 — [F-04, Galina Petrova] GODISALIVE: 284 copies workspace-wide (presync/worktree archives)
- **Severity:** cosmetic
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Galina Petrova)
- **Owner:** Archive lane
- **State:** OPEN
- **Lesson:** Unscoped finds over archive trees return archives; scope every canonical lookup.

### SF-13 — [F-05, Galina Petrova] Agent totals: 66 vs 77 vs 82 agent folders on disk stand as current in different records
- **Severity:** misleads
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Galina Petrova)
- **Owner:** Steer / Dashiell Rowan
- **State:** OPEN
- **Lesson:** Every roster count names its counting basis and its date.

### SF-14 — [F-06, Galina Petrova] Subchildren count: MEMORY.md says 264; live nested count is 267; counting basis nowhere stated
- **Severity:** misleads
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Galina Petrova)
- **Owner:** Steer / Dashiell Rowan
- **State:** OPEN
- **Lesson:** A count without a stated basis is a claim, not a receipt.

### SF-15 — [F-07, Galina Petrova] Master task list header counts are a Dec 1 snapshot (402 entries) at the head of a file that reached ENTRY 449
- **Severity:** misleads
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Galina Petrova)
- **Owner:** Master list lane / Supervisor
- **State:** OPEN
- **Lesson:** Headers of growing files are re-stamped at each consolidation, or labelled as snapshots with dates.

### SF-16 — [F-08, Galina Petrova] Dioses de Mexico canon: 940 (implemented: SERIES.md + plan-188.jsonl, 940 rows) vs 1001 (topic files, recorded superseding) - both stand as 'ruled'; MEMORY.md holds 1001 as unconfirmed, ruling owed
- **Severity:** blocks work
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Galina Petrova)
- **Owner:** Edgar's ruling owed
- **State:** OPEN
- **Lesson:** Two 'ruled' numbers for one canon means no ruling has landed; production follows the disk, reporting follows neither until Edgar rules.

### SF-17 — [F-09, Galina Petrova] Historias canon: Chaucer-tree copies state 6,969 governs and the 188 map moved to Bodas; current SERIES.md states the opposite (6,969 superseded, 188 map stands under 940)
- **Severity:** blocks work
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Galina Petrova)
- **Owner:** Edgar's ruling owed
- **State:** OPEN
- **Lesson:** A supersession must land in the production file itself, not only in the copies around it.

### SF-18 — [F-10, Galina Petrova] READER-ENTRY.md presents a Dec 1 size snapshot (5.6 GB) as current; the tree is now 41 GB live
- **Severity:** misleads
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Galina Petrova)
- **Owner:** Records lane
- **State:** OPEN
- **Lesson:** Size claims in entry documents are re-measured at read time or dated.

### SF-19 — [F-11, Galina Petrova] Standing files carrying dated snapshots in present tense: 4 of 10 sampled top-level .md files
- **Severity:** misleads
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Galina Petrova)
- **Owner:** Records lane / file owners
- **State:** OPEN
- **Lesson:** Present tense in a standing file is a promise; snapshots wear their dates.

### SF-20 — [F-12, Galina Petrova] CONTEXT-DUMP-2026-12-15.md carries a superseded avatar description - correctly date-labelled snapshot
- **Severity:** cosmetic
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Galina Petrova)
- **Owner:** Records lane
- **State:** OPEN
- **Lesson:** A labelled snapshot is honest; the risk is only in re-use - cite snapshots by date.

### SF-21 — [F1, Piotr Rothwell] Git LFS is not available on this VM, so LFS state cannot be verified here
- **Severity:** blocks work
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Piotr Rothwell)
- **Owner:** Fleet lane / Leander Voss
- **State:** OPEN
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
- **State:** OPEN
- **Lesson:** A repo with no remote is one disk failure from loss; its local-only state is stated wherever it is cited.

### SF-24 — [F4, Piotr Rothwell] Main Chaucer repo is dirty: 34 porcelain lines (0 staged, 8 unstaged modified, 26 untracked), HEAD bfc723a1
- **Severity:** misleads
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Piotr Rothwell)
- **Owner:** Main repo lane / Chaucer
- **State:** OPEN
- **Lesson:** Dirt in the main tree is reported as a count with classes, never as 'some changes'.

### SF-25 — [F5, Piotr Rothwell] Nested independent repos appear in the main repo only as single untracked directories
- **Severity:** misleads
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Piotr Rothwell)
- **Owner:** Main repo lane
- **State:** OPEN
- **Lesson:** A nested repo is named as a repo wherever the parent tree is described.

### SF-26 — [F6, Piotr Rothwell] voice-transcripts-clone has two unstaged deletions
- **Severity:** misleads
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Piotr Rothwell)
- **Owner:** Voice transcripts lane
- **State:** OPEN
- **Lesson:** Deletions sit unstaged only with a named reason and owner.

### SF-27 — [F7, Piotr Rothwell] Synchrony repo has one unstaged modification (INDEX.md)
- **Severity:** misleads
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Piotr Rothwell)
- **Owner:** Synchrony lane
- **State:** OPEN
- **Lesson:** One-file dirt is still dirt; it is named, not rounded away.

### SF-28 — [F8, Piotr Rothwell] Mirror state on other hosts / iCloud is not readable from this VM - gap, not a verified state
- **Severity:** misleads
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Piotr Rothwell)
- **Owner:** Mirror lane / Honoria Lindqvist
- **State:** OPEN
- **Lesson:** Unreachable surfaces are reported as gaps with the route that failed.

### SF-29 — [F9, Piotr Rothwell] Edgar's relationships/ - not checked by order (execution-risk flag); no git run inside it
- **Severity:** misleads
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Piotr Rothwell)
- **Owner:** Coordinator
- **State:** OPEN
- **Lesson:** A not-checked surface stays labelled not-checked; the flag is part of the record.

### SF-30 — [F10, Piotr Rothwell] Twelve detached-HEAD worktrees .wt221-.wt258 inside the Chaucer tree, all clean, none with upstream; two share HEAD e689886b
- **Severity:** cosmetic
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Piotr Rothwell)
- **Owner:** Git-tree lanes
- **State:** OPEN
- **Lesson:** Detached worktrees carry their lane name in the record, or they read as debris.

### SF-31 — [F11, Piotr Rothwell] master-list-update-2026-12-24 lane worktrees have no remote and no upstream
- **Severity:** cosmetic
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Piotr Rothwell)
- **Owner:** Master list lane
- **State:** OPEN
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
- **State:** OPEN
- **Lesson:** A ledger whose head is a week old is reported as stale wherever its counts are quoted.

### SF-35 — [F3, Elior Benally] Cosmos 'working mirror' (Apps copy) diverges from canonical: 7,166 lines / 3,395,776 B vs 9,176 / 4,512,855 B - gap 2,010 entries, despite the record saying it is kept identical
- **Severity:** misleads
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Elior Benally)
- **Owner:** Cosmos lane
- **State:** OPEN
- **Lesson:** 'Kept identical' is a claim that survives only with a same-day size + line-count read-back.

### SF-36 — [F4, Elior Benally] Dual-ledger spot check: 4 of 5 Dec 24 day-log actions have no twin in master-task-list.md
- **Severity:** misleads
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Elior Benally)
- **Owner:** Double-ledger lane / Supervisor
- **State:** OPEN
- **Lesson:** The day log and the master list are reconciled nightly; a missing twin is a defect the same day.

### SF-37 — [F5, Elior Benally] Both standing blocks absent from all 4 in-scope handoffs/ files (they predate the Dec 22 rule; 0 agents/*/HANDOFF*.md exist)
- **Severity:** misleads
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Elior Benally)
- **Owner:** Handoff lanes
- **State:** OPEN
- **Lesson:** Files predating a standing-block rule are labelled pre-rule, so absence is not mistaken for compliance or breach.

### SF-38 — [F6, Elior Benally] None of the five new Sweep & Fix sub-agents (Wystan Pryce, Galina Petrova, Piotr Rothwell, Elior Benally, Astrid Nyholm) appears in agents/INDEX.md or the ALL-SPAWNS registry
- **Severity:** misleads
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Elior Benally)
- **Owner:** Steer / Chaucer registry lane
- **State:** OPEN
- **Lesson:** A spawn is registered in the same act as its folder creation; an unregistered agent is invisible to the next search.

### SF-39 — [F7, Elior Benally] Agents INDEX header counts stale by one (claims 81 rows / 77 agents; parsed 82 rows / 78 unique slugs; the 4 duplicate slugs are documented re-spawn rows, no collision)
- **Severity:** cosmetic
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Elior Benally)
- **Owner:** Registry lane
- **State:** OPEN
- **Lesson:** Registry headers are recomputed at each registration, not carried forward.

### SF-40 — [F8, Elior Benally] Ledger proliferation: 55 files / 242,419,439 B in the canonical Cosmos ledger folder, plus dozens of staging copies outside Chaucer
- **Severity:** cosmetic
- **Surface:** ~/workspace/Chaucer/ (detail + proof: lanes/ section file of Elior Benally)
- **Owner:** Cosmos lane
- **State:** OPEN
- **Lesson:** A ledger folder holds the ledger; staging copies live under a staging name.
