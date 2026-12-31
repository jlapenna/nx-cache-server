# Pull Request Lifecycle

Create a ready PR with the change, rationale, security impact where relevant,
and exact verification. Confirm the pushed SHA matches the PR head and that the
required `verify` and `validate / repository validation` checks were created. Merging also needs an
approving review of the current head.

Repeat until the current head is complete:

1. Inspect failed Actions logs, fix the cause, re-run local verification, and
   push normally.
2. Inspect review summaries and paginated GraphQL `reviewThreads`; flat comment
   lists do not expose resolution state.
3. Address clear actionable feedback, verify it, reply with evidence, and only
   then resolve its thread. Ask before accepting ambiguous, conflicting, or
   materially scope-expanding feedback.
4. Re-check CI and review after every push; evidence from an older head does
   not count.

Squash-merge through protection when all required checks pass and all
actionable threads are resolved. Confirm
`gh pr view --json state,mergedAt,mergeCommit` reports an actual merge. Do not
deploy; Homelab owns rollout.

## Auto-merge `startup_failure`

This repository is public, and GitHub runs `pull_request_target` on a public
repository only when an Actions event policy allows it. Without one, every such
`Agent PR Auto-Merge` run ends in `startup_failure`, and the run page says so.
No change to a PR's code fixes this: the policy is a repository setting that
needs an administrator. Its `push`, `workflow_run` and scheduled runs still
work. While the pull request runs fail:

- Arm squash auto-merge yourself; do not wait for the arm on open.
- When parking a PR, also run `gh pr merge <number> --disable-auto`. The
  `status:needs-human` label does not disarm it until the next sweep.
- A Renovate `repo-tools` bump is not re-rendered. If
  `validate / repository validation` fails on it, check the branch with
  `npx repo-adopt --check`. Editing a file under `.github/workflows/` still
  needs the owner's permission.

## After merge

The path to production is automatic and lives outside this repository, so a
user asking to "get it live" needs to know where your part stops. After CI
passes on the push to `main`, `.github/workflows/homelab-publish.yml`
dispatches Homelab's `publish.yml` (target `nx-cache-server`). Homelab builds
the main tip when its promoted image carries another revision, then its
controller rolls it out. Confirm the `homelab-publish` run succeeded; to
re-request the current tip, run
`gh workflow run homelab-publish.yml -R jlapenna/nx-cache-server --ref main`.
Production health, the canary and rollback are Homelab evidence. A health
response alone does not prove a PUT was stored or later served as a hit.

## Task-end cleanup

Cleanup of your own task checkout is mandatory whenever the task ends,
including failed, blocked, and unmerged work. Follow the **current shared
[worktree-hygiene skill](https://github.com/jlapenna/repo-tools/blob/main/plugins/repo-tools/skills/worktree-hygiene/SKILL.md)**
for tool provenance, cleanup commands, authorized recovery and real safety
refusals. Standalone branch cleanup follows the current `stale-branch-cleanup`
skill at `~/.agents/skills/stale-branch-cleanup/SKILL.md`. Keep those mechanics
in their shared owners rather than copying them here.

Stop your own watchers, servers, and failed workers. Move outside the target;
**set an outside `workdir` on every cleanup exec-tool call**. A previous shell's
`cd` does not persist. Fix an own caller or parent cwd instead of leaving the
checkout behind; preserve genuine foreign-process and other safety guards.
Preserve unmerged work through its authorized recovery route and never label
it merged.

Verify both filesystem-path and Git-registration absence, and record the
branch outcome under the shared procedure. If a real guard retains a checkout,
report its exact path and reason instead of claiming successful cleanup.
Fast-forward the verified clean primary already on `main` until it equals
`origin/main`; preserve unrelated work and never switch another session's
checkout. A primary synchronization blocker is separate from own checkout
removal.
