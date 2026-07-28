---
name: github-ticket-flow
description: Full plan, parallelize, verify, cross-review workflow for implementing a Meetily GitHub issue end to end, from fetching the issue through shipping and reporting back to it. Use whenever asked to process, implement, pick up, work on, or close a GitHub issue in this repo, whether referenced by number (#123, issue 456) or by description, and whenever asked to "run the ticket flow" or "follow the flow" for a piece of work here. This project-local skill governs over the global `ticket-flow` skill (which targets Mantis) for anything in this repo — it encodes this repo's actual branch naming, commit format, PR mechanics, and `gh`/issue:// tool names.
triggers:
  - process issue
  - implement issue
  - pick up issue #
  - work on ticket
  - close out issue
  - run the ticket flow
---

# GitHub ticket flow (Meetily): plan, parallelize, verify, cross-review

An issue fails in one of two places almost every time: it gets built from a plan nobody reviewed, or it gets called "done" because a model read the diff and it looked right, not because anything actually ran. This flow exists to close both gaps without turning every one-line fix into ceremony.

## Proportionality first

Read the issue before deciding how heavy a pass this needs.

- **Trivial** (copy fix, config value, one-line guard, obvious typo): fetch it, fix it, run it, report back. Skip Gate A and Gate B. Never skip Verify or the report-back note.
- **Real change** (new behavior, bug with a non-obvious root cause, anything touching more than one file in a load-bearing way): run the full flow below.

When unsure which bucket an issue falls into, treat it as real. Downgrading an issue that turns out to need Gate A after code already exists is the exact mistake this flow is built to avoid.

## Repo facts this flow relies on

- **Remote and issue tracker (confirmed, not a guess)**: `origin` is `AnsCodeLab/meetily`, a fork — and **this fork has GitHub Issues disabled entirely**. The real tracker is upstream, `Zackriya-Solutions/meeting-minutes` (default branch `main`, plus the `devtest` integration branch `CONTRIBUTING.md` describes). Always fetch with `issue://Zackriya-Solutions/meeting-minutes/<N>` — plain `issue://<N>` resolves against `origin` and will always fail here. Every `gh issue …` command needs `--repo Zackriya-Solutions/meeting-minutes` explicitly, since the local `gh` repo context defaults to `origin`.
- **Branch strategy** (`CONTRIBUTING.md`): `main` is production, `devtest` is the integration branch, feature branches are cut from `devtest`. Work happens on a branch in this fork; PRs go from that fork branch to `Zackriya-Solutions/meeting-minutes:devtest` (`gh pr create --repo Zackriya-Solutions/meeting-minutes --base devtest --head AnsCodeLab:<branch>`), not to `main`.
- **Commit format**: Conventional commits — `<type>(<scope>): <subject>`, types `feat|fix|docs|style|refactor|test|chore`.
- **PR mechanics**: link the issue in the PR body (`Fixes #123` / `Closes #123`), fill out `.github/pull_request_template.md`. Because PRs target `devtest` and GitHub only auto-closes linked issues on merge to the repo's **default branch** (`main`), merging into `devtest` will **not** auto-close the issue — closing it is a manual, user-approved step (see Reporting back).
- **CI is manual, not a merge gate**: every workflow under `.github/workflows/` (`build.yml`, `build-macos.yml`, `build-windows.yml`, `build-linux.yml`, `build-devtest.yml`, `release.yml`, `pr-main-check.yml`) is `workflow_dispatch`-triggered — nothing runs automatically on PR open, and nothing blocks merge today. "Ensure CI passes" in this repo means: run the actual verification yourself (below), and only invoke a workflow manually (`gh workflow run <file>`) if the change genuinely needs a built artifact to validate — consult `.github/workflows/WORKFLOWS_OVERVIEW.md` first rather than guessing which one.
- **Verify commands**: Rust core lives in `frontend/src-tauri` — `cargo check` and `cargo test` there for anything touching the Tauri/Rust side. Frontend has `pnpm run lint` (`next lint`) but **no wired test runner** — `frontend/tests/lib/*.test.{js,mjs,ts}` exist but nothing in `package.json` or CI invokes them; if a change touches code those files cover, run them directly (`node frontend/tests/lib/<file>`) and say so plainly rather than implying a real suite ran. `pnpm run dev` alone won't exercise recording/DB/transcription — those need the actual Tauri runtime (`pnpm run tauri:dev`), per `CLAUDE.md`.

## The flow

| Phase | What happens |
|---|---|
| 0. Context | Confirm `CLAUDE.md` covers the area the issue touches (it's thorough for the Tauri desktop core; thin/absent for anything outside it). If genuinely missing for what this issue touches, stop and ask rather than guess conventions. |
| 1. Fetch and scope | Pull the issue via `issue://Zackriya-Solutions/meeting-minutes/<N>` (title, body, labels, comments). Treat the issue text as primary intent; ask the user only what it genuinely leaves ambiguous. Research prior art / relevant code read-only before proposing anything — check for an already-linked PR (`pr://<N>` against this fork, or search upstream). |
| 2. Plan | Break the issue into modules, tasks, and dependencies. Write it down as a real plan, not a mental outline. |
| Gate A. Plan review | An independent pass reviews the plan document alone, without the planning session's reasoning trail, before any code is written. Catches a bad architecture call while fixing it costs a rewrite of the plan, not the codebase. Skip only for Trivial issues. |
| 3. Parallel implementation | Independent modules go to separate agent sessions in one batch, not one session working serially through all of them. |
| 4. Verify | Run it. Execute the changed path with the actual commands above, and for a bug report specifically reproduce it first, then confirm the reproduction no longer triggers. A model re-reading its own diff and approving it is not verification. |
| Gate B. Cross-review | A reviewer that did not write the code reviews it cold, with no summary from the implementer shown first, ideally a different model or vendor than the one that built it (use the `codex` skill for a genuine second vendor when available; otherwise an isolated same-vendor reviewer subagent still avoids the model grading its own homework). It forms its own opinion before it ever sees anyone else's. Skip only for Trivial issues. |
| 5. Reconcile | Where feedback agrees, fix first. Where it conflicts, check the actual running code, don't pick a side by vote. |
| 6. Ship | Commit (conventional format), push the feature branch to this fork, open a PR against `Zackriya-Solutions/meeting-minutes:devtest` with `Fixes #<N>` in the body and the PR template filled out. Trigger a manual build workflow only if the change needs a built artifact to validate — see Repo facts. |
| 7. Deploy | This repo has no automated deploy path — "deploy" here is: PR reviewed and merged into `devtest` (and later promoted to `main` for a release, per `CONTRIBUTING.md`'s branch strategy). Don't invent a rollout beyond what the repo actually does. |
| 8. Report back | Close the loop on the issue itself (see below). Never optional, including for Trivial issues. |

## Tracking the run

Use the `todo` tool for any Real-change issue: one phase per row (Plan, Gate A, Implement, Verify, Gate B, Reconcile, Ship, Report), so progress is visible without having to be narrated.

## Reporting back to the issue

After Phase 6/7 land (or after the trivial fix is verified):

1. Comment on the issue summarizing what changed, referencing the actual commit/PR: `gh issue comment <N> --repo Zackriya-Solutions/meeting-minutes --body "..."`.
2. Close the issue via `gh issue close <N> --repo Zackriya-Solutions/meeting-minutes` only after the user has confirmed the fix is merged/deployed or has explicitly approved closing it — never flip it to closed on your own judgment alone, and remember merging into `devtest` does not auto-close it even with `Fixes #N` in the PR (see Repo facts).
3. If the issue references other issues (task-list checkboxes, "related to #N"), leave them untouched unless the user asked to close them too.
4. For Real-change issues, fold the cost figure from below into the same comment.

## Tracking cost (Real issues only)

Two extra review passes are a deliberate trade of tokens for correctness. Whether that trade was worth it on a given issue is a judgment call for whoever reads the report, not something to hide from them.

- Each subagent spawned for Plan Review, Parallel Implementation, and Gate B returns a `total_tokens` figure on completion; sum these across the run.
- Report the total in the closing comment as a token count, e.g. "~42k tokens across 4 agent passes (1 plan review, 2 implementation, 1 cross-review)." Token counts don't drift with pricing changes; they're the durable figure.
- Do not convert to a dollar amount unless the project's own rules file defines a current rate. A hardcoded per-token price goes stale the moment vendor pricing changes, and a wrong dollar figure is worse than no dollar figure.
- Skip this section entirely for Trivial issues; a one-line fix doesn't need a cost report any more than it needs Gate A or Gate B.

## What this flow deliberately does not do

It does not replace judgment with ceremony. A Trivial issue that gets the full Gate A/Gate B treatment wastes two extra agent passes for no benefit; a Real-change issue that skips them is exactly the failure mode this flow exists to prevent. It also does not pretend this repo has CI gates or an automated deploy pipeline it doesn't have — see Repo facts for what "verify" and "deploy" actually mean here. When genuinely unsure which bucket an issue is in, ask the user rather than guessing wrong in the expensive direction.
