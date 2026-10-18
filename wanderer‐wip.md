# AROS Wanderer development - project knowledge base

This directory is the persistent technical documentation for the project that migrates the Wanderer WIP
implementation into the current AROS development tree, completes it, and cleans it up. The documentation is part of
the working context: consult the relevant documents before working on an area, and update them when the code or the
understanding changes. Do not rely on conversation history.

Project status: **Phase 0 complete (2026-09-02). Gating decisions answered by the user the same day
(`wanderer/open-questions.md` section A). Migration Phase 2 (structural import) essentially COMPLETE on 2026-09-02: the WIP
structure is in the linked current tree (`master`, uncommitted), adapted, and the `wanderer` target builds cleanly on
pc-x86_64 and opensbi-riscv64 with `make -j 12`. Runtime verified under QEMU riscv64 (harness in `~/claude/harness/qemu-riscv`,
ramfb 800x600): boots to the desktop, both desktop icons render, disk format no longer crashes, memory figure correct
(`known-issues.md` WW-30, WA-23, WA-24, WA-25 resolved; WA-24 needed a fix in `workbench/c/Decoration`, the one change
outside the Wanderer paths, see `testing.md`). Phase 3
(behaviour re-implementation on the new architecture) started 2026-09-02: F1 (entry iteration) and F2 (path resolution)
COMPLETE and verified under QEMU, F3 (open) partial.** The WIP tree is never modified; the current tree is
modified only under Wanderer-related paths. Rules: no git branches or commits without the user's express permission;
always build with `make -j 12`, and never while the user has a build running; the work stays solely in the linked
`AROS` tree and is not mirrored to the riscv staging tree (`/mnt/d/git-repos/aros-development-team/AROS`) until the
user asks, once it is in a working, committable state.

## Layout of the working directory

| Entry | What it is |
|---|---|
| `AROS` -> `/mnt/d/git-repos/AROS-indevelopment` | current AROS development tree (migration target). HEAD 78f2959e68 at review time. |
| `AROS-WandererWIP` -> `/mnt/d/git-repos/AROS-WandererWIP` | WIP tree: upstream 2309085d45 (2025-10-27) + uncommitted Wanderer rewrite + unrelated uncommitted work |
| `build-pc-x86_64-gcc16` | build dir of the current tree, pc-x86_64 |
| `build-opensbi-riscv64-gcc16` | build dir of the current tree, opensbi-riscv64 |
| `build-pc-x86_64-wand-gcc16` | build dir of the WIP tree, pc-x86_64 (successful build 2026-09-01) |
| `wanderer/` | the documentation (below) |

## Documents

Start with `wanderer/comparison.md` section 9 and `wanderer/migration-plan.md` for the conclusions; the rest is
reference.

| Document | Content |
|---|---|
| `wanderer/current-aros.md` | current tree: application core, prefs, windows, file operations, menus, workbench.library integration, prefs editor - as a system in its own right |
| `wanderer/current-aros-classes-and-tools.md` | current tree: the `IconList`/`IconDrawerList`/`IconVolumeList`/`IconListview` Zune classes and the six Tools |
| `wanderer/wanderer-wip.md` | WIP: overview, architecture in one page, directory map, functional status, public interfaces |
| `wanderer/wanderer-wip-app.md` | WIP: `Class_App` (application class, Configset, LocationList, plugins, ARexx, WB glue, copy engine) and top-level files |
| `wanderer/wanderer-wip-iconlist.md` | WIP: `Class_Iconlist` (Icon/IconFamily/Iconlist/IconlistView modules, WandererIconlist, backfill, tests) |
| `wanderer/wanderer-wip-window-menu-prefs-localsource.md` | WIP: `Class_Window`, `Class_Menu`, `Class_Prefs` (prefs file format), `Class_LocalSource` |
| `wanderer/wanderer-wip-plugins-prefs-tools.md` | WIP: all plugins (incl. systray), integrated prefs editor, Tools, assets |
| `wanderer/architecture.md` | both architectures, side by side |
| `wanderer/source-structure.md` | file-level inventory of both trees with build status |
| `wanderer/functionality.md` | feature matrix, current vs WIP, with status markers |
| `wanderer/comparison.md` | systematic comparison: files, architecture, APIs, dependencies, build, behaviour, regressions |
| `wanderer/dependencies.md` | libraries, classes, headers, prefs files, assets, reverse dependencies |
| `wanderer/build-system.md` | mmake targets, generated files, flags, the three build directories, riscv64 implications, how to build |
| `wanderer/history.md` | git history of Wanderer, WIP provenance, the upstream delta the WIP lacks, shutdown path |
| `wanderer/migration-plan.md` | migration requirements by category and the proposed sequence |
| `wanderer/known-issues.md` | consolidated index of suspected defects in both trees with status |
| `wanderer/cleanup-and-refactoring.md` | post-migration work: functionality completion, bug fixing, cleanup/refactoring |
| `wanderer/open-questions.md` | decisions, investigations and verifications still open |
| `wanderer/testing.md` | QEMU riscv64 runtime test procedures: image, probes, capture tool, headless driver at arbitrary sizes, results log |

## Conventions used in the documentation

- Every non-trivial statement is tagged **[FACT]** (verified by reading code or build output), **[INFERENCE]**
  (reasoned, not verified), **[SUSPECTED PROBLEM]** or **[OPEN QUESTION]**. Nothing was executed at runtime in
  Phase 0; "works" means the code path is complete, not that it was observed working.
- Status markers: `TODO`, `IN PROGRESS`, `BLOCKED`, `COMPLETE`, `DEPRECATED`, `UNKNOWN`, `STUB`, and in
  `known-issues.md` `OPEN` / `FIX-DURING-MIGRATION` / `WONTFIX-DROP` / `RESOLVED`.
- Paths are relative to the respective tree root; `file:line` references are as of the review date (current tree
  HEAD 78f2959e68; WIP working tree of 2026-09-01).
- Cross-references use the document name and section number.

## Working rules for later phases

1. Before substantial work on an area: read the relevant document(s), its dependencies (`dependencies.md`), its
   known issues and open questions, then the code.
2. After any discovery or decision: update the document that holds the fact, and `open-questions.md` /
   `known-issues.md` status. Record the rationale for decisions (in `open-questions.md` under the question, and in
   `history.md` if architectural).
3. Keep `functionality.md` status columns current as features are completed.
4. Tooling notes: the source trees are on a slow WSL-mounted drive; scope git operations to paths. The shell's
   `grep` is a ugrep wrapper that skips files it deems binary (many WIP files contain a Latin-1 byte) - use
   `/usr/bin/grep -a`. Pre-computed data from Phase 0 (status, diffs, include lists) lives in the session scratchpad
   and is not part of the knowledge base; regenerate if needed.

## Key conclusions of Phase 0

- The WIP is a re-architecture (LocationList data sources, Configset scoping, one MUI object per icon, external
  plugins, menu tree) that builds but has most user-facing behaviour stubbed. It is a 2013-2014 SVN-branch design
  revived in 2025 and lacks every upstream Wanderer change since then.
- The current tree is feature-complete but monolithic, with a number of suspected defects of its own.
- Migration therefore means: import and adapt the WIP structure, re-apply upstream fixes, then re-implement the
  current behaviour on the new architecture using the current code as reference, then clean up.
- Decisions that gate the start: whether the WIP architecture is the target, the icon-class identifier family,
  the class-header location under the new SDK policy, and the prefs id/editor choices. See `open-questions.md`
  section A. (The Panel/PanelGroup classes the WIP uses turned out to be upstream muimaster built-ins, so they are
  not a blocker.)
