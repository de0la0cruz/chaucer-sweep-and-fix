# Fix Packet — Wystan Pryce (Structure & Paths), SF-01..SF-08

- **Agent:** Wystan Pryce, sub-agent of Emrys Calloway (coordinator). Steer: Dashiell Rowan, the 13th.
- **Order:** Edgar, Dec 25, 2026, ~3:15 PM ET — work the open Sweep & Fix findings.
- **Re-check time:** Dec 25, 2026, ~3:19–3:30 PM ET (America/Detroit), live on this VM.
- **Step 0:** Theme 7 learning doc, Wendelin Kraus folder heads, and GIT-TREE-PARALLELISM-SOP.md read; reading + collaboration with Emrys Calloway logged in my ACTIVITY.md.
- **Rule held:** no standing file edited, nothing deleted. Prepared corrections below are for the coordinator to route to owners.
- **Delivery note:** worktree `sweep-and-fix-wt-wystan` on branch `lane/fix-wystan-pryce` was created from main @ 470b97e, then an execution-risk flag was raised on that exec result; per the security notice I ran no further git commands inside it (no commit, no push). This packet is therefore filed in the main tree `lanes/` under the task's stated fallback. Coordinator: please move/commit it onto `lane/fix-wystan-pryce` after the flag is cleared, or merge as-is.

## SF-01 — .wt* worktrees multiply the tree — STILL-OPEN-ROUTED (with FIX-PREPARED wording)
- **Morning:** 12 × .wt*, 211,181 / 268,583 files = 78.6%; main 57,402; ratio ~4.68×.
- **Re-check (command + result):** `ls -1d ~/workspace/Chaucer/.wt*` → 12 (.wt221, .wt228, .wt241, .wt244, .wt246, .wt248, .wt249, .wt251, .wt252, .wt253, .wt256, .wt258). `find ~/workspace/Chaucer -path .git -prune -o -type f -print | wc -l` → 268,697 (+114 since morning). `find .wt* -type f | wc -l` → 211,181 (unchanged). Main excl. .git+.wt* → 57,527. 211,181 / 268,697 = 78.6%; 268,697 / 57,527 ≈ 4.67×. Condition holds, percentages unchanged.
- **Owner:** Structure lane / Chaucer (per FINDINGS.md).
- **FIX-PREPARED wording (for any census/count over this tree):** "Census basis: main tree only, .wt* worktrees excluded — 57,527 files (Dec 25, ~3:25 PM ET). Including the 12 .wt* worktrees the same folder holds 268,697 files, of which 211,181 (78.6%) are worktree copies; a count that does not state its basis reads the record ~4.7×."
- **Next act:** owner adopts the basis line in READER-ENTRY/census contexts; worktree retirement itself is a separate ruling, not prepared here.

## SF-02 — Apps/the-40-hosts recorded FOUNDED, folder absent — STILL-OPEN-ROUTED (with FIX-PREPARED correction)
- **Re-check:** `ls -d ~/workspace/Chaucer/Apps/the-40-hosts` → "No such file or directory". `ls Apps/ | grep -i hosts` → hosts-watchtower, the-66-hosts, the-88-hosts-board only. The FOUNDED claim still stands at master-task-list.md:5047 and MASTER-TASK-LIST-2026-12-24.md:5055. Condition holds; this remains the cluster's one blocks-work finding.
- **Owner:** Apps lane / Chaucer.
- **FIX-PREPARED correction (both master lists, replacing the FOUNDED line's app claim, not deleting the entry):** "CORRECTION (Dec 25, 2026, Sweep & Fix SF-02): the app folder ~/workspace/Chaucer/Apps/the-40-hosts/ named here does NOT exist on the VM (verified by ls, Dec 25 ~3:25 PM ET; Apps/ holds hosts-watchtower, the-66-hosts, the-88-hosts-board). The FOUNDED stamp is unverified until the folder is created and read back, or the entry is re-pointed to the app that does exist."
- **Next act:** Apps lane either creates the folder with its seven named files and files a read-back, or Edgar rules the entry re-pointed/retired.

## SF-03 — Fatherhood supplement deliverable absent — FIX-PREPARED
- **Re-check:** `find ~/workspace/Chaucer -path '*/.wt*' -prune -o -name "HOW-TO-WORK-WITH-EDGAR-SUPPLEMENT*" -print` → no output. The named file `HOW-TO-WORK-WITH-EDGAR-SUPPLEMENT-2026-12-22-FATHER.md` is still absent. What does exist: `EDGAR-AS-A-FATHER-SOP.md` (9,597 B, Dec 23) and `HOW-TO-WORK-WITH-EDGAR.md` (1,793 B, Dec 23). Condition holds.
- **Owner:** Records lane / Honoria Lindqvist.
- **FIX-PREPARED correction (MASTER-TASK-LIST-2026-12-24.md line 7088 area):** "CORRECTION (Dec 25, 2026, SF-03): the deliverable path ~/workspace/Chaucer/HOW-TO-WORK-WITH-EDGAR-SUPPLEMENT-2026-12-22-FATHER.md does not exist (find, Dec 25 ~3:25 PM ET). The fatherhood supplement material on disk is ~/workspace/Chaucer/EDGAR-AS-A-FATHER-SOP.md (9,597 B); cite that path, or file the supplement under its recorded name and read it back."
- **Next act:** Records lane applies the correction or files the supplement; no rename done by me.

## SF-04 — Broken concrete paths in top-level *.md — FIX-PREPARED (count revised 16 → 14 on retest)
- **Re-check:** each of the 16 concrete paths retested with `os.path.exists` (expanduser), Dec 25 ~3:25 PM ET. Still broken (14): Apps/the-40-hosts/; HOW-TO-WORK-WITH-EDGAR-SUPPLEMENT-2026-12-22-FATHER.md; ~/workspace/muse-ai-archive/Cosmos; muse-ai-archive/Apps/operations-command.html; muse-ai-archive/Apps/mental-health-path.html; muse-ai-archive/Apps/philosophy-path.html; muse-ai-archive/Apps/posting-command-deck.html; neopostmodernism-podcast/release-log.md; sop-modus-operandi-CURRENT.txt; cosmos-ledger.merged-2026-12-15.jsonl; court-reads-2026-12-01.md; dioses-de-mexico/part-01/; dioses-de-mexico/part-01/script.txt; vaginal-folds-read/french/vaginal-folds-part1-fr.mp4.
- **No longer counted broken (2):** the cover-letter entries — both `~/workspace/application-materials/cover-letter-es.txt` and `.md`, and `cover-letter-fr.txt` and `.md`, exist on disk (ls verified). The morning notation `cover-letter-es.txt/.md` was a combined form; the intended files are present, so these two entries close on retest.
- **Revised count:** 16 − 2 = **14 truly broken** (12 beyond SF-02/SF-03). Note dioses on disk uses `parte-1` (exists), not `part-01` — a spelling correction is available for items 12–13 if the owner confirms the target.
- **Owner:** Records lane / owning file owners.
- **FIX-PREPARED:** append to each affected master-list entry: "[SF-04, Dec 25: path retested and NOT FOUND on the VM — historical reference only, do not follow as a live path]"; for dioses items, prepared replacement path `~/workspace/dioses-de-mexico/parte-1/` pending owner confirmation. Fix once, in both master lists (they are near-copies).

## SF-05 — Duplicate agent basenames — STILL-OPEN-ROUTED
- **Re-check:** Python os.walk over agents/ + chaucers-sub-agents/ → 599 child dirs, 462 unique basenames, 61 duplicate basenames / 198 instances; minus 25 structural basenames = **36 agent-name basenames, 98 instances — identical to the morning count, name list unchanged** (anselm-vogt … ysabel-cordero, as in wystan-pryce-findings.md).
- **Owner:** Steer / Dashiell Rowan.
- **Next act:** Steer rules whether duplicates are folded (with POINTER.md left behind) or formally named as two homes; until then the prepared citation rule stands: "Address every agent by full path, never by basename alone; a name search is not a registry check."
- No folder touched, nothing deleted.

## SF-06 — Theme folders lack the app canonical set — FIX-PREPARED
- **Re-check:** all 12 theme folders under agents/themes/ still hold exactly INSTRUCTIONS.md + MEMBERS.md; README.md, REFERENCE.md, PLAY-CARD.md absent in 12/12 (36 instances) — unchanged. Two non-folder files also sit at themes/ top level (THEMES-README.md, LIVE-SERIES-POSTING-SOP.md), not counted.
- **Owner:** Themes lane / Mirabel Quinn.
- **FIX-PREPARED standard wording (for the themes standard / THEMES-README.md):** "Theme folders follow the theme standard — INSTRUCTIONS.md + MEMBERS.md (12/12 present, Dec 25, 2026) — not the Apps four-file canonical set (README / REFERENCE / INSTRUCTIONS / PLAY-CARD). Do not grade theme folders against the app standard."
- **Next act:** Themes lane inserts the wording, or Edgar rules themes adopt the app set (then 36 files are owed, named here).

## SF-07 — POINTER.md off-host targets — FIX-PREPARED
- **Re-check:** `find ~/workspace/Chaucer -name POINTER.md -not -path '*/.git/*' | wc -l` → 61 (unchanged). Excluding .wt*/.git: 49 = 48 agent pointers, all resolving (0 broken, retested by first-path extraction + os.path.exists) + 1 Apps pointer (Apps/from-studio-edgars-ai-applications/POINTER.md) naming a Mac Studio `/Users/edgardelacruz/Desktop/…` path. Including .wt* copies: 13 off-host instances, as in the morning. Condition holds exactly as recorded; no pointer is broken.
- **Owner:** Records lane.
- **FIX-PREPARED first line for the Apps pointer (and any off-host pointer):** "OFF-HOST POINTER — target is on the Mac Studio, not this VM; unverifiable from the VM. Do not count as broken or as verified from here."
- **Next act:** Records lane adds the label; Studio-side verification of the target remains a Studio act.

## SF-08 — Empty directories — STILL-OPEN-ROUTED (one entry FIXED-BY-RECHECK)
- **Re-check:** Python os.walk pruned of .git and .wt* → **83 empty directories** (morning scoped count: 84). Breakdown: CERG-R(ASe)LDLOMLAN SOURCE 70, _incoming 9, Apps 2, source-folders/cerg-reading/uploads-copy 1, Edgar's Life/DAEMON/processed 1. 70+9+2+1+1 = 83 ✓.
- **FIXED-BY-RECHECK (1 of 84):** `sweep-and-fix/lanes` — empty at the morning sweep, now occupied by the lane findings files; self-resolved on delivery, as the morning note predicted.
- **Owner:** CERG lane / owning folders.
- **Next act:** CERG lane seeds each empty shell with its charter/placeholder note or names it a placeholder in its index; _incoming trays (9) read as sorting trays — a one-line README per tray closes them. Nothing deleted by me.

## Summary

| Finding | Disposition | One-line evidence |
|---|---|---|
| SF-01 | STILL-OPEN-ROUTED (+ wording prepared) | 12 .wt*, 211,181/268,697 = 78.6%, unchanged share |
| SF-02 | STILL-OPEN-ROUTED (+ correction prepared) | the-40-hosts still absent; FOUNDED still at master-task-list.md:5047 |
| SF-03 | FIX-PREPARED | supplement still absent; EDGAR-AS-A-FATHER-SOP.md 9,597 B exists |
| SF-04 | FIX-PREPARED | 14 of 16 still broken; cover-letter .txt+.md pairs exist, closing 2 |
| SF-05 | STILL-OPEN-ROUTED | 36 basenames / 98 instances, identical to morning |
| SF-06 | FIX-PREPARED | 12/12 themes = INSTRUCTIONS+MEMBERS only, unchanged |
| SF-07 | FIX-PREPARED | 61 pointers, 48/48 testable resolve, 13 off-host instances |
| SF-08 | STILL-OPEN-ROUTED (1 entry FIXED-BY-RECHECK) | 84 → 83; sweep-and-fix/lanes self-resolved |

— Wystan Pryce, Structure & Paths, Dec 25, 2026. Report to Emrys Calloway only.
