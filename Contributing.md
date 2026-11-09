# Contributing

This page is a summary. The authoritative rules are in the repository:

- [`CLAUDE.md`](https://github.com/arthurgregorio/investlog/blob/main/CLAUDE.md) — issues, umbrellas, branches, pull requests and comments, for the whole repo;
- [`server/CLAUDE.md`](https://github.com/arthurgregorio/investlog/blob/main/server/CLAUDE.md) — server commands, Kotlin conventions, migrations and architecture;
- [`client/CLAUDE.md`](https://github.com/arthurgregorio/investlog/blob/main/client/CLAUDE.md) — client commands, tests, styling and architecture.

If this page and those files disagree, the files win.

## Every change starts with an issue

No work happens without a [GitHub issue](https://github.com/arthurgregorio/investlog/issues), not even a typo fix. The issue body is the specification, and anything learnt later goes in as a comment. Design specs and plans are never committed as files.

- **Features and sub-issues** use the sections Motivation, Dependencies (optional), Design, Out of scope and Acceptance criteria. The Design names the files, endpoints, tables and components it touches, so someone can implement it from the body alone.
- **Bugs and maintenance** use Problem, Fix and, optionally, Why.
- Each issue gets a milestone (except spikes and backlog items), a label (`feature`, `bug`, `documentation`, `maintenance`, `github_actions`) and an assignee.
- Work that introduces new screens gets the **`design required`** label and is drawn in the InvestLog design project before any code is written.

## One issue, one pull request

A PR implements exactly one issue and says `Closes #N`. Server, client and docs/infra changes never share a PR, because mixing them made review painful.

Work too big for one PR becomes an **umbrella issue** with **sub-issues**, usually one per layer. The umbrella names a long-lived `feature/<N>-<slug>` branch; each sub-issue gets its own branch and PR into that feature branch, and once all have landed, one PR merges the feature branch into `main` and closes the umbrella and every sub-issue. A dependency on another feature names that feature's umbrella, never one of its sub-issues, since a sub-issue's code only reaches `main` with its whole umbrella.

## Branches

Branches are named `feature/<N>-<slug>` or `fix/<N>-<slug>`, starting with the issue number. Maintenance and docs use `fix/`. Commit messages reference the issue with `Refs #N`.

## Code

- **No comments.** If code needs a comment to be understood, rename or restructure it. The only exception is a non-obvious *why* the code cannot express, such as a framework quirk or an upstream bug.
- **No abbreviated names**, on either side: `wallet`, not `w`; `quantity`, not `qty`.
- **Server:** official Kotlin conventions, REST controllers return `ResponseEntity<T>`, every schema change is a **new** Liquibase changelog file (never edit an applied one), and the coverage floors only go up.
- **Client:** Composition API with `<script setup>` and TypeScript, tests end in `.test.ts` next to the code, Bulma helpers before custom CSS, and Prettier only on the files you touched.

## Before opening a PR

Run the checks for the layer you changed (see [Local development](Local-development)); CI runs the same ones (see [CI pipeline](CI-pipeline)).
