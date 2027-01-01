<!-- SPDX-FileCopyrightText: 2027 Alex Brandt <alunduil@gmail.com> -->
<!-- SPDX-License-Identifier: MIT -->

# 0. Record architecture decisions

## Status

Accepted

## Context

Some choices in this repository are hard to reverse: the language, the
TrueNAS API surface, and the image base. A commit message records what
changed but not the alternatives that were rejected, so later changes
reopen settled questions.

## Decision

We will record each architecturally significant, hard-to-reverse
decision as an Architecture Decision Record (ADR) under `docs/adr/`,
one file per decision, named `NNNN-kebab-title.md` with a zero-padded
sequence starting at `0000`.

Decisions that compare several options use the Markdown Architectural
Decision Records (MADR) template (<https://adr.github.io/madr/>). This
record uses the shorter Nygard form.

A record carries `Accepted` when it merges to `main`. `Proposed` marks
one still open for comment. A changed decision is a new record that
supersedes the old one.

`docs/adr/README.md` indexes the collection.

## Consequences

- The reasoning behind a hard-to-reverse choice outlives the pull
  request that shipped it.
- Each significant decision costs a document. Cheap-to-reverse choices
  stay in commit messages and pull request descriptions.
- An `Accepted` record's decision is fixed. Corrections that leave the
  decision intact, such as spelling or a broken link, are ordinary
  commits.
