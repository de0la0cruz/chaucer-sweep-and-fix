# Wystan Pryce — Structure & Paths Findings

- **Lane:** Structure & Paths Reader, sub-agent of Emrys Calloway (Sweep & Fix lead)
- **Ordered by:** Edgar, Dec 25, 2026, 10:35 AM ET. Step 0 completed and logged in my ACTIVITY.md at 10:40 AM EST (America/Detroit) before any finding work.
- **Scope:** `~/workspace/Chaucer/` — read-only. I find and prove; I do not fix.
- **Run time:** Dec 25, 2026, ~10:40–10:45 AM EST.
- **Finding count by severity:** 8 findings — **blocks work: 1 · misleads: 4 · cosmetic: 3**

---

## Baseline census (not a finding — the ground every count below stands on)

Proof commands, run in `~/workspace/Chaucer/`:

```
ls -1  | wc -l                                  → 111   (visible top-level entries)
ls -1A | wc -l                                  → 126   (111 + 15 hidden: .git, .gitattributes, .gitignore, 12 × .wt*)
find . -type f | wc -l                          → 273,954  (including .git)
find . -path ./.git -prune -o -type f -print | wc -l → 268,583  (excluding .git)
find ./.git -type f | wc -l                     → 5,371
find . -type d | wc -l                          → 71,917   (including "." and .git)
find . -path ./.git -prune -o -type d -print | wc -l → 71,516  (excluding .git internals, including ".")
du -sh .                                        → 41G total; 37G excluding .git
```

Arithmetic checks: 273,954 − 5,371 = 268,583 ✓. 71,917 − 401 (.git dirs) − 1 (".") = 71,515 real directories excluding .git ✓ (= 71,516 − 1 for "." itself).

**Verified clean (no finding):** all 79 folders directly under `Apps/` hold all four canonical files — README.md, REFERENCE.md, INSTRUCTIONS.md, PLAY-CARD.md present 79/79 each, missing 0/79 each (79 folders × 4 files = 316/316 present). Relative Markdown links in the top-level `*.md` files: 4 checked, 0 broken (all four point to existing `docs/…` files, from INSTRUCTIONS.md and SOP-PLAYABLE-INSTAGRAM-CHAT-2026-12-21.md).

---

## WP-01 — Twelve hidden git worktrees (.wt*) silently multiply the tree

- **Severity:** misleads
- **Proof:** `ls -1A ~/workspace/Chaucer/` shows 12 hidden directories: .wt221, .wt228, .wt241, .wt244, .wt246, .wt248, .wt249, .wt251, .wt252, .wt253, .wt256, .wt258. Per-worktree counts (`find <dir> -type f | wc -l`): 17,574 / 17,581 / 17,594 / 17,597 / 17,599 / 17,601 / 17,602 / 17,604 / 17,605 / 17,606 / 17,609 / 17,609 files; 4,378 dirs each.
- **Count with arithmetic:** worktree files sum = 211,181. Main tree (excluding .git and .wt*) = 57,402 files. 57,402 + 211,181 = 268,583 ✓ (matches the census). So **211,181 / 268,583 = 78.6% of all files in the folder are worktree copies**, and 4,378 × 12 = 52,536 of 71,516 directories (73.5%) are worktree directories. Any naive count, search, or mirror of `~/workspace/Chaucer/` reads the same record ~4.7 times (268,583 / 57,402 ≈ 4.68).
- **Lesson:** counts and searches over this tree must state whether .wt* is included, or every total misleads by ~4.7×.

## WP-02 — Apps/the-40-hosts is recorded as FOUNDED; the folder does not exist

- **Severity:** blocks work
- **Proof:** `master-task-list.md` line 5047: "FOUNDED (Edgar, Dec 8, ~8:11–8:12 AM ET): 40 named agents made… App: ~/workspace/Chaucer/Apps/the-40-hosts/ (README, REFERENCE, INSTRUCTIONS, PLAY-CARD, ROSTER, ENGINE-STATE, receipts)." Existence test: `test -d ~/workspace/Chaucer/Apps/the-40-hosts` → absent. `ls ~/workspace/Chaucer/Apps/ | grep hosts` returns only `hosts-watchtower`, `the-66-hosts`, `the-88-hosts-board`.
- **Count:** 1 claimed app folder, 0 present; the same broken path is cited in 2 top-level records (MASTER-TASK-LIST-2026-12-24.md and master-task-list.md).
- **Lesson:** a FOUNDED stamp needs a read-back of the folder it names; anyone sent to this app is sent to nothing.

## WP-03 — The Dec 22 fatherhood supplement file named as a deliverable is absent

- **Severity:** misleads
- **Proof:** `MASTER-TASK-LIST-2026-12-24.md` line 7088 names the deliverable `~/workspace/Chaucer/HOW-TO-WORK-WITH-EDGAR-SUPPLEMENT-2026-12-22-FATHER.md`. Test: `find ~/workspace/Chaucer -path '*/.wt*' -prune -o -name "HOW-TO-WORK-WITH-EDGAR-SUPPLEMENT*" -print` → no output (rc=0). The file that does exist at top level is `EDGAR-AS-A-FATHER-SOP.md` — a different name.
- **Count:** 1 named deliverable path, 0 files found.
- **Lesson:** handoffs citing the supplement by this path will fail to open it; the record should name the SOP file that actually exists, or the supplement should be filed under its recorded name. (Ruling belongs to Emrys/Edgar; I do not rename.)

## WP-04 — Broken concrete paths in the top-level *.md files

- **Severity:** misleads
- **Proof:** extraction over the 33 top-level `*.md` files of `~/workspace/Chaucer/` only (Python `re` over `~/workspace/…` and `/home/hatch/workspace/…` mentions + Markdown relative links, each tested with `os.path.exists` after `expanduser`): 1,088 absolute path mentions + 4 relative links = 1,092 checked; 157 raw broken mentions. Refining to workspace paths only: 66 broken mentions = 58 unique (source, path) pairs = **18 unique concrete paths + 15 unique template/glob paths** (the remaining 157 − 66 = 91 raw broken mentions are `~/Desktop`, `~/Library`, `~/Downloads`, `~/.Trash`, and dot-home paths — Mac-host or system paths, not testable as VM structure and not counted here).
- **The 18 unique concrete broken paths** (source files in parentheses; master-task-list.md and MASTER-TASK-LIST-2026-12-24.md carry most of them as a pair):
  1. `~/workspace/Chaucer/Apps/the-40-hosts/` — see WP-02 (both master lists)
  2. `~/workspace/Chaucer/HOW-TO-WORK-WITH-EDGAR-SUPPLEMENT-2026-12-22-FATHER.md` — see WP-03
  3. `~/workspace/muse-ai-archive/Cosmos` (CONTEXT-DUMP-2026-12-15.md; both master lists)
  4. `~/workspace/muse-ai-archive/Apps/operations-command.html` (LESSONS-AND-IMPROVEMENTS.md)
  5. `~/workspace/muse-ai-archive/Apps/mental-health-path.html` (both master lists)
  6. `~/workspace/muse-ai-archive/Apps/philosophy-path.html` (both master lists)
  7. `~/workspace/muse-ai-archive/Apps/posting-command-deck.html` (both master lists)
  8. `~/workspace/neopostmodernism-podcast/release-log.md` (LESSONS-AND-IMPROVEMENTS.md, ×5 mentions)
  9. `~/workspace/sop-modus-operandi-CURRENT.txt` (CONTEXT-DUMP-2026-12-15.md)
  10. `~/workspace/cosmos-ledger.merged-2026-12-15.jsonl` (agent-context-export-2026-12-15.md)
  11. `~/workspace/court-reads-2026-12-01.md` (both master lists)
  12. `~/workspace/dioses-de-mexico/part-01/` (both master lists)
  13. `~/workspace/dioses-de-mexico/part-01/script.txt` (both master lists)
  14. `~/workspace/vaginal-folds-read/french/vaginal-folds-part1-fr.mp4` (both master lists)
  15. `~/workspace/application-materials/cover-letter-es.txt/.md` (both master lists)
  16. `~/workspace/application-materials/cover-letter-fr.txt/.md` (both master lists)
- **Count with arithmetic:** 18 unique concrete paths listed above include 2 extraction artefacts, leaving **16 truly broken**: `~/workspace/Chaucer/Edgar` is the extractor splitting `Edgar's Life` at the apostrophe (the real folder `~/workspace/Chaucer/Edgar's Life/` exists — verified), and `~/workspace/Chaucer/CERG-R(ASe` is the extractor splitting at the parenthesis (the real folder is `CERG-R(ASe)LDLOMLAN SOURCE/`). 18 − 2 artefacts = 16 broken; 2 of the 16 are WP-02/WP-03, leaving 14 further broken paths.
- **Not bugs (excluded, named so they are not re-counted):** 15 unique template/glob paths — e.g. `~/workspace/Chaucer/agents/<slug>/CONTEXT.md`, `~/workspace/Chaucer/oversight-agent-reports/EXPORT-LIST-YYYY-MM-DD.md`, `~/workspace/daily-five/daily-five-YYYY-MM-DD.md`, `~/workspace/Chaucer/agents/*`, `~/workspace/chaucer-copy-manifests/*.tsv`. These are patterns, not addresses.
- **Lesson:** the two master lists are near-copies, so every broken path in one is duplicated in the other — fix once, in both, or the count never falls.

## WP-05 — Duplicate agent folder names across agents/ and chaucers-sub-agents/

- **Severity:** misleads
- **Proof:** Python `os.walk` over `agents/` + `chaucers-sub-agents/`: 599 child directories, 462 unique basenames, **61 basenames appearing under more than one parent (198 folder instances)**.
- **Count with arithmetic:** 61 duplicate basenames − 25 structural basenames (`sub-agents` ×45 instances, `_incoming` ×5, `__pycache__` ×4, `packages`, `receipts`, `work`, and `part-01`…`part-19` ×2 each = 100 instances, not agents) = **36 agent-name basenames duplicated, 98 folder instances**. Examples: `marisol-venn` ×5, `cyprian-hale` ×4, `ines-duarte` ×4, `thaddeus-quill` ×4, `emrys-calloway` ×3 (agents/, agents/odile-marchand/sub-agents/, chaucers-sub-agents/), `isolde-ferreira` ×3, `tomas-rill` ×3, `wendelin-kraus` ×3. Full list in the run output (saved during the run at /tmp/wystan/dups.json; /tmp is ephemeral — the 36 names: anselm-vogt, auberon-hale, cassian-vellore, corin-ashworth, cyprian-hale, emrys-calloway, henrik-dahl, hugo-beaumont, ines-duarte, ingrid-solberg, isolde-fennwick, isolde-ferreira, lucien-hart, lucienne-barbeau, marisol-venn, mirek-ostrowski, mirela-stancu, noor-haddad, odette-fabre, ondine-marchetti, peregrine-holt, petra-lindqvist, remy-castellan, renzo-almeida, rosalind-fenn, rurik-anselm, sable-whitmore, saskia-verhoeven, seraphine-holt, thaddeus-quill, tobias-renn, tomas-rill, veradis-quill, wendelin-kraus, wren-halloway, ysabel-cordero).
- **Caveat:** some duplicates are the recorded fold/specialist-handover pattern (a POINTER.md in one home pointing at the live home — see WP-07); the finding is that the basename alone does not identify one agent's one folder, so any count or brief addressed by name alone can land in the wrong home.
- **Lesson:** address agents by full path, never by basename; a name search is not a registry check.

## WP-06 — Theme folders do not carry the app canonical file set

- **Severity:** cosmetic
- **Proof:** same presence test as the Apps census, over the 12 folders directly under `~/workspace/Chaucer/agents/themes/` (codex-handoff, coordinators, daily-series, engine, launch-and-protocol, les-bonheurs-production, posters, producers, records-and-mirrors, verifiers, voice-and-capture, writers-and-researchers): every folder has INSTRUCTIONS.md; every folder is missing README.md, REFERENCE.md, and PLAY-CARD.md.
- **Count with arithmetic:** 12 folders × 3 missing files = **36 missing canonical file instances**; complete folders 0/12 under the app standard.
- **Caveat (why cosmetic, not misleads):** all 12 theme folders do carry MEMBERS.md (12/12, verified `ls agents/themes/*/MEMBERS.md | wc -l` → 12), so the theme standard in practice appears to be INSTRUCTIONS + MEMBERS, not the app four-file set. If the app standard is meant to govern themes too, this becomes 36 owed files; that ruling is Emrys's/Edgar's, not mine.
- **Lesson:** state which canonical set governs which folder class, in the standard itself.

## WP-07 — POINTER.md files: none broken; 13 point off-host and cannot be verified from this VM

- **Severity:** cosmetic
- **Proof:** all POINTER.md files under `~/workspace/Chaucer/` (excluding .git internals): `find`/rglob count = **61**. For each, the first `~/workspace/…` or `/home/hatch/workspace/…` path inside was extracted and tested with `os.path.exists`.
- **Count with arithmetic:** 61 total = 48 agent pointers + 13 Apps pointers. **48/48 agent pointers resolve** (targets: chiefly `~/workspace/Chaucer/agents/camille-desjardins/`, `~/workspace/Chaucer/agents/vivienne-ashby/`, `~/workspace/Chaucer/chaucers-sub-agents/noor-haddad/`, `~/workspace/Chaucer/agents/honoria-lindqvist/SPECIALIST-HANDOVER.md`) — **0 broken**. The 13 Apps pointers (1 in `Apps/from-studio-edgars-ai-applications/` + the same file copied into 12 .wt* worktrees) name Mac Studio paths (`/Users/edgardelacruz/Desktop/…`, `/Users/edgardelacruz/Library/Mobile…`) — off-host targets, **unverifiable from this VM, not counted as broken**.
- **Lesson:** a pointer to another host should say so in its first line, so a VM-side check does not read it as a missing local target.

## WP-08 — Empty directories: 84 outside .git internals, concentrated in the CERG source tree

- **Severity:** cosmetic
- **Proof:** `find . -path ./.git -prune -o -type d -empty -print` → 108 lines. That command prunes only the top-level .git; removing the 24 empty directories that are internals of nested .git directories (Apps/voice-transcripts/voice-transcripts-clone/.git 4, Synchrony/.git 4, Edgar's Life nested .git dirs 12, master-list-update-2026-12-24/.git 4) gives the task-scoped count: 108 − 24 = **84**.
- **Count with arithmetic, by area:** CERG-R(ASe)LDLOMLAN SOURCE 70 + _incoming 9 + Apps 2 + Edgar's Life (DAEMON/processed) 1 + source-folders (cerg-reading/uploads-copy) 1 + sweep-and-fix/lanes 1 = 84 ✓. Zero empty directories inside the .wt* worktrees.
- **First 50 (of 84):**
  1. Apps/the-66-hosts/hidden_files/staging-281
  2. Apps/the-88-hosts-board/hidden_files
  3. source-folders/cerg-reading/uploads-copy
  4. _incoming/data-json
  5. _incoming/misc
  6. _incoming/markdown
  7. _incoming/documents
  8. _incoming/archives-zip
  9. _incoming/media
  10. _incoming/logs
  11. _incoming/binaries
  12. _incoming/scripts
  13. CERG-R(ASe)LDLOMLAN SOURCE/THIRD PARTY SOUCRE CANON/Derrida/Le Blanche Mythologie.pages/Data
  14. CERG-R(ASe)LDLOMLAN SOURCE/THIRD PARTY SOUCRE CANON/Derrida/Le siecle et le pardon (1999)   Derrida.pages/Data
  15. CERG-R(ASe)LDLOMLAN SOURCE/THIRD PARTY SOUCRE CANON/Derrida/Politics and Friendship (1997)   Derrida.pages/Data
  16. CERG-R(ASe)LDLOMLAN SOURCE/THIRD PARTY SOUCRE CANON/Derrida/The is No One Narcissism (1987)  Derrida.pages/Data
  17. CERG-R(ASe)LDLOMLAN SOURCE/THIRD PARTY SOUCRE CANON/Derrida/La Mythologie Blance [2] l'Ellipse du Soleil.pages/Data
  18. CERG-R(ASe)LDLOMLAN SOURCE/THIRD PARTY SOUCRE CANON/Foucault/French/L'Herméneutique du sujet (cours 1) (1982)   Foucault.pages/Data
  19. CERG-R(ASe)LDLOMLAN SOURCE/THIRD PARTY SOUCRE CANON/Lenin/What the 'Friends of the People' are and How They Fight Social-Democrats   Lenin.pages/Data
  20. CERG-R(ASe)LDLOMLAN SOURCE/THIRD PARTY SOUCRE CANON/Nietzsche/German
  21. CERG-R(ASe)LDLOMLAN SOURCE/THIRD PARTY SOUCRE CANON/Sophocles/Oedipus Tyrannus [greek] ln. 215-315.pages/Data
  22. CERG-R(ASe)LDLOMLAN SOURCE/THIRD PARTY SOUCRE CANON/Sophocles/Oedipus Tyrannus [greek] ln. 316-482.pages/Data
  23. CERG-R(ASe)LDLOMLAN SOURCE/THIRD PARTY SOUCRE CANON/Sophocles/Oedipus Tyrannus [greek] ln. 58-215 .pages/Data
  24. CERG-R(ASe)LDLOMLAN SOURCE/THIRD PARTY SOUCRE CANON/_Other authors/Althusser/Reading Capital. Part I.pages/Data
  25. CERG-R(ASe)LDLOMLAN SOURCE/THIRD PARTY SOUCRE CANON/_Other authors/Bockenforde
  26. CERG-R(ASe)LDLOMLAN SOURCE/THIRD PARTY SOUCRE CANON/_Other authors/Coleridge
  27. CERG-R(ASe)LDLOMLAN SOURCE/THIRD PARTY SOUCRE CANON/_Other authors/Dror
  28. CERG-R(ASe)LDLOMLAN SOURCE/THIRD PARTY SOUCRE CANON/_Other authors/Engle
  29. CERG-R(ASe)LDLOMLAN SOURCE/THIRD PARTY SOUCRE CANON/_Other authors/Hill
  30. CERG-R(ASe)LDLOMLAN SOURCE/THIRD PARTY SOUCRE CANON/_Other authors/Huang
  31. CERG-R(ASe)LDLOMLAN SOURCE/THIRD PARTY SOUCRE CANON/_Other authors/Lapide
  32. CERG-R(ASe)LDLOMLAN SOURCE/THIRD PARTY SOUCRE CANON/_Other authors/Late antiquity
  33. CERG-R(ASe)LDLOMLAN SOURCE/THIRD PARTY SOUCRE CANON/_Other authors/Leopardi
  34. CERG-R(ASe)LDLOMLAN SOURCE/THIRD PARTY SOUCRE CANON/_Other authors/Locke
  35. CERG-R(ASe)LDLOMLAN SOURCE/THIRD PARTY SOUCRE CANON/_Other authors/Maurer
  36. CERG-R(ASe)LDLOMLAN SOURCE/THIRD PARTY SOUCRE CANON/_Other authors/Rohde
  37. CERG-R(ASe)LDLOMLAN SOURCE/THIRD PARTY SOUCRE CANON/_Other authors/Syme
  38. CERG-R(ASe)LDLOMLAN SOURCE/THIRD PARTY SOUCRE CANON/_Other authors/Wahl
  39. CERG-R(ASe)LDLOMLAN SOURCE/THIRD PARTY SOUCRE CANON/_Other authors/Yeoman
  40. CERG-R(ASe)LDLOMLAN SOURCE/THIRD PARTY SOUCRE CANON/Books l
  41. CERG-R(ASe)LDLOMLAN SOURCE/01 Courthouse
  42. CERG-R(ASe)LDLOMLAN SOURCE/02 Clinic
  43. CERG-R(ASe)LDLOMLAN SOURCE/03 Accounts
  44. CERG-R(ASe)LDLOMLAN SOURCE/04 Workbench
  45. CERG-R(ASe)LDLOMLAN SOURCE/05 Study
  46. CERG-R(ASe)LDLOMLAN SOURCE/06 Library
  47. CERG-R(ASe)LDLOMLAN SOURCE/07 Gallery
  48. CERG-R(ASe)LDLOMLAN SOURCE/08 Household
  49. CERG-R(ASe)LDLOMLAN SOURCE/09 Files
  50. CERG-R(ASe)LDLOMLAN SOURCE/10 Workshop
  (Remaining 34: 20 more under CERG-R(ASe)LDLOMLAN SOURCE — 11 Practice, 12 Attic, 2026-08-17, 2026-08-18, 3090 Hunt, AGNG, AGNG2 P2 Blueprint, AGNG3Z_SOURCE_INTAKE_v0.1, AGNG_AI_HANDOFF_2026-09-14, Aphorism Reel Handoff, C0 Sessions, ChatGPT Export (01Sep2026), Downloads, GbotAR0/ag-ng-2-handoffs, Publish List, Reality Composer, Source, WORKFLOWS (as of 29Aug2026), WORKFLOWS as of Sep 13 2026, _HANDOFF.notes-activate.pack, agng-inbox-symphony-v1.0.0 (×2, one with " 2" suffix), agng-sector10/13/14 package shells (×7), cosmos-inbox-protocol, drafts, import-one — plus Edgar's Life/DAEMON/processed and sweep-and-fix/lanes, already counted in the area arithmetic above. Full machine list was written during the run to /tmp/wystan/empty.txt; /tmp is ephemeral.)
- **Note:** `sweep-and-fix/lanes` was empty when the find ran; this findings file is its first occupant, so that one entry self-resolves on delivery. The 9 empty `_incoming/*` trays and the CERG shells read as placeholders, not lost content — cosmetic.
- **Lesson:** empty placeholder shells should carry a one-line README or be excluded from completeness counts, so "empty" stops reading as "missing."

---

## Summary for Emrys Calloway

| # | Finding | Severity |
|---|---|---|
| WP-01 | 12 hidden .wt* worktrees = 78.6% of all files (211,181 / 268,583) | misleads |
| WP-02 | Apps/the-40-hosts recorded FOUNDED, folder absent | blocks work |
| WP-03 | Dec 22 fatherhood supplement deliverable path absent | misleads |
| WP-04 | 16 truly broken concrete paths in top-level *.md (14 beyond WP-02/03) | misleads |
| WP-05 | 36 agent-name basenames duplicated across the two agent trees (98 instances) | misleads |
| WP-06 | 12/12 theme folders missing README/REFERENCE/PLAY-CARD under the app standard (36 files); theme practice is INSTRUCTIONS + MEMBERS | cosmetic |
| WP-07 | POINTER.md: 0 broken of 48 testable; 13 point off-host (Studio), unverifiable from VM | cosmetic |
| WP-08 | 84 empty directories outside .git internals (70 in CERG SOURCE) | cosmetic |

**Totals: 8 findings — blocks work 1, misleads 4, cosmetic 3.** Verified clean: Apps canonical files 316/316; relative Markdown links 4/4; agent POINTER targets 48/48.

— Wystan Pryce, Structure & Paths Reader, Dec 25, 2026
