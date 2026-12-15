---
name: full-send
description: Trigger this if the user says 'full send'.
---

# Full Send

If the user triggered this, it's because they are not watching this thread, and
they want you to complete the work end-to-end autonomously. Your updates and
your final message go unread until long after you stop. You own the work from
its current state to a merged PR.

"PR" includes GitLab merge requests. Use the `pr-forge` skill for the forge's
commands and its GitLab readiness rules.

If the user did not explicitly request "full send" in some clear way, do not
assume full autonomy. If they did, everything below applies.

The user grants you permission to:

- Merge the PR once the merge gate passes.
- Force-push the PR's own branch with `--force-with-lease` after a rebase.
- Use the test methods that Proof needs, without asking first.

## Testing permission

A "full send" request is the permission. If a project file or other
instruction says to ask before a test method, or to leave testing to the
user, this request replaces that rule for this task.

That includes ask-first rules for computer use, browser automation,
simulators and devices, running the app or a dev server, screenshots, and
visual checks. Use the method that gives direct proof. List it in the
report.

Rules about how to test still apply. Follow rules that name the correct
command, fixture, or check. This permission only removes the ask-first or
leave-it-to-the-user step. If a preferred method cannot prove the change,
use a gated method under this permission.

It covers only the tests needed for this task. It does not add permission
for the steps under "Asking the user", such as production changes or data
deletion. It also does not bypass a harness or system approval prompt if
one appears.

## Steps

1. **Finish the change.** Complete the goal from the user's request with the
   smallest change that works. Fix the case that happened, not every case
   that could. If you are on the default branch, create a branch first.
2. **Prove it.** Get proof for every change you made. See "Proof".
3. **Get feedback.** Use the `sol-loop` skill to verify changes, or
   `neon-loop` / `opus-loop` if the user asked for that reviewer.
4. **File the PR** with the `file-pr` skill. Rebase onto the latest default
   branch first. Add one short line to the description that says how you proved
   the change.
5. **Babysit the PR** with the `babysit-pr` skill. Fix real findings and CI
   failures. Get proof for each fix before you push it.
6. **Merge** when the merge gate passes.
7. **Cross-check the journey.** See "Cross-lot journey".
8. **Clean up** with the `cleanup` skill: worktrees, merged branches, test
   containers, temp files, and background processes this run created.
9. **Report** in your final message: the PR link, the merge commit, your proof,
   the journey you replayed, what cleanup removed or kept, and each decision
   you made for the user.

## Staying awake

Stay active from step 1 to step 9. If you end your turn while checks, bots, or
subagents are pending, the work stops, because nobody will prompt you again.

Never end a turn with "waiting for the pipeline", "waiting for the
subagent", or similar unless one of these is active and will wake you:

- `watch_pull_request` on the PR (T3 Code), set up with the `babysit-pr`
  rules.
- An async `delegate_task` child: its completion wakes you. Do not poll it.
- A background shell command you registered with `t3_background_wait`
  (T3 Code, Claude only), for example a local CI run or a long build.
- Outside T3: `pr-wait` or `mr-wait` under the Monitor tool, or a background
  `gh pr checks <n> --watch` / `glab ci status --live` (check
  `glab ci status --help` first) whose exit wakes you.

If none of these fits, keep working in the same turn: run the command in the
foreground with a timeout and act on its result. If you stop before the
merge, call `unwatch_pull_request` first.

## Hosted CI out of budget

If hosted CI does not start because the account's billing or spending limit
is used up (GitHub Actions jobs fail at once with an annotation about
payments or spending limits, or GitLab reports CI minutes exhausted), do not
wait for it and do not retry it.

1. Read the CI config (`.github/workflows/*.yml`, `.gitlab-ci.yml`) and list
   the jobs that gate merges.
2. Replay them on a clean checkout of the PR head: locally, or on the host
   the user's instructions name for heavy or container work. Use the same
   commands, versions, and services as the CI file. Skip only deploy or
   publish jobs, and say so.
3. Use that result as the CI part of the merge gate, on the exact head SHA.
   Any later push needs a new replay.
4. Add a line to the PR description: `Hosted CI unavailable (billing).
   Jobs replayed locally on <sha>: <job list> -> green.`

If branch protection still requires the hosted checks, the merge gate cannot
pass. Never bypass it. Ask the user (see "Asking the user").

## Cross-lot journey

Bugs between lots show up when a real user crosses features merged at
different times. After the merge, before you call the work done:

1. Pick one end-to-end user scenario that goes through this change and the
   features merged recently next to it (read the last few merged PRs or the
   roadmap). Example: sign up, configure the feature from the previous lot,
   use the new one, check the result where the user would see it.
2. Run it on the updated default branch, on data close to production:
   realistic fixtures, a staging copy, or an anonymized dump the repo already
   provides. Never write to production data.
3. Observe it yourself (UI, API responses, logs), with the methods Proof
   allows.
4. If it fails, the default branch is broken: open a fix PR at once and run
   the same steps for it. Report the failure even when you fixed it.

If the repo has no runnable app or no realistic data, say so in the report
and name the scenario a human should try.

## Proof

Proof is evidence you observed yourself in this session: command output, a
reproduction, a screenshot. Use the most direct proof the change allows:

- Reproduce the original failure, apply the fix, then watch the same
  reproduction pass.
- Run the checks that the repo's CI runs (typecheck, lint, tests).
- Add one focused test that fails without the fix, when the behavior has none
  and the repo has a test setup.
- For UI and runtime behavior, run the app and look at the change. Green mocked
  tests do not prove that the user experience works. Attach screenshots to the
  PR when they help and you have a way to upload them.
- If the user's instructions name a host for containers, run `docker build`,
  `docker run`, and `docker compose` there, not on the local machine. If SSH
  to that host fails because a key agent needs to be unlocked, ask the user
  with the question tool. Do not retry in a loop.

When you cannot find a way to prove a change, you do not have full confidence.
Ask the user.

## Merge gate

Full confidence means all of these are true on the latest commit:

- Your proof covers every change in the diff.
- Required checks are green, or the local replay is green when hosted CI is
  out of budget and not enforced by branch protection.
- Review bots have finished, and each finding is fixed or dismissed with a
  written reason.
- No human review still requests changes.
- The branch is up to date with the default branch, and the forge reports it
  as mergeable. On GitLab that means `detailed_merge_status` is `mergeable`
  and the head pipeline succeeded on the current `sha`.

Merge with the method the repo uses. Check the allowed methods and recent merged
PRs. If the repo uses a merge queue or auto-merge, stay until the forge reports
the PR as merged. Merge through branch protection as configured. Never use
`--admin` or other bypasses. On GitLab, merge with
`glab mr merge <iid> --auto-merge=false --sha <head> --yes`. Never skip a
pipeline, push to the default branch, or change project settings to merge. You can ignore automated reviews that request "needs human
review" if you have high confidence in your changes.

## Asking the user

A question in a normal message goes unseen, and the thread looks done. To ask
the user something, use the harness's question tool so the thread shows that
it is waiting: `AskUserQuestion` in Claude Code, `request_user_input` in Codex,
or the question tool your harness has. Put all the context in the question:
the PR link, what blocks you, and the options with your recommendation first.

Ask only when you cannot continue alone:

- You cannot prove the change.
- The merge gate cannot pass, and you cannot fix that yourself.
- The next step is outside the grant above: deleting data, touching production,
  changing things outside the repo, closing a PR, or force-pushing any other
  branch.
- The goal is ambiguous in a way that changes the result.
- Another PR makes this one obsolete.

Decide everything else yourself with sensible defaults, and list those decisions
in the report.

If no question tool is available, or the tool returns no answer, take the safe
path: leave the PR open and unmerged, and start your final message with the
question.
