---
name: council
description: Trigger this if the user says 'council'.
---

# Council

Before a code review, check outstanding feedback and run relevant checks.
When edits are authorized, fix known in-scope issues first and rerun affected
checks. For a read-only audit, pass known issues along without editing.

Bring in three delegates to help with the user's request, usually for review
or feedback. Use one strong model from each of three different providers, at
high reasoning effort. If the user names other council members for this
request, use those. Otherwise the council is:

| Seat | T3 provider instance | Model family | `target.options` |
| --- | --- | --- | --- |
| Claude Opus | `claudeAgent` | latest `claude-opus-*` (5.6 or newer) | `{"effort":"high"}` |
| GPT Astra | `codex` | latest `gpt-*-astra` (6.3 or newer) | `{"reasoningEffort":"high"}` |
| Gemini Neon | `antigravity` | latest `gemini-*-neon` | `{"thought_level":"high"}` |

In T3 Code, call `orchestrator_capabilities` and resolve each family to the
newest model ID it lists. Do not hardcode IDs. For Gemini Neon, take from that
same response the newest model of the `antigravity` instance whose ID ends with
`-neon`; if none is listed, report the seat as missing instead of
using another Gemini model. Gemini Neon reads images: for a visual review, put
the absolute paths of the screenshots or mockups in its `task`. Pass the options
explicitly: Astra's default reasoning effort is not `high`, and Gemini Neon's default
`thought_level` differs between machines. Start one `delegate_task` per seat in
parallel (`role: "review"`, `mode: "async"`), each with its own
`clientRequestId`, new for every round. Elsewhere, use the harness's subagent tools.

If a provider is disabled or no model meets the seat’s requirements, report it
instead of substituting. Never fill the Opus seat with Sonnet. Ask the user
whether to continue with two seats.

Give each delegate the request, context and proof. Require read-only work
without edits, commits, pushes, comments or subagents. Ask reviewers to flag
redundant tests. Unless the repo requires a test, accept direct proof for
narrow fixes and UI polish. Ask for a permanent test only when they identify
a realistic regression existing checks miss.

Verify findings against the code as each result arrives. Keep the reviewed
snapshot unchanged until all delegates finish the round. Summarize findings,
disagreements and next steps before applying authorized fixes.

For a code review, ask each delegate for a score out of 10, or use the scale
specified by a threshold request below.
The parent counts each full review pass as one round per PR or MR and
carries that count across sessions. Before filing, track the work that will
become the PR or MR. A fresh review after fixes starts a new round. Include
`Rounds already done on this PR: N` in every delegate brief (use `MR` for a
merge request).

For read-only requests, report only in the thread. Otherwise, if the work ends in a PR or MR, put the results in its description. Put this
section before the attribution line at the end. Translate the heading to the
description's language (`## Revue du conseil`, `Tours : 2`):

```markdown
## Council review

Rounds: 2

| Delegate | Round 1 | Round 2 |
| --- | --- | --- |
| Claude Opus | 7/10 | 9/10 |
| GPT Astra | 8/10 | 10/10 |
| Gemini Neon | 7/10 | 9/10 |
```

If a delegate gives no score, write `no score`. Do not invent one.
If edits are authorized and the PR is open, edit the description (`pr-forge` has the command). Do not
post a comment for this.
If there is no PR, put the same results in the final reply only.

For a read-only request, stop after reporting. Otherwise fix confirmed issues
and request a fresh review after changes.
For plain `council`, continue until all delegates are satisfied
with the outcome, for at most 3 rounds. After that, show the open disagreements
and let the user decide.

For `council jusqu'à N` or `council until N`, request a score from each delegate
in every round. Use a scale of 10 unless the request specifies another scale,
as in `council jusqu'à 85/100`. Stop when every delegate's score in the current
round is strictly greater than N. A missing score cannot satisfy the threshold.

Continue without a round cap in this mode. Compare each delegate's numeric
score with their score in the preceding round. If no score rises for two
consecutive rounds, stop and report the scores and remaining disagreements.
A missing score does not count as an increase. Any increase resets the
stagnation count.

Do not let repeated reviews result in scope creep. It is your job to fight to
keep scope limited.
