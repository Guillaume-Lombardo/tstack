---
name: sol-loop
description: Use when the user says "sol loop" or "sol-loop", or when another skill (full-send, full-stop, next-lot) asks for a sol-loop review.
---

# sol-loop

This is a workflow for making your code changes more correct before (or
sometimes after) filing a pull request. tl;dr - use OpenAI's GPT Astra to review
your code in a loop. The skill keeps its `sol-loop` name; the reviewer is Astra.

Make the most minimal possible changes to appease the Astra reviewers. Be careful
of scope creep and don't be scared to push back.

## Budget

Experience over many loops: round 1 almost always finds a real bug, round 2
often does, and after round 3 only nits remain, except for security-sensitive
code. Spend rounds accordingly.

- **Round 1 is full**: the whole change, base to working tree.
- **Round 2 and later see the delta only**: the diff since the state the
  previous round reviewed, plus the open finding ids. Never resend the full
  change as something to re-review, and never ask Astra to re-read the repo.
- **Stop as soon as a round has no real blocker or should.** Nits and
  suggestions do not earn another round. Declined nits and comment, doc, or
  format-only fixes need no new round.
- **`sol-loop`** has no round limit, including for sensitive changes.
  **`sol-loop N`** allows at most N rounds in total on the same PR, MR, or
  ticket.
- The parent tracks completed rounds per PR, MR, or ticket across sessions.
  Before starting an Astra round, stop if the completed count has reached the
  requested maximum. Every review brief includes `Rounds already done on this PR: N`
  (use `MR` or `ticket` as appropriate). Append ` of max M` when a maximum
  applies. Close and count a round only after Astra and all security passes
  attached to that round have finished. Record the count and last reviewed
  state in the ledger for the next session.
- **Checkpoint every 5 rounds** (after rounds 5, 10, 15...). Before the next
  round, run the loop check below. See "Loop checkpoint and split".
- **Design alert from round 3 onward.** If findings belong to the same family
  as earlier rounds (same heuristic, same function, the same kind of input
  slipping through a different gap), stop. Another round will only find the
  next case. See "Design alert".
- **Keep rounds short.** Each brief names the exact diff and files. The
  reviewer reads the diff and the code it directly calls or is called by,
  nothing more.
- One Astra reviewer per round. Astra must not start subagents or reviewers.
- Keep a ledger: id, severity, family (a 2-4 word label for the kind of
  problem), round, outcome, usage if returned. Never guess usage.

## 1. Scope

Run `git status --short`. Do not stash, discard, or include unrelated
changes. Limit review to the change paths if they separate cleanly.
Otherwise stop and ask.

Find the base after `git fetch origin`:

- PR: `gh pr view <n> --json baseRefName,headRefOid`. On GitLab, read
  `target_branch` and `sha` from the MR (see `pr-forge`). Check out the branch
  only if clean. Confirm `HEAD` is the PR head, or ahead only by this
  change. Base: `git merge-base HEAD origin/<baseRefName>`.
- Local: `git merge-base HEAD origin/<default-branch>`. No remote: a base
  the user names, or `HEAD` for uncommitted changes only.

The change is base to working tree in those paths, with untracked files.
State intent and out-of-scope in 1-2 sentences. Run covering checks. Do not
send code this change breaks. Note missing or pre-failing checks in the brief.

Classify the change as **sensitive** if the diff touches authentication,
sessions, tenant or organization scoping, secrets or credentials, crypto, or
permission checks. Use `xhigh` effort and the security review below for
sensitive changes.

Before each round, record the reviewed state: commit the work in progress on
the task branch (or save `git diff <base>` to a file under `.agent-tmp/` if
you must not commit yet). The next round's delta is computed from it.

## 2. Start Astra

In T3, call `orchestrator_capabilities`. Pick the latest Astra (`gpt-*-astra`, 6.3 or newer, on
the `codex` instance) unless the user named a version. Do not hardcode an ID.
Always pass the effort explicitly, every round: Astra's default in T3 is not `high`.
Use `target.options: {"reasoningEffort":"high"}`, or `"xhigh"` for a sensitive
change. Record provider, model, and effort only if exposed. Use
`delegate_task` every round (`role: "review"`, `mode: "async"`). Save
`taskId`. New `clientRequestId` per round. `childThreadId` is storage, not
the next target. Do not use `t3_thread_send`, `create_threads`, or
`t3_thread_launch` for review.

If T3 tools are not listed, try one direct capability call. Outside T3, use
a native Astra subagent and keep its ID. In Claude Code, use a custom subagent
only if it is set up to run Astra. If no route runs Astra, report the blocker. Do
not substitute a model.

Do not edit scoped files while review runs. Wait for the completion notice.
Do not end your turn while the review is pending unless an async completion
notice will wake you. Do not start a second Astra reviewer. Timeout, error, or
no reply is not approval. On failure, cancel, verify stop, and check the round
budget before restarting with the ledger.

Reviewers do no repository or container cleanup. Return the verdict, evidence,
and any remaining resources, then stop. See `cleanup` for the parent's role.

Include the proof in every brief. Ask reviewers to flag redundant tests and
name the realistic regression existing checks miss before requesting a new
permanent test. Accept direct proof for narrow fixes and UI polish unless
the repo requires a test.

Round 1 brief (T3 children get no history):

```
Review only. Do not edit, commit, push, comment on PRs/MRs, or start subagents.
Repo: <abs path> Base: <sha> Intent: <intent> Out of scope: <scope> Checks and proof: <results>
Rounds already done on this PR: <count>
See: git diff <base> [-- <paths>]; git status --short (read untracked).
Read the diff and the code it directly calls or is called by. Do not scan the
rest of the repo. Find bugs, broken callers, mismatch with intent.
Skip style unless it hides a bug. Hold to the smallest change. Flag code,
tests, or guards the intent does not need. Other paths, rare cases, small
perf, extra compat: nits.
blocker = intended case wrong. should = real bug callers will hit, in intent. nit = rest.
Reply:
VERDICT: APPROVE or CHANGES
S1 [blocker|should|nit] <file>:<line> <claim>. Fix: <suggestion> (stable ids)
```

### Security review (sensitive changes only)

For a sensitive change, run one Claude security review in parallel with Astra
in round 1. When the current round would otherwise be the last (including
when it uses the final allowed round), keep it open for a final security pass
on the same full change. Evaluate that pass before closing the round.
Use the latest `claude-opus-*` version 5.5 or later on the `claudeAgent`
instance with `{"effort":"high"}`, `role: "review"`, and `mode: "async"`.
Use the same read-only rules and include the round count in the brief.
Brief it on the threat model only: who can call this, what crosses a trust or
tenant boundary, where secrets flow, what a missing check would expose. Merge
its findings into the same ledger with an `X` prefix (`X1`, `X2`). If Claude
is not available, say so in the report; do not skip silently.

## 3. Answer findings

Check each finding and severity yourself. Another path, rare case, or
small cost is a nit, whatever label it came with.

- Agree: smallest fix. Prefer delete or narrow over new lock, cache,
  helper, or option. Prove the fix. Keep a focused regression test only
  when required or justified by the gap above.
- Disagree: say why, with evidence (file:line, test, output).
- Out of scope or nit: decline in one line. List as follow-up.

Update the ledger, including each finding's family. Re-run checks and
`git diff --shortstat <base>`. If review grew the diff, cut first. Do not
agree just to end the loop.

## 4. Next round

Start one only if all of these hold:

- the completed round count is below the requested maximum, if one applies,
- the last round raised a real blocker or should that still needs a decision
  or a fix to verify,
- neither the design alert nor the disputed-finding stop rule applies.

Use a fresh `delegate_task` in T3, or follow up the saved native ID. Send a
short brief with the round count, intent and out-of-scope in one line, the
ledger (`fixed:` / `disagree:` / `declined:` + evidence), and the delta only:
`git diff <last-reviewed-state>` (or the saved patch file). Tell Astra: review
the delta and the open ids only, read nothing else unless the delta calls it.
Mark each old id `resolved` or `still open: <reason>`. Same severity scale,
same reply format.

## Design alert

When round 3 (or later) returns findings of the same family as earlier
rounds, the problem is the design, not the review. Typical case: a heuristic
(text extraction, parsing free-form input, name matching) where every round
finds the next input that slips through.

Do not start another round. Write a design alert:

```
Design alert: <family>
Rounds: <ids per round in this family>
Likely cause: <why the approach keeps leaking, in 1-2 sentences>
Options:
1. <rework the approach, e.g. a parser, an explicit allowlist, a stricter input contract>
2. <narrow the scope: support the intended cases only, document the limits, add fixtures>
3. <ship as is with known limits listed as follow-ups>
Recommendation: <option and why>
```

Put it in the report and, if a PR exists, in its description. Under
`full-send` or `full-stop`: if no blocker remains in the intended case, ship
with the alert and the limits listed; otherwise ask the user with the
question tool, using the alert as the question.

## Loop checkpoint and split

After every fifth completed round, read the findings of the last five rounds
and answer in the ledger. Do it even when that round used the last allowed
round of `sol-loop N`.

- **Families**: group the findings by cause (same heuristic, same function,
  same kind of input). Note which files and functions each family touches.
- **Ping-pong**: did a fix reopen an earlier finding, or did two findings ask
  for opposite behavior?
- **Trend**: are findings getting narrower (rarer edge cases, converging) or
  staying as broad (looping)? Did the diff keep growing to answer them?

The design alert and "Stop and ship" take precedence: if either already
stops the loop, follow it and add the split below as an option. Otherwise:

Converging (findings narrower each round, no ping-pong): note it in the
ledger and continue.

Looping (same families keep coming back, ping-pong, or the diff grows each
round): stop the loop and propose a split instead of another round:

```
Loop checkpoint: round <n>
Stable part (A): <files/behaviors approved and untouched by open findings>
Contested part (B): <files/behaviors the open families keep hitting>
Families: <family: ids per round>
Split: A ships in its own PR/MR. B keeps a narrower scope, its own round
counter, and <new approach if the design is at fault>.
Recommendation: <split / rework B / ship with listed limits>
```

A must work and pass its checks without B (no dead code, no half feature,
no test that needs B). If it cannot, the split is not possible: fall back to
the design alert options.

A split adds no budget: with `sol-loop N`, every later review of A or B counts
against the same N. If no round remains, propose the split and stop.

Executing the split: never rewrite a published branch. Build A on a new branch
from the base (cherry-pick or check out the stable files) and open a new PR/MR
for it. B stays on the existing branch; once A merges, merge the base into B
(no force-push). Review A's state in one delta round, then ship it: under
`full-send`, merge A after its merge gate; under `full-stop`, leave A ready to
merge. Then run `sol-loop` on B with its own counter. Do the split yourself
only under `full-send` or `full-stop` and when A is independent. Otherwise, or
when the split changes what the user asked to ship, ask the user with the
question tool, using the checkpoint as the question. Put the checkpoint in the
report and in both PR/MR descriptions.

## 5. Stop and ship

Agreed: APPROVE on the current behavior diff, no blocker or should open,
no concern of your own. If an item stays disputed after two replies, stop,
show both sides in 2-3 lines each, and let the user decide.

If a requested maximum is reached, stop and report the round count and any
unresolved findings. If fixes require review of a new state after the budget
is exhausted, stop without approval. Start another round only on a new explicit
request.

Do not push during the loop. Push after agreement only if the user asked
to push, ship, or update the PR. If you push to a PR or MR, add above the
attribution line, in the description's language:

`Reviewed with sol-loop: <N> rounds with <model>. Astra verdict: approved`.

Add `on <effort>` only if verified. Add `Security review: <N> passes` when
the Claude security review ran. If the user's instructions forbid mentioning
models or tools in PRs, write `Reviewed: <N> rounds, approved` instead, with no
model, provider or skill name.

Report: rounds, model, what Astra changed, diff size before/after, fixed and
declined findings with reasons, design alert if any, usage if exposed (else
say not), pushed or not.
