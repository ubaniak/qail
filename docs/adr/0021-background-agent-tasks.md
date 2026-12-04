# ADR-0021: Background agent tasks in the Agent Console (Jules-style)

**Status**: Proposed. Plan only; nothing here is built yet. Builds on ADR-0020.

## Context

Jules (Google's coding agent) works differently from a chat. You hand it a
task, and it works on its own and comes back with a pull request:

| Jules feature | What it means |
|---|---|
| Isolated workspace per task | Fresh cloud VM, repo cloned, deps installed, tests run there |
| Plan first | Reads the repo, posts a step-by-step plan, waits for approval; you can steer while it works |
| Ends as a PR | Shows a diff, pushes a branch, opens a PR |
| Many tasks at once | A list of tasks running side by side, checked on later |
| Critic | A second pass reviews the code before you see it |
| Per-repo setup + memory | Setup script per repo; remembers preferences |
| Triggers | GitHub issue label / `@jules`, CLI/API, schedules |

Today's Agent Console (ADR-0020) is a chat. Things that get in the way of
Jules-style work:

1. **A run lives as long as the HTTP request.** `handleChat` derives its
   context from `r.Context()`, so closing the tab stops the agent.
2. **Agents work in the real checkout.** The scope's `cwd` is the cloned
   repo, so two tasks in one repo would collide, and so would the user.
3. **One live run per (scope, agent)**, keyed by `threadKey`. No queue.
4. **Permissions need a human at the card**, with a 10-minute timeout.
   Nobody is at the card in background work.
5. **qail only runs while the Electron app is open.** The tray app
   (decided 2026-11-24, `qail tray`) is the long-running process this
   needs.

There is already a seed: `/shipit` runs write `.agent/runs/<id>/state.json`
plus files, and the console lists them (`listRuns`). The agents themselves
will live in `ubaniak/shipit`, which is empty today.

## Decision (proposed)

Add **tasks** to the Agent Console: a unit of background work that runs
in its own git worktree, goes through plan → approve → code → review →
PR, and keeps going when the browser is closed.

### Split of responsibilities

**qail is the mechanics. shipit is the judgment.**

| qail (`internal/console`, Go) | shipit (agents + skills, Markdown) |
|---|---|
| Task store, queue, concurrency limit | Agent definitions: `planner`, `coder`, `critic` |
| Git worktree per task, branch naming, cleanup | The `/shipit` skill (the pipeline prompt) |
| Running `claude` per phase, resuming sessions | Plan format, review rubric, summary format |
| Permission policy for unattended runs | Repo conventions it should learn (memory file) |
| Push branch, open draft PR (via `gh`) | PR description template |
| Triggers: manual, GitHub issue label, schedule | Prompts for issue-sourced and scheduled tasks |
| Task list UI, live log, diff view, approval cards | — |

The contract between them is small and file-based, so either side can
change without the other:

- qail runs `claude --agent <shipit agent>` (or `/shipit <phase>`) in the
  worktree, with the task prompt and the paths below in
  `--append-system-prompt`.
- Agents write their outputs to `.agent/runs/<task-id>/` in the worktree,
  which is the `/shipit` convention the console already reads:
  `plan.md`, `review.json` (`{"verdict": "approve"|"changes", "notes": [...]}`),
  `summary.md` (becomes the PR body), and `state.json`.
- qail adds `.agent/` to the worktree's `.git/info/exclude` so it never
  lands in a commit.

### Task lifecycle

```
queued → setting_up → planning → awaiting_approval → coding → reviewing → pushing → pr_open
                         ↑              │ (feedback)      ↑         │ (changes, max N)
                         └──────────────┘                 └─────────┘
any state → needs_input (a permission or question only the user can answer)
any state → failed | cancelled
pr_open → coding (follow-up from a PR comment or the user) → … → pr_open
```

1. **Setup.** `git fetch`, then
   `git worktree add ~/.qail/worktrees/<ws>/<repo>/<task-id> -b qail/<slug>-<short-id> origin/<default>`.
   Run the repo's existing qail post-install scripts in the worktree. That
   is Jules's per-repo setup script, and qail already has it.
2. **Plan.** Run the `planner` agent with `--permission-mode plan`. In plan
   mode the CLI ends by calling `ExitPlanMode`, which arrives as a
   `can_use_tool` control request on stdio, the same channel the
   permission cards use today. qail parks that request as the task's
   **approval card** (plan text + Approve / Revise with feedback / Cancel).
   No timeout for this card. Approve resumes the same session with
   `--permission-mode acceptEdits`. Revise denies with the feedback as the
   message, and the planner revises.
3. **Code.** The `coder` agent implements the plan, runs the tests, and
   commits in the worktree. The user can **steer** at any time: a message
   typed into a running task is queued and sent as the next turn
   (`--resume`) when the current turn ends, or the turn is stopped first
   if they choose "interrupt".
4. **Review.** A fresh `critic` session (read-only tools, no resume) reads
   the diff against the base branch and writes `review.json`. On
   `changes`, the notes go back to the coder; after N rounds (default 2)
   the task goes to the user with the critic's notes instead of looping.
5. **Ship.** Push the branch, open a **draft** PR with `summary.md` as the
   body, using the user's installed `gh`, found the way ADR-0020 finds
   `claude`. qail never merges. The worktree is kept until the PR is merged
   or closed, or the user deletes the task.

### Running in the background

- A `taskRunner` goroutine pool in the console owns task processes, with a
  context that belongs to the task, not to a request. The UI subscribes
  to a task's events over SSE, and events also go to
  `~/.qail/console/tasks/<id>/events.jsonl`, so a reopened tab replays
  the log.
- Task records live in `~/.qail/console/tasks/<id>/task.json` (prompt,
  scope, source, status, branch, worktree, session ids per phase, PR URL,
  cost). On start, qail marks tasks that were mid-turn as interrupted and
  resumes them from their last session id. Queued tasks just carry on.
- Concurrency limit: default 2 running tasks, set in config. Chats keep
  working beside tasks; chats and tasks never share a worktree.

### Permissions when nobody is watching

Each phase gets a policy instead of a card for every tool:

- **Plan, review:** read-only tools only (as today, allowed without asking).
- **Code:** `acceptEdits`, but writes outside the worktree are denied. Bash
  commands on a per-repo allowlist (test/build/lint, from shipit's defaults
  plus the repo's `.claude/settings.json`) are allowed. Network and
  `git push` from the agent are denied, because qail does the push itself.
- Anything else puts the task in **needs_input**, with the card waiting
  without a timeout and a tray notification. The task doesn't fail.

A worktree is not a sandbox. Phase 5 looks at running the coder under
Claude Code's sandbox settings or in a container.

### Triggers

- **Manual:** "New task" in the console (scope + prompt), and
  `qail task new <ws>[/<repo>] "<prompt>"` on the CLI. Both go through the
  same queue.
- **GitHub issue label:** qail binds to localhost only, so there are no
  webhooks. It polls `gh api` every few minutes for open issues labelled
  `qail` in repos that are in a workspace. Each issue becomes a task with
  the issue as the prompt. The PR says `Closes #n`, and qail comments the
  PR link on the issue.
- **Schedule:** saved task templates with a cron expression (for example
  "weekly: bump dependencies and fix what breaks"). They only fire while
  qail is running. A missed run fires once at the next start.
- **PR follow-up:** new review comments on a task's PR (polled the same
  way) can start a follow-up turn in the same worktree and session, if
  the user turns that on for the task.

### UI (embedded console)

- A **Tasks** view beside Agents: a list with status chips, repo, age and
  cost, filtered by status. Count badges for `awaiting_approval` and
  `needs_input` also show in the tray menu.
- **Task detail:** the prompt, the plan card, a live log (the chat rendering
  we already have), the diff against the base branch, the critic's notes,
  a link to the PR, and a steering input.

## Phases

| # | Where | Delivers |
|---|---|---|
| 0 | shipit | Repo layout as a Claude Code plugin: `agents/planner.md`, `agents/coder.md`, `agents/critic.md`, `skills/shipit/SKILL.md`, and `CONTRACT.md` documenting the `.agent/runs` files above. Move the current `/shipit` definition here. |
| 1 | qail | Task store, background runner decoupled from requests, worktree per task, queue + concurrency, task list + live log + diff view, manual creation (UI + `qail task new`). Ends at a local branch, no gate or PR yet. Fixes "closing the tab stops the agent" for tasks. |
| 2 | qail | Plan approval via `ExitPlanMode`, revise with feedback, steering messages, `needs_input` + the unattended permission policy, resume after restart. |
| 3 | qail + shipit | Critic loop, push, draft PR via `gh`, PR follow-up from comments. |
| 4 | qail | Triggers: GitHub issue label polling, schedules. Tray notifications and badges. |
| 5 | both | Hardening: sandbox/container for the coder, cost and time caps per task, a repo memory file the agents keep (Jules's "remembers preferences"), and workspace-wide tasks across repos. |

Phase 1 depends on `qail tray` being the long-running process. Until it
lands, tasks run only while the Electron app or `qail console` is open.

## Consequences

- The console grows from a chat into a job runner, roughly a new
  `internal/console/tasks` package plus UI. Chats are unchanged.
- Disk: one worktree per open task (shared object store, so mostly
  working-tree size) plus whatever the setup scripts install.
- Agents run unattended on the user's machine with their `claude` login and
  `gh` credentials. The permission policy and "qail pushes, the agent
  doesn't" are what keep that safe enough. Costs show per task.
- The agents can change in shipit without a qail release, as long as the
  file contract holds.

## Alternatives considered

- **Cloud VMs per task (Jules exactly).** Real isolation and the laptop can
  sleep, but it needs infrastructure, secrets and a hosted service.
  Against qail's local-first design. It could be added later as another
  runner behind the same task model.
- **Fresh clone per task instead of a worktree.** Simpler to reason about,
  but slower, uses more disk, and gets no shared fetches. Worktrees are
  what Claude Code's own `--worktree` does.
- **One long `claude` session doing plan + code + review.** Simpler, but no
  hard approval gate, and the critic would review its own work with the
  same context. Separate phases cost a little more and give a real gate
  and a second opinion.
- **Approval gate via a prompt ("wait for OK") instead of plan mode.**
  Relies on the model to stop. `ExitPlanMode` over the stdio control
  protocol is enforced by the CLI.

## Open questions

1. **Local only, or a cloud runner later?** This plan is local worktrees.
2. **Workspace-wide tasks:** one worktree and one PR per repo touched, or
   repo-scoped tasks only? Proposed: repo-scoped only until phase 5.
3. **How shipit gets installed:** a Claude Code plugin (loaded per run with
   `--plugin-dir ~/.qail/shipit`, so the user's `~/.claude` stays clean),
   copied into `~/.claude/agents`, or vendored per repo? Proposed: plugin,
   cloned or updated by qail. The flag needs checking against the current CLI.
4. **What happens to today's chat `/shipit`?** Proposed: it becomes the
   pipeline that tasks run, and typing `/shipit` in a chat offers to turn
   it into a task.
5. **Unattended permission defaults:** is the allowlist above the right
   level of trust, or should the first tasks run with every non-read tool
   going to `needs_input`?
6. **PRs as draft or ready?** Proposed: draft.
7. **Trigger label and polling interval** (`qail`, 5 minutes?), and whether
   issue triggers need an explicit opt-in per repo.
8. **Limits:** default concurrency (2?), and per-task cost or time caps.
