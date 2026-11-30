---
name: council
description: Multi-model review panel, one delegate per available frontier model. Use when the user says "council".
---

# Council

Convene a council: one delegate per frontier model you can reach, all working the user's request in parallel, usually a review or feedback. Adapted from [t3dotgg/tstack](https://github.com/t3dotgg/tstack/blob/main/skills/council/SKILL.md).

## 1. Prepare

Before an audit, address outstanding PR comments, fix known issues, and run relevant checks, so the council reviews the updated implementation. If the user wants to discard the implementation and explore new ideas, skip fixes to code being replaced.

## 2. Seat the council

The council size follows the frontier models available; it is never fixed.

1. If the user names council members, seat exactly those.
2. Otherwise, enumerate every model you can dispatch work to: the harness's subagent or model-selection options, its configured providers, and provider CLIs on `PATH` (for example `claude -p`, `codex exec`, `gemini -p`).
3. Seat one delegate per provider: that provider's latest flagship frontier model, its top general reasoning tier (for example Claude Opus, the top GPT model, Gemini Pro). Small, fast, or superseded tiers (Haiku, mini, Flash, older generations) stay off the council.
4. Run every seat at high reasoning effort, set through that seat's dispatch route: the subagent's effort or model option, or the CLI's flag or config key. When a route has no effort setting, or you cannot confirm the setting took effect, seat the model anyway and record it as default effort.

Report and ask the user how to proceed when a named member is unavailable or fewer than two providers are reachable. Seats go only to the models found; substitutes never take one.

Seating is done when you can list each seated model, its provider, how it is dispatched, its effort, and, for review or feedback, how it is held read-only (step 3).

## 3. Brief

Start every delegate in parallel with the same request and the relevant context.

For review or feedback, delegates work read-only, enforced by the dispatch route rather than by the brief alone: a read-only subagent type, or the CLI's sandbox or permission setting (for example `codex exec --sandbox read-only` or `claude -p --permission-mode plan`). When a route cannot enforce read-only, give that delegate its own copy of the checkout (a separate worktree or clone) so its edits cannot reach the shared one.

## 4. Triage while the council runs

Check each result against the code as it arrives and decide what to fix while the others run. Edit files only once every delegate reviewing the same checkout has returned. A delegate the user marks non-blocking never holds you up; a late result from it counts as feedback and its score goes unrecorded.

For a code review, ask each delegate for a score out of 10. One full review pass is one round; a fresh review after fixes starts a new round.

## 5. Iterate

Make the changes you agree with, then request a fresh round. Repeat until every delegate is satisfied.

Hold scope across rounds: the original request is the boundary. List suggestions beyond it as follow-ups in the report instead of implementing them.

## 6. Report

Summarize the useful findings, disagreements, and recommended next steps. Name any seat that ran at default effort.

If the work ends in a pull request, add the scores to the PR description (edit it; leave the comment thread alone) with one row per seated delegate and one column per round:

```markdown
## Council review

Rounds: 2

| Delegate | Round 1 | Round 2 |
| --- | --- | --- |
| Claude Opus | 7/10 | 9/10 |
| GPT | 8/10 | 10/10 |
| Gemini Pro | 7/10 | 9/10 |
```

A delegate that gave no score gets `no score`. Without a PR, put the same table in the final reply.
