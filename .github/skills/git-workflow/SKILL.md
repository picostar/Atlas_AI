---
name: git-workflow
description: 'Git workflow conventions. Use when creating branches, writing commit messages, managing PRs, syncing a local checkout with GitHub, or writing to GitHub from a phone or web client. Covers feature branches, commit format, merge strategy, session sync, and remote agents.'
---

# Git Workflow

## When to Use

- Creating feature branches for new work
- Writing commit messages
- Managing pull requests
- Setting up git in a new project
- Starting or pausing a session in a repository that has a GitHub remote
- Writing to GitHub without a local checkout

## Branch Strategy

- Work on short-lived branches, not directly on `main`
- Branch naming: `feature/<short-description>`, `fix/<short-description>`, `chore/<short-description>`, `rdt/<short-description>`
- Use `main` as the normal pull request base branch unless the repo defines another base branch
- Use the active feature, fix, chore, or reset branch as the pull request head branch
- Keep branches short-lived -- merge the pull request and delete the branch after the dev cycle, phase, or reviewable task bundle closes

## Sync With GitHub

GitHub can change while a local checkout sits idle: a pull request merges, or a remote agent pushes from a phone or web client. Check before working, not after.

At session start, and before creating a branch:

- Run `git fetch origin`. If it fails, say so and do not treat remote-tracking refs as current.
- Report the default branch's ahead and behind counts (`git rev-list --left-right --count main...origin/main`), the number of uncommitted or untracked entries, the stash count, and any remote branches or open pull requests created since the last session.
- If the local default branch is behind and has no local-only commits, fast-forward it. When it is not checked out, use `git fetch origin main:main`. When it is checked out, use `git merge --ff-only origin/main`.
- If the fast-forward is refused, or the default branch is both ahead and behind, stop and report it. Reconcile on a separate branch. Do not reset, rebase published commits, or force.
- Create new branches from `origin/main`, not from a local default branch that may be stale.
- Do not commit on the local default branch. Local-only commits there are the usual cause of divergence.

After a pull request merges on GitHub, fast-forward the local default branch the same way before starting the next task.

Before pausing a session:

- Commit or name every remaining uncommitted file. Do not leave work only in the working folder or only in a stash.
- Push every branch that has local-only commits. A `wip/<topic>` branch is acceptable for unfinished work.

## Remote Agents

A remote agent is any agent that writes to GitHub without a local checkout, for example an assistant on a phone or a web client using a GitHub connector. It cannot see local uncommitted work and usually cannot run the project's smoketest. These rules keep its work easy to find and safe to integrate.

A remote agent must:

- Work on its own branch, named `<agent>/<yyyymmdd>-<topic>`, for example `val/20261130-hall-sensor-notes`. Create it from the current head of the default branch.
- Open a pull request to the default branch for every branch. Do not commit to the default branch directly, unless the repository's own instructions explicitly allow it, for example a notes-only repository.
- Use one topic per branch, and start a new branch after a pull request merges. Do not reuse a merged branch.
- Push only to branches carrying its own prefix. To change another branch, open a pull request against it or comment on its pull request.
- Put these declared markers in the pull request description, and in commit trailers when the client allows: `Agent-Name: <name>` and `Client: <client and device type>`.
- State in the pull request what was and was not verified. When no smoketest ran, write `Smoketest: not run, remote agent`. Never record an unperformed check as passed.
- Leave the pull request open unless the owner asks for the merge in that conversation. Before merging, check `accounts.md` and the repository's workflows for a deployment triggered by the default branch, and say so first when one exists.
- Never force-push, delete branches, or rewrite history.

A local agent that finds remote-agent work must:

- Treat unfamiliar remote branches and pull requests as work to preserve, not as clutter.
- Fetch and review an open remote-agent pull request before starting work that touches the same files.
- Run the task's smoketest on remote-agent code changes before treating the task as done. Documentation-only changes can record `Not UAT-eligible` with the review performed.

## Commit Messages

Format: `<type>: <short summary>`

When working from `devcycle.md`, start the summary with the DT or RDT identifier, for example `feat: DT3 add user authentication endpoint`.

Types:
- `feat` -- new feature or capability
- `fix` -- bug fix
- `docs` -- documentation only
- `refactor` -- code change that does not add a feature or fix a bug
- `test` -- adding or updating tests
- `chore` -- maintenance, dependencies, tooling

Examples:
- `feat: add user authentication endpoint`
- `fix: correct date parsing in report generator`
- `docs: update deployment instructions`
- `chore: update atlas_ai kit to latest`

## Rules

- Create at least one small, descriptive commit per DT or RDT instead of batching completed tasks together
- Commit after the smoketest passes and the `UAT:` section is completed so the handoff or explicit non-UAT note is based on committed work
- If a GitHub remote exists, push the active branch after each completed DT or RDT
- If the repository uses GitHub for review, create or update the related pull request after each completed DT or RDT
- Do not merge to `main` after every DT by default. Merge the pull request when the dev cycle, phase, or reviewable task bundle is ready to close
- A single-DT dev cycle may merge after that DT is complete, reviewed, and required status checks pass
- If no GitHub remote exists, record that blocker instead of silently skipping the follow-up
- Do not use `--force` push without explicit user approval
- Do not use `--no-verify` to skip hooks
- Do not amend published commits without user approval
- Include the DT or RDT identifier in the commit message when working from a devcycle task
- Stage and review changes before committing -- no blind `git add -A` on large repos
- Before asking the user for credentials, tokens, keys, or other secret values, check `secrets.md` at the repository root first if it exists
- Do not place secrets in any other file by default; if the user requests an override, warn first and proceed only after confirmation

## Common Commands

```bash
# Create and switch to a feature branch
git checkout -b feature/my-feature

# Stage specific files
git add <file>

# Commit with message
git commit -m "feat: add new feature"

# Push branch
git push -u origin feature/my-feature

# Merge the pull request after review and required status checks pass
gh pr merge --merge --delete-branch
```
