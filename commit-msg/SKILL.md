---
name: commit-msg
description: Write Conventional Commit messages. Use when the user asks for a commit message or to commit changes.
---

Cuts noise from commit messages while preserving intent and reasoning.
Group changes into multiple commits when they span different concerns. Use when user says "write a commit msg", "commit message", "generate commit", or invokes /commit. Auto-triggers when staging changes.

Write commit messages terse and exact. Conventional Commits format. No fluff. Why over what.

## Workflow

1. Inspect `git status --short`, `git diff`, `git diff --cached`, and relevant untracked files.
2. Identify the requested scope from the current request and conversation; note any unrelated changes already present.
3. Group changes by concern, identifying whole files or selected hunks for each commit.
4. For a message-only request, output messages and the files or hunks they cover. When committing is requested, follow the staging rules below.

## Message Rules

- Default template: `<type>: <imperative and concise summary>`
- Monorepo template: `<type>(<package scope>): <imperative and concise summary>`
- Types: `feat`, `fix`, `refactor`, `perf`, `docs`, `test`, `chore`, `build`, `ci`, `style`, `revert`
- Imperative mood: "add", "fix", "remove" — not "added", "adds", "adding"
- <=50 chars when possible, hard cap 72, no trailing period
- Include body only when: breaking changes, message need more context
- Lowercase except for proper nouns, acronyms
- Do not include: AI attribution in the commit message, Emojis, restating the file/package name

## Grouping Rules

Group by concern, not by file type or file count. Use one commit for one purpose; split independent changes.

Keep implementation, tests, and required generated or lockfile updates together. Each commit should be coherent without relying on unstaged changes or a later commit.

## Staging and committing

- Stage only changes within the requested scope. Preserve unrelated staged and unstaged work; resolve unclear ownership or scope before committing.
- Stage whole files with `git add -- <paths>` when all their changes belong to the commit. Otherwise select hunks with `git add -p -- <paths>` or apply a reviewed patch to the index. Check patches with `git apply --cached --check` before applying them.
- Before each commit, review the full `git diff --cached` and run `git diff --cached --check`. Confirm the staged content matches the intended concern and includes its dependencies.
- After committing, inspect `git status --short` and report the commit IDs and remaining changes.

## Response examples

Diff: API routes change grouped by concerns

- ❌ "feat: change orders to checkout and add delete endpoint"
- ✅
  ```
  1.
  <message>
  feat(api)!: rename /v1/orders to /v1/checkout

  BREAKING CHANGE: clients on /v1/orders must migrate to /v1/checkout
  before 2026-06-01. Old route returns 410 after that date.
  </message>

  <files>
    - api/orders.js
    ...
  </files>

  2.
  <message>
  feat(api): add DELETE /v1/checkout/:id
  </message>

  <files>
    - api/orders.js
    ...
  </files>
  ```

Diff: new endpoint for user profile with body explaining the why

- ❌ "feat: add a new endpoint to get user profile information from the database"
- ✅
  ```
  <message>
  feat(api): add GET /users/:id/profile

  Mobile client needs profile data without the full user payload
  to reduce LTE bandwidth on cold-launch screens.

  Closes #128
  </message>

  <files>
    - api/users.js
    ...
  </files>
  ```

## Boundaries

A message-only request does not authorize changing Git state. An explicit commit request authorizes staging and committing the requested changes. Amend, push, or rewrite history only when requested.

Output proposed messages as code blocks ready to paste. Flag unexpected files, such as unrelated large binaries.
