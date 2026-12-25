# Fix Packet — Piotr Rothwell (Git & Mirrors) — Sweep & Fix, Dec 25, 2026

- **Agent:** Piotr Rothwell, Git & Mirrors, sub-agent of Emrys Calloway (coordinator — reports to him only)
- **Steer:** Dashiell Rowan, the 13th
- **Cluster:** SF-21, SF-23, SF-24, SF-25, SF-26, SF-27, SF-28, SF-29, SF-30, SF-31 (SF-22/SF-32 already FIXED IN BUILD — not mine)
- **Run time:** Dec 25, 2026, ~3:19–3:25 PM EST (America/Detroit). All numbers below are live at this run; the morning (~10:40 AM) numbers in `piotr-rothwell-findings.md` are stale and are held apart, never blended.
- **Step 0:** Read Theme 7 learning doc (`agents/themes-learning/07-verification-qc.md`, lead Wendelin Kraus), the theme lead's folder heads (`agents/wendelin-kraus/CONTEXT.md` + `ACTIVITY.md`), and `GIT-TREE-PARALLELISM-SOP.md`; logged in my ACTIVITY.md, with the collaboration with Emrys Calloway logged there.
- **Hard limits honoured:** read-only on every repo except this sweep-and-fix worktree branch (`lane/fix-piotr-rothwell`). No commits, checkouts, restores, or config changes in the main Chaucer repo, Synchrony, voice-transcripts-clone, Edgar's Life, or master-list-update-2026-12-24. **No git command was run inside `Edgar's relationships/`** (SF-29). No execution-risk notice appeared during this run.

## Per-finding evidence and disposition

### SF-21 — Git LFS availability on this VM
- **Live evidence:** `command -v git-lfs` → NOT FOUND. `/usr/bin/git-lfs` and `/usr/local/bin/git-lfs` → No such file or directory. `find ~/workspace -maxdepth 3 -name "git-lfs" -type f` → no results.
- **What is / isn't verifiable now:** No git-lfs binary exists on this VM at this run time, so `git -C ~/workspace/Chaucer lfs ls-files` was NOT run (per task: only if a binary exists). LFS object counts/state remain **unverifiable from this VM**. The standing record that LFS work runs via environment-supplied filter config per invocation is noted; it does not make LFS state countable here.
- **Disposition: STILL-OPEN-ROUTED** — Owner: Fleet lane / Leander Voss. Blocker: no git-lfs binary installed on the VM; installing one is outside this lane's read-only limit.

### SF-23 — Four no-remote repos (Edgar's Life ×3 nested, master-list-update-2026-12-24)
- **Live evidence (branch / HEAD / remote -v / upstream / porcelain count):**
  - `Edgar's Life` — main @ `01573a6`, clean (0 porcelain lines), **remote NOW PRESENT**: `origin https://github.com/de0la0cruz/chaucer-archive.git` (fetch+push) — changed since the morning sweep, when it had no remote. **No upstream configured** (`fatal: no upstream configured for branch 'main'`). So it still has no push route in its current configuration (no upstream, and the remote that exists is the chaucer-archive repo, not a named Edgar's Life destination).
  - `Edgar's Life/Getting to Know Edgar. For AI` — main @ `56143bd`, clean (0), **no remote**, no upstream.
  - `Edgar's Life/Working with Edgar` — main @ `fca3d85`, clean (0), **no remote**, no upstream.
  - `master-list-update-2026-12-24` — main @ `9ef2738`, clean (0), **no remote**, no upstream.
- **Blocker (named for the packet):** the Edgar's Life push destination is **STILL unnamed by Edgar** (QUESTIONS-LEDGER Q1 gap). The fix is blocked on Edgar naming a repo + branch; no remote was invented or configured by this lane.
- **Disposition: STILL-OPEN-ROUTED** — Owner: owning lanes / Edgar's naming for the Life push. Blocker: Q1 destination unnamed (Edgar's Life); no remote named for the other three.

### SF-24 — Main Chaucer repo dirt, fresh count
- **Live evidence (run ~3:21 PM ET):** HEAD `main` @ `bfc723a1` (unchanged). `git status --porcelain` = **63 lines total: 0 staged, 13 unstaged modified/deleted, 50 untracked**. Morning count was 34 (0/8/26) — the tree has grown dirtier during Dec 25 (sweep-and-fix work, oversight reports, agent activity), which is expected mid-operation but means HEAD still does not represent the working record.
- **Disposition: STILL-OPEN-ROUTED** — Owner: Main repo lane / Chaucer. This lane verifies and routes only; the dirt belongs to its owning lanes and was not cleaned.

### SF-25 — Nested repos as single untracked lines in main status
- **Live evidence:** the fresh main status still carries exactly these four single untracked lines, hiding each nested repo's internal state:
  - `?? Apps/voice-transcripts/voice-transcripts-clone/`
  - `?? "Edgar's Life/"`
  - `?? Synchrony/`
  - `?? master-list-update-2026-12-24/`
- Their internal states differ (see SF-23/SF-26/SF-27/SF-31) and are not visible from the parent status.
- **Disposition: STILL-OPEN-ROUTED** — Owner: Main repo lane. Structural (nested independent repos); named here wherever the parent tree is described.

### SF-26 — voice-transcripts-clone unstaged deletions
- **Live evidence:** HEAD `949daac` (unchanged). Status still exactly 2 lines, both unstaged deletions:
  - ` D voice-transcripts-2026-12-08.md`
  - ` D voice-transcripts-ALL-CALLS.md`
- **Disposition: STILL-OPEN-ROUTED** — Owner: Voice transcripts lane. Deletions still sit unstaged with no reason/owner recorded in this lane's evidence; not restored or staged by this lane (read-only limit).

### SF-27 — Synchrony unstaged modification
- **Live evidence:** HEAD `e3bee6b` (unchanged), remote `origin https://github.com/de0la0cruz/synchrony.git`. Status still exactly 1 line: ` M INDEX.md` (unstaged).
- **Disposition: STILL-OPEN-ROUTED** — Owner: Synchrony lane. Named, not cleaned (read-only limit).

### SF-28 — Mirror state readability
- **Live evidence:**
  - iCloud itself: still **not readable from this VM** — no `~/Library`, no iCloud path under home (checked this run). That part of the finding stands unchanged.
  - The Studio transfer queue at `~/workspace/studio-transfer-queue/` IS readable and is the current mirror evidence. QUEUE-LOG.md tail for the sweep-and-fix job `20261225-121910-sweep-and-fix-11036`:
    - `2026-12-25T14:44:35-05:00` — sweep-and-fix was one of 4 failed jobs re-queued by Edgar's approval (voice, Dec 25 14:44 ET).
    - `2026-12-25T19:44:39+00:00` — job started (name=sweep-and-fix, class=small, size=208084).
    - `2026-12-25T19:44:43+00:00` — rsync exit=0.
    - `2026-12-25T19:44:46+00:00` — **FAILED, reason=read-back-mismatch**. The job file sits in `failed/` (`20261225-121910-sweep-and-fix-11036.job`); it is NOT in `done/`.
    - By contrast, the sibling re-queued jobs reading-003-analysis and reading-003-critique completed with read-back verified / done in the same batch; edgar-application-tree also FAILED read-back-mismatch. (This matches the known durable-fix record: directory read-back failures traced to rsync nesting, fix built but cutover at next worker start.)
    - Queue at check time: `jobs/` empty; `running/` holds the dec25-chaucer-tree bulk job and one ottilie-activity job — the queue is live, the sweep-and-fix job is not in it (it is parked in `failed/`).
- **Disposition: FIX-PREPARED** — the mirror surface is now partially readable: the transfer queue gives a concrete, current state (sweep-and-fix mirror attempt FAILED on read-back, not silently absent). iCloud direct read remains a gap. Owner: Mirror lane / Honoria Lindqvist + durable-fix coordinator. Blocker/next step: the sweep-and-fix job needs a re-queue under the fixed directory read-back logic (coordinator's cutover), not another blind retry.

### SF-29 — Edgar's relationships/ — not-checked-by-order
- **Live evidence (plain listing only, NO git):** folder still exists at `~/workspace/Chaucer/Edgar's relationships/`, holding `INSTRUCTIONS.md`, `PLAY-CARD.md`, `REFERENCE.md`, `TREE.md` and subfolders `danielle-foley/`, `karolyna-santoyo/`, `pinkchyuh/` — same shape as the morning listing.
- **Disposition: STILL-OPEN-ROUTED** — labelled **not-checked-by-order**. Owner: Coordinator. No git state is claimed for this folder.

### SF-30 — Detached-HEAD worktrees .wt221–.wt258
- **Live evidence:** 12 `.wt*` directories still present in the Chaucer tree (`.wt221, .wt228, .wt241, .wt244, .wt246, .wt248, .wt249, .wt251, .wt252, .wt253, .wt256, .wt258`), each checked individually: all clean (0 porcelain lines), HEADs unchanged from the morning sweep (`43c0424a, 65d43e29, 9b802ee5, 26208931, 0ad95a7d, 7b3c36bf, 56465362, 50a33218, 0599f928, 584f4ee4, e689886b, e689886b`), and `.wt256` / `.wt258` still share HEAD `e689886b`. `git -C ~/workspace/Chaucer worktree list` (bounded, completed) returns 53 lines total, including worktrees outside the Chaucer tree.
- **Disposition: FIXED-BY-RECHECK** — in the narrow sense that the census is re-verified live and matches the morning record exactly; the worktrees themselves are untouched (cosmetic finding; their lane naming/retirement is the Git-tree lanes' call, not this lane's).
- Owner for any cleanup: Git-tree lanes.

### SF-31 — master-list lane worktrees' remote state
- **Live evidence:** all five lane worktrees clean (0 porcelain lines), branches/HEADs unchanged, **no remote, no upstream** on any:
  - `lanes/instagram` — `lane/instagram` @ `83bf831`
  - `lanes/keep-grok` — `lane/keep-grok` @ `a50f7e8`
  - `lanes/main-chat` — `lane/main-chat` @ `c87bb2a`
  - `lanes/muse-ai-setup` — `lane/muse-ai-setup` @ `1dfcf42`
  - `lanes/perceptions` — `lane/perceptions` @ `57475dd`
- **Disposition: STILL-OPEN-ROUTED** — Owner: Master list lane. Local-only by current configuration; whether that is by design or a gap to link is the owning lane's / coordinator's call. Nothing configured by this lane.

## Summary

| Finding | Disposition |
|---|---|
| SF-21 | STILL-OPEN-ROUTED — Fleet lane / Leander Voss; no git-lfs binary on VM |
| SF-23 | STILL-OPEN-ROUTED — blocked on Edgar naming repo+branch (Q1); note: Edgar's Life top level gained an origin (chaucer-archive) since morning, still no upstream |
| SF-24 | STILL-OPEN-ROUTED — main repo lane; fresh count 63 (0 staged / 13 unstaged / 50 untracked) @ bfc723a1 |
| SF-25 | STILL-OPEN-ROUTED — main repo lane; 4 nested-repo untracked lines persist |
| SF-26 | STILL-OPEN-ROUTED — voice transcripts lane; both deletions still unstaged |
| SF-27 | STILL-OPEN-ROUTED — Synchrony lane; ` M INDEX.md` still unstaged |
| SF-28 | FIX-PREPARED — queue readable; sweep-and-fix job FAILED read-back-mismatch, parked in failed/; iCloud direct read still a gap |
| SF-29 | STILL-OPEN-ROUTED — not-checked-by-order; folder exists, plain listing only |
| SF-30 | FIXED-BY-RECHECK — census re-verified identical; 12 detached worktrees, all clean, .wt256/.wt258 share e689886b |
| SF-31 | STILL-OPEN-ROUTED — master list lane; 5 lane worktrees clean, no remote/upstream |

No finding in this cluster was closable by this lane under its read-only limits: every fix belongs to an owning lane or to Edgar's naming (SF-23/Q1). What this packet fixes is the record: every morning number re-verified live, one material change found (SF-23 remote), one mirror state resolved from "gap" to a concrete failed-job state (SF-28).
