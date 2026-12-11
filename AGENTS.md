# AGENTS.md — how to work in this repository

Operating rules for AI agents in `cu-fcai-cs612`. **The user's instructions always win.**
This file wins over the (deprecated) Course Repository Specification.

## What this repo is

The user's personal archive of **CU FCAI CS612 — Advanced Mathematics and Algorithms**
(MSc, Fall 2026; instructors: **Dr. Mohamed Abd-El-Wahab, Dr. Amin Allam**), rebuilt from the
upstream course dump `cewatlac/CS612` (pin `12d3842`) into the structure below.
Remote: `git@github.com:habshehabshe/cu-fcai-cs612.git` · Owner: Abd-El-Rahman Shehab.

## Trunks (branches)

- **`canonical`** (default) — the official course material + the user's mandated work.
- **`apocryphal`** — orphan branch for independent study. Currently: `README.md` (empty) + `TODO.md`.
- The trunks are **orphans**: never merge them. The only sanctioned crossing is a content copy:
  `git checkout <trunk> -- <path>`.
- The user works in a single working tree and switches branches. Untracked files carry across
  switches — check before assuming anything about the tree.
- Never rewrite or amend the user's commits. Never push (the user pushes).

## Structure (canonical)

    README.md                     the course card (see below)
    .gitignore                    `.opencode/`
    resource/                     third-party material — never ours to write
      deck/                       lecture_01.pdf … lecture_14.pdf (the CS612 course slides)
      exercise/                   lecture_01.pdf … lecture_14.pdf (flat)
      board/                      divide_and_conquer_01–03.jpg, karatsuba_01–02.jpg, selection_01.jpg
      code/                       the C++ benchmarks from the slides (flat, original names)
      reading/                    the books + instructor handouts — FLAT (see below)
      project/routeopt/           the project spec + README
      assignment/                 01_greedy_algorithms.md
      recording/                  recordings; untracked via `.gitignore` = `*` + `!.gitignore`
    coursework/                   the user's own work
      assignment/ exercise/ project/   mandated work; `.gitkeep` until the first real file
      reading/                    notes/annotations on the books (the user authors them)
      note/                       the user's own LaTeX notes (directories under it) — DO NOT TOUCH
    .opencode/                    agent tooling + skills (gitignored)

### README

A **course-card table** and nothing else: `Identifier`, `Name`, `Provisioning Institution`,
`term`, `instructors`. The user maintains the values. Do not re-add the old fields
(`upstream`, `upstream pin`, `trunks`, `manifests`) or the CRS line.

### Reading (`resource/reading/`)

- **Flat** — no subdirectories.
- Naming: `Capitalized_Snake_Case`, **author last names only**, then the **full title**, then the
  edition (handouts have no edition):
  - `Cormen_Leiserson_Rivest_Stein_Introduction_to_Algorithms_4th_Edition.pdf`
  - `Kleinberg_Tardos_Algorithm_Design_1st_Edition.pdf`
  - `Allam_Master_Theorem.pdf`
  - `Allam_Disjoint_Sets.pdf`
- The books are the user's to provide; the agent may copy instructor handouts in
  (from `~/Git/aminallam/`) — but only what the user asks for.
- Tracked; `chmod 644` new PDFs; md5-check every copy.

## Naming

- Files: `snake_case`, lowercase, instances two-digit zero-padded (`lecture_01.pdf`,
  `divide_and_conquer_01.jpg`).
- Folders: lowercase, singular.
- The reading shelf is the exception (above).
- Don't repeat the directory name in the file name (`deck/lecture_07.pdf`, never `deck_07.pdf`).
- Renames via `git mv` (history matters).

## Commit semantics (strict)

- The title is a **verb sentence that reads as natural language**: `<verb>: <what was done>`.
  - Good: `rename: kabatsura_01.jpg to karatsuba_01.jpg` · `remove: APOCRYPHAL.md` ·
    `add: Allam_Disjoint_Sets.pdf` · `update: README course card`
  - Bad (double verbs): `rename: fix karatsuba typo in board files` ·
    `remove: deprecate CANONICAL.md manifest`
- Verbs in use: `add`, `remove`, `update`, `fix`, `rename`, `deprecate`, `build`.
- The **body** carries the why: the typo explanation, the source URL, the rationale.
- One logical action per commit; if the title needs "and", split it.
- **Stage only your own files.** Never `git add -A` (the user or another agent may be mid-work).
  Always `git status` first.

## Deprecated patterns — do not recreate

- `CANONICAL.md` / `APOCRYPHAL.md` manifests; the `upstream` / `upstream pin` / `trunks` /
  `manifests` README fields; the CRS line.
- `resource/exercise/in-class/` (the in-class/take-home split was removed).
- A root `Makefile` (build tooling must be scope-local).
- `resource/book/` and `resource/sources.txt` (the spec's vocabulary; the real shelf is
  `resource/reading/`).
- **The Course Repository Specification (`~/Git/course-repository-specification`) is outdated
  and wrong in places** — the repo's actual conventions and the user's instructions win.

## Current state (2026-12-11)

- `resource/reading/` = CLRS 4e, Kleinberg–Tardos, `Allam_Master_Theorem.pdf`,
  `Allam_Disjoint_Sets.pdf`.
- External references (not in the repo): `~/Git/aminallam/` — the instructor's site
  (`aminallam.github.io/pdf/algorithms/`: `MasterTheorem.pdf`, `Assign01`–`Assign12` + skeletons;
  `pdf/advdatastruct/`: 8 lectures) and the `education` / `algorithms` repos.
- Pinned for consideration (not copied): `Assign01` (ArrayHeap) and `Assign04` (CountInv) —
  the only coverage for the heap / count-inversions topics.
- The repo may be worked on by several agents: check `git status` before every commit.

## Working with the user

- "If you don't know something, just tell me and I will provide it. Stop wasting time on
  tangents. Come to me when lost."
- The user authors; the agent reads. Do not create or edit files in `coursework/note/` or
  `coursework/reading/` (directories are fine; content is theirs).
- The books are large PDFs: TOC first, then page-bounded `pdftotext` (see the
  `local-source-citations` skill).
- The user is the sole owner (Path A in `~/Git/REPO_RUNBOOK.md`): commit directly to the
  current branch; no PRs.
