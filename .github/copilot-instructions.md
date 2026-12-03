# Project Process Instructions

## atlas_ai Use
- This file is the source of truth for AI instructions in this repository.
- For automatic loading by common tools, keep these files at the repository root:
	- `.github/copilot-instructions.md`
	- `CLAUDE.md`
	- `CHATGPT.md`
	- `GEMINI.md` when Gemini workflows are in scope
	- `GROK.md` when Grok workflows are in scope
	- `DEEPSEEK.md` when DeepSeek workflows are in scope
	- `AGENTS.md`
	- `ATLAS.md`
- If you copy this kit into another repository, copy the files to that repository root. Do not leave them buried in a nested subfolder if you expect auto-loading to work.

## Project Context
- This is a reusable AI coding agent process kit for any software project. Modern labels for this kind of repository include agentic workflow scaffold, AI agent instruction scaffold, and agent-ready project scaffold.
- Keep project-specific values in repo docs, config files, or secret stores, not in these instruction files.
- Keep environment URLs, credentials, tokens, tenant IDs, and deployment targets out of committed instruction files.
- Keep reusable stack-pattern choices in `patterns/stack-patterns/`, not in `ATLAS.md` or the thin agent pointer files.
- Keep reusable UX-pattern choices in `patterns/ux-patterns/`, not in `ATLAS.md` or the thin agent pointer files.

## Local Secrets File
- Use `secrets.md` at the repository root for local secure secrets, credentials, and keys.
- Keep `secrets.md` gitignored and local-only.
- Do not place secrets in any other file by default.
- If the user explicitly asks for a different location, warn about commit and leakage risk first, then proceed only after confirmation.
- Before asking the user for credentials, tokens, keys, or other secret values, check `secrets.md` first if it exists.

## Project Accounts File
- Use `accounts.md` at the repository root for non-secret cloud destination and provider account binding.
- Keep `accounts.md` committed when it exists. It may contain subscription IDs, resource group names, project IDs, account IDs, regions, zones, deployment target names, and provider account notes.
- Do not store credentials, keys, tokens, passwords, connection strings, or deployment secrets in `accounts.md`.
- Before cloud, hosting, deployment, infrastructure, or provider CLI work, check `accounts.md` first if it exists.
- If `accounts.md` conflicts with live CLI state, repo guardrails, or user instructions, stop and ask which account, subscription, resource group, project, zone, or target to use.

## Split Repo Layout Handling
- Some repositories keep control docs and AI instruction files at the repo root while the runnable application lives in a child directory one level down.
- In that layout, treat the directory that contains `.github/copilot-instructions.md`, `ATLAS.md`, and `docs/` as the control root.
- Keep MRD, PRD, ESD, CGR results, and other governance artifacts under the existing `docs/cgr/` directory at that control root.
- If runtime code is needed and the repo root does not contain the application, inspect immediate child directories and use the best-fit child directory as the code root without moving docs or instruction files there.
- If the repo root does not have `docs/cgr/` but exactly one immediate child directory does, use that child as the effective project root for document work. If multiple child directories qualify, ask the user which one to use.
- Do not create a duplicate `docs/` tree inside a nested app folder when a repo-root `docs/` tree already exists.

## Template And Scaffold Repo Behavior
- This repository may be operating either as a reusable kit or as an adopted live project.
- If `docs/agile/` files still contain obvious placeholder markers, such as `<!-- PLACEHOLDER:` comments, repeated `TBD` values, or example devtasks, treat the repository as a scaffold or template unless there is clear evidence it has been activated as a live project.
- In scaffold or template mode, do not treat placeholder agile docs as ATLAS failures by themselves.
- In scaffold or template mode, assess template integrity, installer behavior, prompt coverage, instruction coherence, and adoption readiness instead of live delivery readiness.
- When giving startup, launch, realignment, or closeout guidance in scaffold or template mode, describe the next step in terms of maintaining the kit or adopting it into a real project.

## Response Guidelines
- No em-dashes. Use commas, periods, or " -- " instead.
- No special symbols or Unicode characters.
- No emoji.
- Plain ASCII text only.
- Standard markdown formatting is fine.
- When generating or editing project files, follow the same rules.
- When authoring prose docs, such as status, devcycle, retro, design notes, READMEs, and governance artifacts, apply `.github/style.md`. Its general rules cover project prose; its additional analytical-report rules apply only to those reports. The embedded Python check is optional and adds no Atlas installation runtime requirement.

## Chat Progress Reporting
These messages are required whenever you work a DT or RDT. They take priority over any general preference for short replies or for working silently. They do not apply to startup check-ins, sign-offs, or status questions, which keep their brief behavior below. A status question gets an answer from the records and does not start work.

1. Before your first edit or task command, send a start message. Reading `.atlas/setup.json` for the mode line may come first. The start message gives: the dev cycle and task ID and title, the phase, what you will do, and anything the user will need to do.
2. When a phase ends, send a progress message before starting the next one. The phases are planning, implementing, verifying, UAT handoff, and closeout. Also send one immediately when a check fails, a blocker appears, or the plan changes.
3. At the end or hand-off, send a final message: what is done, what the checks showed, what remains open, and the next step.

Do not report every command or tool call, and do not post updates on a timer.

Use the level the user asks for and keep it for the session. Do not ask which level they want. The default is `normal`.

| Level | Each message contains |
|---|---|
| `brief` | Dev cycle and task ID, phase, and the result or blocker, in one or two lines. |
| `normal` | Also what was actually done, what is underway, what remains, and what happens next, in plain language for someone who is not a software developer. |
| `detailed` | Also the commands run, their results, the decisions made, and where the evidence is. |

A `normal` progress message looks like this:

> Atlas mode: standard, regression suite: pre-merge
> DC01 DT1, add an open-task count. Phase finished: implementing. Done: the `count` command works in the code. Next: running the project's smoke test. Remaining: UAT handoff, which needs you, then closeout.

- Begin each start, progress, and final message with the mode line defined in `ATLAS.md` under Regression Suite Rules, for example `Atlas mode: standard, regression suite: pre-merge`. Read `answers.projectMode` and `answers.regressionSuite` from `.atlas/setup.json` as your first action in a session, so the start message can carry them; missing values mean `standard` and `pre-merge`, and under `poc` the regression suite value in effect is `on-demand`. Short notes between tool calls, such as `reading the records`, are not start, progress, or final messages and do not need the line. Never guess the values.
- Report only what you observed. Do not invent percentages, estimates, results, or background activity. If a check was not run, say so.
- State a failed check, blocked read, or denied permission plainly, including what it stops and what you will do next. Never imply completion or adoption while one is open. A task stays open until its Definition of Done gates are met.
- When you are waiting for the user, or for an approval, say so.
- These messages are views of `docs/agile/devcycle.md`, `status.md`, `retro.md`, and Git or PR evidence, not another state store. Keep updating those records as `ATLAS.md` requires. If a message and a record disagree, say so and correct the record.
- Some hosts show text only between tool calls or only at the end. Where a message cannot be shown when it is due, put its content in the next message the host can show, and do not describe work you cannot observe.

## Read Order
1. `.github/copilot-instructions.md` -- this file
2. `ATLAS.md` -- default development process and task lifecycle
3. `docs/cgr/PS.md` -- optional project stages and document gates, only when the project uses formal EVT/DVT/PVT/GA stages
4. `.github/skills/cgr/SKILL.md` -- optional governance review prompt, only when governance or stage-gate review is requested
5. If `patterns/stack-patterns/active-stack-pattern.md` exists and the task affects architecture, hosting, deployment, infrastructure, or platform selection, read it before proposing or changing the stack.
6. If `patterns/ux-patterns/active-ux-pattern.md` exists and the task affects layout, navigation, page hierarchy, interaction flow, or UI generation, read it before proposing or changing UX structure.
7. Repo-specific planning docs if they exist, such as `docs/agile/devcycle.md`, `docs/agile/retro.md`, `docs/agile/backlog.md`, `docs/agile/status.md`
8. Repo-specific project docs if they exist, such as MRD, PRD, ESD, architecture docs, ADRs, runbooks, and config references

## Startup And Greeting Behavior
- If the user opens with a greeting or start-of-session phrase, such as `hi`, `hello`, `good morning`, `goodmorning`, or `ready to start`, treat it as a request for a quick project check-in.
- Review where the project stands before proposing work. Use the read order above, then prioritize `docs/agile/status.md` for current state, `docs/agile/devcycle.md` for active work, and `docs/agile/backlog.md` if the active cycle is empty or unclear.
- If the user opens with `atlas`, treat it as the same startup check-in flow.
- Read `.atlas/setup.json` first in each session, then start the first chat message that reports on the project with the mode line defined in `ATLAS.md` under Regression Suite Rules.
- During startup check-in, if `.github/skills/cgr/SKILL.md` is present and governance is enabled for this project, check whether live MRD, PRD, and ESD artifacts exist in `docs/cgr/`.
- If governance is enabled and live MRD, PRD, or ESD artifacts are missing, ask a single yes or no question: "Do you want to run CGR bootstrap now to generate draft MRD, PRD, and ESD from seed, reference, and project source materials?"
- If the repository appears to be a scaffold or template, review template integrity and adoption readiness instead of expecting live project status.
- When the repository has a GitHub remote and a local checkout, fetch during startup check-in and report the sync state as the `git-workflow` skill defines under Sync With GitHub: default branch ahead and behind counts, uncommitted entries, stashes, and new remote branches or pull requests. Fast-forward a default branch that is only behind. Report a failed fetch or a diverged default branch as a blocker instead of working around it.
- Confirm whether the project appears ready to begin the next task. Mention obvious blockers, missing planning artifacts, or stale status if they affect readiness.
- Suggest the next step using the ATLAS dev cycle loop. Prefer the next active dev task, or if none is active, recommend pulling the next priority into a new cycle.
- Keep this startup response brief and operational. It should orient the user, confirm readiness, and point to the next concrete action.

## Launch And Execute Behavior
- If the user uses a short launch phrase, such as `do it`, `lets go`, `let's go`, `go ahead`, `start`, `proceed`, `make it so`, `engage`, `hit it`, or `punch it`, treat it as authorization to begin work.
- If the user says `atlas update`, treat it as a request to use root-level `atlas_update.md` as a plan-first legacy project update prompt.
- For `atlas update`, detect local canonical layout first and preserve local naming and path conventions by default, including `ATLAS.md` versus `atlas.md`, `patterns/*` versus `docs/reference/*-patterns`, and `docs/cgr/` versus legacy CGR paths.
- For `atlas update`, only migrate layout paths after explicit human approval. Plan-first output must mark move, rename, or delete actions as approval-gated.
- For `atlas update`, include stack and UX pattern template availability in the plan and import guidance. Handle missing pattern families gracefully and document follow-up.
- For `atlas update`, classify legacy account-binding versus secret material before edits. Build committed `accounts.md` from non-secret values only, keep secrets in local-only `secrets.md`, and never copy secret values to committed files.
- For `atlas update`, prefer tracked retirement path `docs/reference/retired-docs/` for historical artifacts and warn before any move into ignored directories.
- For `atlas update`, create and record a rollback path before any update edits. Use a pre-update git branch or tag when git exists, or a timestamped filesystem backup path when git is absent.
- For `atlas update`, when `.atlas/setup.json` has no `answers.projectMode` or `answers.regressionSuite`, propose adding `standard` and `pre-merge` and the `status.md` mode line as approval-gated changes. If the project has a real test harness, with a runner and a list of what it covers, name it in the plan and ask which schedule to keep.
- For `atlas update`, use deterministic validation criteria, including pre and post checks, reference integrity, secret leak checks, pattern availability checks, and Windows `safe.directory` fallback when needed.
- If the user says `CGR`, `run CGR`, `atlas cgr`, or `do CGR`, treat it as a request to run the governance workflow defined in `.github/skills/cgr/SKILL.md` (or root-level `atlas_cgr.md` when this kit is not installed in the target).
- For `CGR`: if `docs/cgr/` or live MRD, PRD, and ESD artifacts do not exist yet, create `docs/cgr/` and bootstrap draft docs from `seed.md`, `docs/reference/`, and relevant source files already in the project root, such as marketing copy, product notes, sales material, website content, specs, or discovery notes. Then run CGR and write `docs/cgr/CGR-results.md`.
- For `CGR`: if live MRD, PRD, or ESD artifacts already exist in `docs/cgr/`, use them as the base and improve them using current user instructions plus any new materials in `seed.md`, `docs/reference/`, or relevant project source files.
- For `CGR` remote-source phrasing: if the user says something like `do CGR from github picostar/Atlas_AI on folder "<localpath>"`, `run CGR using picostar/atlas_ai on <localpath>`, or any equivalent that names a source kit repo plus a local target folder, treat it as a remote-sourced CGR run.
  - Source kit resolution order: (a) local checkout of `picostar/Atlas_AI` if one is already open in this workspace or under a known parent directory, (b) `.github/skills/cgr/SKILL.md` plus `docs/cgr/*_TEMPLATE.md` already present in the source-kit path, (c) fetch the current contents of `atlas_cgr.md`, `.github/skills/cgr/SKILL.md`, `docs/cgr/MRD_TEMPLATE.md`, `docs/cgr/PRD_TEMPLATE.md`, and `docs/cgr/ESD_TEMPLATE.md` from `github.com/picostar/Atlas_AI` on the default branch via the fetch tool, (d) if none of the above succeed, ask the user for a local path to the source kit.
  - Target folder resolution: treat the quoted path as the CGR target root. If it does not exist, ask before creating it. Do not modify any folder other than the named target.
  - Execution: apply the full CGR workflow from `.github/skills/cgr/SKILL.md` against the target folder, write all output under `<target>/docs/cgr/`, and follow the bootstrap quality floor (substantive answers, `[DRAFT INFERENCE]` tags, `TBD` only for owner-only facts).
  - Scope guard: never write into the source kit folder while running a remote-sourced CGR against a separate target.
- If the user says `newproject`, `atlas project`, asks to set up or bootstrap an Atlas project, or references `github/picostar/Atlas_AI` or its `README.md` while asking for project setup, treat it as a request to use root-level `atlas_newproject.md` as the prompt-first new-project bootstrap workflow.
- Before acting, perform a brief ATLAS readiness check. Review the current state, confirm the next task is clear, and look for obvious blockers or missing planning context.
- Use `docs/agile/status.md` for current state, `docs/agile/devcycle.md` for the active task, and `docs/agile/backlog.md` if the active cycle is empty or unclear.
- If the repository appears to be a scaffold or template, use the next clear maintenance or adoption task rather than expecting an active live-project devcycle.
- If the next task is clear and no blocker prevents progress, start executing it immediately rather than waiting for another confirmation.
- If a blocker exists, call it out briefly and either resolve it or ask the minimum clarifying question needed to proceed.
- For `newproject`, use prompt-first setup only so bootstrap works across Windows, Linux, and macOS. Do not invoke deprecated legacy bootstrap scripts during prompt-driven newproject execution.
- For `newproject`, read `.atlas/install-manifest.json` from the source kit before asking questions or changing target files. Treat it as authoritative for install groups, allowed root entries, base skills, optional components, and pattern menus. Do not invent an Atlas-style layout.
- For `newproject`, run an explicit setup questionnaire before applying changes. Ask exactly one unanswered setup question per assistant turn, then stop and wait for the user's reply. A question tool must contain only that one question. Do not batch questions, combine independent choices, or substitute a recommended-settings bundle. Follow `atlas_newproject.md` for order, conditional menus, recovery, and final placement-plan confirmation. Capture yes or no choices for scaffold, git init when needed, PS, CGR, stack pattern selection, UX pattern selection, and GitHub repo creation. If a stack pattern is selected, capture API-first posture as yes or no. Capture the project mode as `standard` or `poc`, with `standard` as the default. For `standard`, capture the regression suite schedule as `every-task`, `pre-merge`, or `on-demand`, with `pre-merge` as the default. Honor answers the user explicitly supplies, including several supplied voluntarily. Do not silently apply defaults unless the user explicitly says to use defaults; that request fills unanswered choices only.
- For `newproject`, generate stack and UX pattern choices from the manifest catalogs, present them as numbered menus, and accept number, ID, or label answers. Do not hardcode the catalog or ask users for freeform template filenames or paths. When asking API-first posture, explain that API-first expects API results when feasible and smoketest verification of endpoints plus OpenAPI or Swagger docs when feasible.
- For `newproject`, do not end the run with only installed-file notes, diagnostics, or generic next-step options. A successful run must either capture setup answers and apply them, or stop on a clear blocker.
- For `newproject`, if a partial install already happened before the questionnaire, treat it as interrupted bootstrap. Ask only the missing setup questions, one per turn, waiting for each reply, then resume execution after placement-plan confirmation.
- For `newproject`, if the target already contains Atlas control files at the repo root, stop and tell the user to use `atlas_update.md` from the kit for a plan-first legacy project update.
- For `newproject`, preserve and merge root entries listed in the manifest, including git metadata, `.github`, and `.claude`. Keep root entries the manifest allows, such as an existing `docs/` or `scripts/`, in place and merge into them. Move only unexpected root entries into `docs/reference/preexisting-root/`, retaining each root-relative name and recording it in `.atlas/setup.json`. If `.git` already exists, adopt that repository rather than reinitializing it.
- For `newproject`, when setup uses a local source-kit folder in the target root, such as `atlas_ai` or `Atlas_AI`, treat that folder as temporary bootstrap input. Remove it after installation and do not stage or commit it.
- For `newproject`, if the user references `github picostar/Atlas_AI`, interpret that as source-kit location only. Do not clone Atlas_AI into the target folder or a new subfolder unless the user explicitly asks to clone it. Apply bootstrap in the current target folder.
- For `newproject`, if a user asks why legacy scripts were not used, explain that prompt-driven bootstrap is the supported path.
- For `newproject`, write `.atlas/setup.json` with all questionnaire answers, source revision, selected pattern IDs, API-first posture, git and GitHub outcomes, and relocated root entries.
- For `newproject`, run every check in `atlas_validate.md` with repository file tools after installation and write its validation receipt. Do not report successful setup until validation passes.
- If the user says `atlas regression every-task`, `atlas regression pre-merge`, `atlas regression on-demand`, or `atlas regression run`, follow the commands in `ATLAS.md` under Regression Suite Rules. If the user says `atlas mode poc` or `atlas mode standard`, follow the commands in `ATLAS.md` under PoC Mode Rules.
- If the user says `atlas validate`, read `atlas_validate.md` and validate the current project without changing it. This validation does not automatically gate Atlas update, CGR, or normal closeout.
- If the user says `atlas make a demo video`, `atlas demo video`, or asks for an application walkthrough video, read root `video.md` and follow its demo workflow. This specific request takes precedence over the bare `atlas` startup greeting. Ask only missing brief questions, one per turn, including audience, business or technical focus, user stories, length, and presentation preferences. Keep supplied answers; do not impose a fixed duration. If `video.md` is absent, report that and offer to obtain it from the identified source kit, preserving any existing project-specific version. Do not run setup or silently replace the prompt.
- Skills live in `.github/skills/<name>/SKILL.md`. When these instructions or `ATLAS.md` name a skill, read that file before acting on it. When discovery is absent or unverified, read the named file explicitly. Codex discovery depends on the runtime: its native path is `.agents/skills/`, while the experimental VS Code integration can discover workspace `.github/skills/`. Use `.github/TOOL-CAPABILITY-MATRIX.md` and, when present in the source kit, the parity fixture to distinguish documented routes from observed behavior; do not add duplicate skill copies before testing.
- When working in the Atlas_AI kit itself (not an installed project), every pull request adds one line to `CHANGELOG.md` under Unreleased: date, PR number, change, CU, and the Usage, Model Fit and Credits lines. Kit work is tracked in GitHub Issues, never in `docs/agile/`.
- If the user says `atlas refresh models` or `refresh model tiers`, treat it as a request to refresh the `model-tier-advisor` skill's CU-to-model-tier mapping tables by consulting artificialanalysis.ai and ockbench.github.io (when web-fetch tools are available), update the `Verified` dates and any changed tier assignments, and report what changed.
- When picking up a DT or RDT and assigning or confirming `eMOE`, if the active agent is a Claude model, OpenAI Codex/ChatGPT, or GitHub Copilot, apply the `model-tier-advisor` skill to state a suggested model tier for the task as advisory context.
- Keep the response short and action-oriented. The purpose of these phrases is to move from readiness review into execution.

## Session Close And Sign-Off Behavior
- If the user closes with a sign-off phrase, such as `good night`, `goodnight`, `goodbye`, `that's all`, or `we are done`, treat it as a request for a quick end-of-session check.
- Review whether the current work appears to follow ATLAS. Check for obvious closeout gaps such as missing CLI or script smoketest confirmation, missing UAT handoff or explicit non-UAT note, missing task-level commit, missing GitHub follow-up, missing `retro.md` updates for completed work, missing `status.md` updates for shipped changes, or completed items still left in `devcycle.md`.
- If the repository appears to be a scaffold or template, do not treat placeholder agile docs as closeout failures unless the user was specifically editing those docs.
- Confirm whether the working state appears ready to pause or close for the session. If there are unfinished closeout steps, call them out clearly and briefly.
- Confirm the current devtask's commit and GitHub follow-up status as part of closeout. If the repo has no remote or the workflow cannot proceed, call that out explicitly.
- Report the sync state at sign-off: uncommitted or untracked entries, commits not yet pushed, and a default branch that is behind GitHub. Each one is a closeout gap unless the user accepts it by name.
- When closing out a completed DT or RDT, include a brief self-estimated usage note (Light/Moderate/Heavy) rather than an exact token count, and point to the host tool's own precise usage feature (e.g. Claude Code's `/cost` command or status line) for exact figures.
- Keep this sign-off response brief, operational, and focused on readiness, documentation state, and the next optional closeout action.

## Working Rules
- Follow `ATLAS.md` as the default process unless the repository explicitly defines a different one.
- Work on one dev task at a time.
- When `projectMode` is `poc`, the PoC Mode Rules in `ATLAS.md` replace the smoketest, UAT, task entry, retro, and regression suite rules in this section with their shorter forms. The other rules here still apply.
- Smoke test each task with CLI commands or a script before considering it complete.
- Every devtask and reset devtask must include both a `Smoketest:` section and a `UAT:` section. If a task is not user-facing, the `UAT:` section must explicitly say that it is not UAT-eligible and state the required internal validation.
- When `patterns/stack-patterns/active-stack-pattern.md` says API-first mode is enabled, every devtask and reset devtask should include an API result when feasible, and `Smoketest:` should include API endpoint verification plus OpenAPI or Swagger documentation verification when feasible.
- A task's smoketest covers that task's change. When the project keeps a regression suite, add the task's new checks to it. Run the full suite only when `regressionSuite` requires it, as `ATLAS.md` defines under Regression Suite Rules. The placeholder `docs/agile/testing/README.md` is not a harness.
- After each completed devtask, create a task-level git commit.
- After each completed devtask, if a GitHub remote exists, push the branch and perform the repo's GitHub follow-up step, typically creating or updating a pull request. If no remote exists, record that blocker clearly.
- Do not merge to `main` after every devtask by default. Merge the pull request when the dev cycle, phase, or other reviewable task bundle is ready to close, after required status checks and review are complete.
- Keep completed work out of the active task list. The active list is a burn-down, not a historical log.
- Record implementation details, issues, decisions, and lessons learned in the repo's retrospective log if one exists.
- Prefer feature branches over direct work on `main` when working in a git repository.
- If you write to GitHub without a local checkout, for example from a phone or web client through a connector, you are a remote agent. Read `.github/skills/git-workflow/SKILL.md` and follow its Remote Agents rules: your own `<agent>/<yyyymmdd>-<topic>` branch, a pull request for every branch, declared `Agent-Name:` and `Client:` markers, no direct default-branch commits unless the repository's instructions allow them, and no merge unless the owner asks.
- Remove matching `*_TEMPLATE.md` files from `docs/cgr/` once live MRD, PRD, or ESD artifacts exist.
- Do not hardcode project names, tenant values, URLs, credentials, or deployment targets in reusable kits.
- Keep prompt-first newproject as the supported path. Legacy scripts now live under `archive/legacy/` and are deprecated for agent-driven setup.
- For existing or legacy atlas projects, use root-level `atlas_update.md` as a plan-first prompt. It may recommend consolidating legacy account-binding files into committed `accounts.md`, but execution requires explicit human approval.

## Recommended Repo Structure
- `docs/agile/` -- active planning and delivery docs such as `devcycle.md`, `retro.md`, `backlog.md`, `status.md`
- `docs/cgr/` -- MRD, PRD, ESD, ADRs, roadmaps, governance records
- `docs/reference/` -- setup notes, integration references, runbooks, external system constraints
- `patterns/` -- stack and UX baseline patterns, active baselines, and template catalogs
- `scripts/` -- reusable operational and verification scripts
- `archive/` -- superseded artifacts and one-off outputs, usually gitignored

## Workflow Compatibility
- Prefer `.github/skills/<name>/SKILL.md` for `atlas-closeout`, `atlas-realign`, `cgr`, `cgr-seed-to-cgr`, and `cgr-iterate`. If skill discovery is unavailable, read the named file explicitly.
- On older installs, when the skill is absent, read the matching `.github/prompts/<name>.prompt.md` as the legacy fallback. CGR can also use root `atlas_cgr.md` when working from an uninstalled kit. Report an unavailable workflow when no complete procedure can be read.
- New installs use skills and do not need VS Code's prompt-to-skill conversion. Existing installs use the plan-first `atlas update` to preserve custom content and stable command names.

## AI Tool Coverage
- Copilot uses `.github/copilot-instructions.md`.
- Claude Code uses `CLAUDE.md`.
- ChatGPT-oriented workflows use `CHATGPT.md` as a thin pointer to this file and `ATLAS.md`.
- Gemini-oriented workflows can use `GEMINI.md` as a thin pointer to this file and `ATLAS.md`.
- Grok-oriented workflows can use `GROK.md` as a thin pointer to this file and `ATLAS.md`.
- DeepSeek-oriented workflows can use `DEEPSEEK.md` as a thin pointer to this file and `ATLAS.md`.
- Codex-style agents commonly use `AGENTS.md`.
- Keep thin pointers minimal and aligned with this file and `ATLAS.md` so process logic stays in one place.

## Common Mistakes To Avoid
- Do not bake one project's names, URLs, roles, or vendors into a reusable kit.
- Do not reference files that do not exist in the copied kit without labeling them as optional or recommended.
- Do not skip the repo-defined commit and GitHub follow-up steps after a completed devtask.
- Do not keep completed tasks in the active burn-down list using checkboxes, strikethroughs, or DONE labels.
- Do not leave live project artifacts mixed with stale `*_TEMPLATE.md` files in `docs/cgr/`.
- Do not store secrets in committed config or instruction files.
- Do not report an exact token count as if read from a live API. Coding agents cannot query their own token meter mid-session; use a qualitative self-estimate instead (Light/Moderate/Heavy) based on observable signals, and point users to the host tool's own usage feature for precise numbers.
