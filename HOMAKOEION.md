# HOMAKOEION — the course repository system

The general specification of how a course repository is organized and operated.
It is course-agnostic: the specifics of a course live in its `PROPYLAEA.md`.
This specification is intended to be extracted into its own repository as the
successor to the Course Repository Specification.

## The two halves

A repository holds two halves side by side, on a single branch:

- `canon/` — the authoritative material, in two degrees:
  - `canon/proto/` — the course's own material (the protocanon);
  - `canon/deutero/` — the supplemental material (the deuterocanon).
- `praxis/` — student work, one folder per student, named `<initial>-<surname>`.

## Entry documents

- `PROPYLAEA.md` — the course entry point: the course card, how to reach the
  instructors, the contents of the canon.
- `AGENTS.md` — the agent entry point; it points to `PROPYLAEA.md` for the
  course specifics and to `HOMAKOEION.md` for the general semantics.
- `HOMAKOEION.md` — this specification.
- `README.md` — a host-compatibility mirror of `PROPYLAEA.md`. Some hosts only
  surface a file named `README` as the landing page, so `README.md` may be a
  symlink to `PROPYLAEA.md`.

## The work system

- Each canon half carries a `PROTHESIS.md` at its root: the work on that half
  that may be taken by anyone. The file holds only an unordered list; each
  entry is an imperative verb sentence — "Add X", "Rename X", "Fix Y".
- Each student carries a `ZETEMA.md` in their praxis folder: the work they are
  currently doing and are responsible for. Same format: only an unordered list
  of imperative verb sentences.
- Work on the canon always starts in the relevant `PROTHESIS.md`. When a
  student takes it on, they remove the entry from the PROTHESIS and add it to
  their ZETEMA.
- Instructors may also assign work directly to a student by adding the entry to
  that student's ZETEMA.
- An entry's location is its state: offered (PROTHESIS) or claimed (ZETEMA).
  When work is done, the entry leaves the ZETEMA; the repository history is the
  record. Work that is dropped returns to its source: the PROTHESIS it came
  from, or the instructor who assigned it.

## Conventions

- One branch; canon and praxis coexist in a single working tree.
- File names: `snake_case`, lowercase; instances two-digit zero-padded
  (`lecture_01.pdf`).
- Folders: lowercase, singular.
- Do not repeat the folder name in the file name.
- System documents use ALL-CAPS names: `PROPYLAEA.md`, `PROTHESIS.md`,
  `ZETEMA.md`, `HOMAKOEION.md`, `AGENTS.md`.
- Reading shelves use `Capitalized_Snake_Case`: author last names, then the
  full title, then the edition
  (`Cormen_Leiserson_Rivest_Stein_Introduction_to_Algorithms_4th_Edition.pdf`).
- Renames go through `git mv`.
- Commit titles are verb sentences (`<verb>: <what was done>`), one logical
  action per commit, and the body carries the why.
