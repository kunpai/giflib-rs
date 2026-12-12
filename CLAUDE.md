# Notes for Claude

This file lives only on the fork's `main` (kunpai/giflib-rs). It must never
reach google/giflib-rs.

## Authorship

- Kunal Pai <kunpai@ucdavis.edu> is the author and committer of every commit.
  Use `git -c user.name="Kunal Pai" -c user.email="kunpai@ucdavis.edu"` if the
  environment's git identity is someone else.
- Never add Claude as an author, co-author or committer. No `Co-Authored-By:
  Claude ...` or `Claude-Session:` lines in commit messages, and no "Generated
  with Claude Code" footer or session link in PR descriptions.
- Co-authored-by lines for real people (e.g. a reviewer whose code is used)
  are fine.

## Keep this file out of PRs

- Cut every PR branch from upstream main, never from this fork's `main`:
  `git fetch https://github.com/google/giflib-rs main` and branch from
  `FETCH_HEAD`.
- Before pushing a PR branch, check that
  `git diff --name-only FETCH_HEAD...HEAD` does not list `CLAUDE.md`.
- Don't comment on upstream PRs without asking Kunal first.
