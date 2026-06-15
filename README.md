# codex-reviewer

A [Claude Code](https://claude.com/claude-code) skill that hands your freshly drafted
implementation plan to a **panel of Codex (GPT-5.5) reviewers** — three independent,
lens-specialized critics run as parallel subagents — then auto-revises and re-checks in a
short loop until the plan holds up.

The point: a single model rationalizes past its own blind spots, and a single reviewer
looks at the plan from one angle. A panel from a *different* model family, each skeptic
focused on a different failure mode, doesn't share them. This skill gives your Claude
planning a genuine, multi-angle outside opinion before you execute.

## How it works

1. You draft a plan (plan mode, a planning skill, or ad-hoc).
2. The skill fans out **three reviewer subagents in parallel**, each running the Codex
   CLI (`codex exec`) as a **separate process** under **your own Codex/ChatGPT
   subscription** (it spends Codex credits, not Claude credits). Each subagent reviews
   through one lens: **L1 assumptions & goal · L2 completeness · L3 risk & reversibility**.
3. Each lens returns a critique ending in `VERDICT: SOLID` or `VERDICT: NEEDS_WORK` plus
   its top fixes. The skill merges them — **combined verdict is SOLID only if all three
   lenses agree**, otherwise NEEDS_WORK.
4. Claude revises the plan from the merged feedback and re-submits the panel — up to
   **3 rounds**, then stops and shows you the hardened plan, a changelog of what changed,
   and the verdict.

There is **one behaviour — a subagent-driven panel** — no modes or flags. The result
always leads with a `Reviewed by Codex (gpt-5.5, OpenAI) across 3 lenses · revised by
Opus` attribution line and the per-lens verdicts, so it's unmistakable that GPT‑5.5 — not
Claude — did the critiquing. The reviewer subagents keep each codex transcript isolated in
their own context and return only the distilled findings, so the panel hardens your plan
without polluting your main session.

It's bounded (max 3 rounds, with failure handling and strict verdict parsing) so it
never loops forever, and it runs Codex in a **read-only sandbox** and treats the plan as
untrusted data, so a prompt-injected plan can't make the reviewer touch your filesystem.

## Requirements

- [Claude Code](https://claude.com/claude-code)
- [Codex CLI](https://github.com/openai/codex) (`npm i -g @openai/codex`, or `brew install codex` on macOS), logged in via `codex login`.

### A note on the model

The skill pins `-m gpt-5.5`. If you authenticate Codex with a **ChatGPT account**
(subscription login, the common case), the `-codex` model variants
(`gpt-5.5-codex`, `gpt-5-codex`, …) are rejected — those are API-key-only. Plain
`gpt-5.5` is the supported GPT-5.5 model. If you use an OpenAI **API key** instead,
swap the `-m` value in `SKILL.md` for whichever model your account allows.

## Install

Copy the skill into your Claude Code skills directory:

```bash
git clone https://github.com/hasuwini77/codex-reviewer-skill.git
cp -r codex-reviewer-skill/codex-reviewer ~/.claude/skills/
```

Then in any Claude Code session, type `/codex-reviewer`, or ask "codex review this plan".

### Optional: auto-fire after every plan

Add one line to your `~/.claude/CLAUDE.md` so it triggers automatically:

> After producing any implementation plan and before executing it, invoke
> `/codex-reviewer` — Codex gives an independent cross-model critique and the plan
> auto-revises until solid. Skip only if I say skip or the task is a trivial single step.

## License

MIT — see [LICENSE](LICENSE).
