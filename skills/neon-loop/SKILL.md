---
name: neon-loop
description: Use when the user says "neon loop" or "neon-loop" (optionally "neon-loop N"), to review a change in a loop with Gemini Neon instead of GPT Astra.
---

# neon-loop

Same workflow as `sol-loop`, with Gemini Neon (Antigravity) as the reviewer
instead of GPT Astra. Load the `sol-loop` skill (Skill tool in Claude Code,
otherwise read `~/.claude/skills/sol-loop/SKILL.md` or
`~/.codex/skills/sol-loop/SKILL.md`) and follow it entirely: budget, scope,
briefs, ledger, security review, design alert, loop checkpoint, stop and ship.
Only the differences below apply. Wherever `sol-loop` says Astra, read Neon;
where it says to run `sol-loop` (for example on part B after a split), run
`neon-loop`.

## Reviewer

- In T3, call `orchestrator_capabilities` and take the newest model of the
  `antigravity` instance whose ID ends with `-neon` (`gemini-*-neon`), unless
  the user named a version. Do not hardcode an ID. If none is listed, report
  the blocker. Never substitute another Gemini model or another provider.
- Always pass the effort explicitly, every round:
  `target.options: {"thought_level":"high"}`, or `{"thought_level":"xhigh"}`
  for a sensitive change.
- `delegate_task` every round, `role: "review"`, `mode: "async"`, a new
  `clientRequestId` per round. There is no native Neon subagent: outside T3,
  report the blocker.
- Neon reads images. For a visual change (UI, charts, screenshots), save the
  before/after screenshots under `.agent-tmp/` and put their absolute paths in
  the round 1 brief, asking Neon to open them (`delegate_task` takes text only).

## Budget and naming

- `neon-loop` has no round limit; `neon-loop N` allows at most N Neon rounds on
  the same PR, MR, or ticket. Count Neon rounds separately from `sol-loop` and
  `opus-loop` rounds, and record the reviewer in the ledger.
- PR/MR line after agreement:
  `Reviewed with neon-loop: <N> rounds with <model>. Neon verdict: approved`.
  The rule for instructions that forbid naming models still applies.
