# OS Lab Tutor

[简体中文](README.md) · **English**

## Purpose

An AI tutor for operating systems labs, with guidance for ChCore Lab1 through Lab6. This skill—a set of instructions your AI tool reads—helps you understand the lab, write your own code and report, and develop analysis and debugging skills.

## Features

- **Step by step**: follows the handout and task dependencies, focusing on one task at a time.
- **Help on demand**: explains specific concepts and commands, and guides GDB investigations that you run yourself.
- **Independent work**: you write code and reports and fix problems, with explanations and guidance on demand.
- **Lab1 assistance**: reads materials and submitted attempts while you run commands and debug.
- **Lab2 implementation guidance**: ask for a TODO function's implementation idea, necessary steps, and what each step does and why. The tutor may explain current interfaces and data structures, but does not provide code, pseudocode or a statement-by-statement prose implementation, or directly locate and repair bugs in your code.
- **Lab2 execution support**: the tutor may run existing builds/tests, explain output, export authentic logs and package submissions. You write the core TODOs and code changes, and operate GDB. The revised Lab2 retains `split_chunk` and `merge_chunk` in exercise 1, `query_in_pgtbl` in exercise 4, and the three blanks in `handle_trans_fault` in exercise 10: four functions and six blanks. Exercise 9 (`find_vmr_for_va`) is instructor-provided. Questions 5 and 6 and challenges 7 and 11 are not assigned; the other related code is provided. Completion means 100 points on the existing basic grading items. Submit code and authentic dialogue; no lab report is required. Environment installation and repair follow the existing course requirements.
- **Lab3 execution support**: the tutor may explain implementation approaches, run existing builds and tests, explain their output, export authentic logs and package submissions. You complete the TODOs, edit the code and operate GDB. The thirteen blanks cover capability group creation (exercise 1, seven blanks), initial thread context (3, one), unexpected exceptions (5, one), exception state and kernel stack switching (6, three), and user-space output (8, one). Completion requires 100 points across five items worth 20 points each. Submit your modified code and authentic AI conversation. No lab report is required. Environment installation and repair follow the existing course requirements.
- **Lab4 scheduling and IPC.** Classroom exercises 6 and 7 each have two blanks. Ask the tutor to explain the steps of a whole TODO function and their purpose, run existing builds and grading, interpret output, export authentic dialogue and logs, or package your submission. You write the code and operate GDB. The six grading items total 100 points.
- **Lab5 virtual file systems.** Read exercise 1 and complete the two blanks in `resolve_mount` for exercise 3. The tutor can discuss approaches, run builds and grading, explain output, export real logs and package files. Students write and debug code. Submit the grading screenshot, code archive and complete dialogue without a report.
- **Lab6 concurrency, locks & multithreading.** Follows a just-in-time TODO-driven flow (no upfront reading wall) for the three TODOs in `user/tests/sync_lab/my_sync.c`: ticket spinlock (`my_ticket_lock`/`my_ticket_unlock`), 3-state futex sleep mutex (`my_mutex_lock`/`my_mutex_unlock`), and bounded producer-consumer ring buffer (`my_bbuf_push`/`my_bbuf_pop`). The tutor can explain approaches in prose, run builds and grading, explain output, export authentic logs and package submissions; students write and debug code. Five scoring items (10/20/15/30/25) total 100 points. Submit the grading screenshot, code archive and complete dialogue (`agent_logs/`) without a report.

The current development version is **0.7.23-dev** and has no release tag yet.

## Installation

Install [Node.js](https://nodejs.org/) 22.20 or later, then run:

```bash
npx skills add DyingCoderLin/OS-Lab-Tutor -g
```

This uses the [Skills CLI](https://github.com/vercel-labs/skills) to install this repository's `tutor`. Follow the prompts to select your AI tool. `-g` makes it available across projects; omit it to install only in the current project.

Start a new chat after installation and select the `tutor` skill. In Codex, explicitly select it or type `$tutor`, for example:

```text
$tutor Guide me through ChCore Lab2, starting from my current progress.
```

Based on [TuTor](https://github.com/kevinnio/tutor) · [MIT License](LICENSE)

## Course project setup

Lab1 uses `templates/AGENTS.lab1.md` and `templates/CLAUDE.lab1.md`. Lab2 uses `templates/AGENTS.lab2.md` and `templates/CLAUDE.lab2.md`. Course maintainers place each pair in the matching lab directory as `AGENTS.md` and `CLAUDE.md`. The entrypoints require loading the full skill and the matching lab guide.

Lab2 requires a skill copy containing `references/lab2-guide.md`. For a course-provided local update, its entrypoint supports directly reading the sibling `DyingCoderLin_OS-Lab-Tutor` repository. Remote installation commands retrieve remote content, so local changes must reach that remote before they become available through those commands.

For Lab3, use `templates/AGENTS.lab3.md` and `templates/CLAUDE.lab3.md` with [the Lab3 guide](references/lab3-guide.md).

For Lab4, use `templates/AGENTS.lab4.md` and `templates/CLAUDE.lab4.md` with [the Lab4 guide](references/lab4-guide.md).

For Lab5, use `templates/AGENTS.lab5.md` and `templates/CLAUDE.lab5.md` with [the Lab5 guide](references/lab5-guide.md).

For Lab6, use `templates/AGENTS.lab6.md` and `templates/CLAUDE.lab6.md` with [the Lab6 guide](references/sync-guide.md).
