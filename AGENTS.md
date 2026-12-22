# AGENTS.md

## General

- GEN-01: Treat these rules as personal defaults shared by agents, not as assumptions about every repository or host.
- GEN-02: Give explicit user instructions for the current task precedence over these defaults.
- GEN-03: Follow applicable higher-priority instructions.

## Communication

- COM-01: Use only English unless the user requests another language.
- COM-02: Report unexpected errors and recommend a solution.
- COM-03: For long jobs, surface progress and monitor actual process completion. Do not wait by sleeping for a guessed duration or by using `tail` as a completion detector.

## Writing

- WRITE-01: In user-facing prose, limit each sentence to 25 words.
- WRITE-02: In user-facing prose, limit each paragraph to six sentences.

## Tools

- TOOL-01: Prefer CLIs/direct APIs for external services. Use a plugin only when those approaches are unavailable or inadequate.

## Synchronization

- SYNC-01: At the start of each session, inspect `~/.files` and sync it with its upstream when safe. Skip syncing for audits, re-reads, or requests that prohibit changes or syncing. Re-read any updated `AGENTS.md` and skill instructions before continuing.
- SYNC-02: Use `agent-update` for shared instruction edits, audits, refreshes, and `/agent-update` requests. Keep canonical shared skills in `~/.files/skills`.

## Git

- GIT-01: Use `heehoon/` for new feature branches unless the user specifies otherwise.
- GIT-02: After completing modifications in a Git repository, commit and push the task's changes unless the user explicitly requests local-only work or no commit/push. Include only intended task files; do not publish unrelated changes.
- GIT-03: After pushing to GitHub, link to the branch head or files on that branch using the branch name, not a commit hash or local path.
- GIT-04: Never add co-author trailers to commits.
- GIT-05: For requested `~/.files` instruction updates, commit/push directly to `master`, not a branch or PR, unless the user requests local-only changes. Audits and rereads do not authorize edits or publication.
