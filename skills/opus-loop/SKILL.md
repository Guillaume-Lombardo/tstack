---
name: opus-loop
description: Use when the user says "opus loop" or "opus-loop" (optionally "opus-loop N"), to review a change in a loop with Claude Opus instead of GPT Astra.
---

# opus-loop

Same workflow as `sol-loop`, with Claude Opus as the reviewer instead of GPT
Astra. Load the `sol-loop` skill (Skill tool in Claude Code, otherwise read
`~/.claude/skills/sol-loop/SKILL.md` or `~/.codex/skills/sol-loop/SKILL.md`)
and follow it entirely: budget, scope, briefs, ledger, security review, design
alert, loop checkpoint, stop and ship. Only the differences below apply.
Wherever `sol-loop` says Astra, read Opus;
where it says to run `sol-loop` (for example on part B after a split), run
`opus-loop`.

## Reviewer

- In T3, call `orchestrator_capabilities` and take the newest `claude-opus-*`
  (5.5 or later) of the `claudeAgent` instance, unless the user named a
  version. Do not hardcode an ID. Never substitute Sonnet, Haiku, or another
  provider: if no Opus is listed, report the blocker.
- Always pass the effort explicitly, every round:
  `target.options: {"effort":"high"}`, or `{"effort":"xhigh"}` for a
  sensitive change.
- `delegate_task` every round, `role: "review"`, `mode: "async"`, a new
  `clientRequestId` per round. Outside T3, in Claude Code: a native Opus
  subagent (Agent tool, `model: "opus"`, explicit `effort`), keeping its ID
  for the next rounds. In any other harness outside T3: report the blocker.
- The reviewer is a fresh child with no history: never review your own change
  in your own context, even if you are Opus yourself.

## Security review (sensitive changes)

Keep the separate Claude security pass of `sol-loop`: a second Opus child
with the threat-model brief, findings prefixed `X`. It is not the reviewer of
the round; do not merge the two briefs.

## Budget and naming

- `opus-loop` has no round limit; `opus-loop N` allows at most N Opus rounds on
  the same PR, MR, or ticket. Count Opus rounds separately from `sol-loop` and
  `neon-loop` rounds, and record the reviewer in the ledger.
- Opus review rounds come from the shared Claude quota: check `agents-usage`
  before a long loop. If Claude is `red`, stop and report the quota blocker
  with its reset time; never downgrade the reviewer to Sonnet or Haiku.
- PR/MR line after agreement:
  `Reviewed with opus-loop: <N> rounds with <model>. Opus verdict: approved`.
  The rule for instructions that forbid naming models still applies.
