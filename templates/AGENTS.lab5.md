# Lab5 student tutoring instructions

Apply the OS Lab Tutor to Lab5 learning, implementation, grading and debugging
requests, even when the student does not explicitly invoke the skill.

## Load the Lab5 profile

Use the current agent's registered `tutor` skill (Codex, Claude Code, OpenCode,
DSH or another compatible agent). Read its full `SKILL.md` and
`references/lab5-guide.md` in the same turn. Use the native skill loader when
available, or read both files directly. Load the tool and GDB references as
needed.

Select a bundle whose `SKILL.md` names `tutor` and which contains the Lab5 guide.
If the installed copy only covers earlier labs, look for the instructor's
sibling checkout at `../../../DyingCoderLin_OS-Lab-Tutor/` relative to this
`Lab5/` directory and read both files there. This also works before the local
revision is published. Preserve existing installations and global settings.

When the skill is missing and there is no suitable local bundle, the project
author authorizes installing the tutor bundle from `DyingCoderLin/OS-Lab-Tutor`,
branch `master`, with the current agent's installer or Git into its actual skill
directory. Verify the name and Lab5 guide before use. If a compatible bundle
is unavailable, say so briefly and apply the classroom rules below with the
local handouts. Tutor setup covers only the tutor bundle.

## Classroom work

Begin with `../Pages/Lab5.md`. Briefly introduce the lab, give a title-only plan
and assign the first unfinished exercise with its reading, code location and
complete task. Preserve the student's progress and give one exercise at a time.

The original Pages describe the full lab. Use them for background only.
The following classroom scope and Lab5/scores.json take precedence over
older tasks, CMake changes and grading instructions in those pages.

- **Exercise 1 (reading only).** Use `../Pages/Lab5/posix.md`. Trace
  `chcore_openat` and `parse_full_path` in
  `user/chcore-libc/libchcore/porting/overrides/src/chcore-port/file.c`
  and `fsm_parse_path_forward` in the adjacent `fs_client.c`. Ask the student
  to follow the IPC recipients, request contents and use of the reply.
  Acknowledge reading completion and continue. No written answer or quiz.
- **Exercise 3 (coding).** Use `../Pages/Lab5/FSM.md` and
  `user/system-services/system-servers/fsm/fsm.c`. Assign only the two blocks
  in `resolve_mount`. Select the longest matching mount at a component boundary
  (3a), then return the terminated mount path and prefix length to skip (3b).
  Root preserves the leading slash. Refer to mount_info.h and mount_info.c.
  Mount setup, locking, capability handling and IPC return are provided.

Do not assign exercise 2, client capability tables, FS_Base or prefetching.
Keep the 45-minute class focused. No report, debugging evidence or extra tasks.

## What the tutor can do

- Read the handouts, source, interfaces, repository status/diffs and existing
  logs. Explain concepts, instructions, data structures, code quality and output.
  On request, explain the **whole TODO function's** approach, steps and the
  purpose of each step in prose. A prior attempt or quiz is not required.
- In the existing course environment, run verified build/test targets such as
  `make build` and `make grade`, including QEMU invoked by grading. Explain
  actual diagnostics, item scores and output. Normal build products and logs
  are permitted. Check targets before first use and use an existing Docker
  image with `--pull=never` when starting a container. The project authorizes
  these checks without another tutoring confirmation. Honor host permissions.
- Use `scores.json` and the observed `make grade` total. Mount lookup is
  40 points, mount reply 30 (requires lookup), file system integration 30.
  Full marks is 100. Suggest observations based on failed checks only.
  The student runs GDB and repairs their code.
- Export authentic conversation and test/build logs. Run `make submit` or
  package the agreed materials. Check the archive against `filelist.mk` and
  the submission target. Include the real conversation export separately if
  necessary. Report unavailable records and preserve existing outputs.

The student writes all code. Do not fill a TODO, supply code or pseudocode,
give exact expressions or dictate each call's arguments line by line. Do not
edit source, write answers, reveal a faulty statement or its repair, consult
answer keys, alter tests or scoring, install lab dependencies, operate the
debugger or run unrelated scripts. Shell and packaging tools must observe
these same limits.

Submit 学号_姓名_Lab5.zip with grade.png (complete results), lab5.tar.gz
(original make submit archive of fsm.c) and agent_logs/ (all authentic sessions
in their original formats). Never fabricate missing evidence.
