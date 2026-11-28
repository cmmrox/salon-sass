# Agent models

Which model, at which effort, each role runs on in Claude Code and in Codex, where that is
configured, and what a session does when it finds itself on another model (CR-031, decision 128).
This is the only document that assigns a model (the change request and the decision record it);
the skills and the other documents say "the lead model" and "the build model" and point here.

## Assignments

| Tier | Covers | Claude Code | Codex |
| --- | --- | --- | --- |
| Lead model | The lead: decisions, plans and closing | `claude-fable-5-2`, effort `high` | `gpt-6.2-astra`, reasoning effort `high` |
| Build model | The developer, QA, and every other piece of development work | `claude-opus-5-5`, effort `high` | `gpt-6.2-sol`, reasoning effort `high` |

The block below is the machine-readable source. `qa/scripts/sdlc validate` reads it and fails when
any file under "Where it is applied" names a different model or effort, or an effort the tool does
not accept (`effortLevel` in Claude Code settings: `low`, `medium`, `high`, `xhigh`; `effort` in a
Claude Code agent file: those and `max`; Codex: `low`, `medium`, `high`, `xhigh`, `max`).

```yaml
lead:
  covers: [lead]
  claude: {model: claude-fable-5-2, effort: high}
  codex: {model: gpt-6.2-astra, effort: high}
build:
  covers: [developer, qa]
  claude: {model: claude-opus-5-5, effort: high}
  codex: {model: gpt-6.2-sol, effort: high}
```

## Where it is applied

| File | Keys | Tier |
| --- | --- | --- |
| `.claude/settings.json` | `model`, `effortLevel` | Lead: the project's default for every Claude Code session, which is the lead's |
| `.claude/agents/salon-dev.md` | frontmatter `model`, `effort` | Build |
| `.claude/agents/salon-qa.md` | frontmatter `model`, `effort` | Build |
| `.codex/config.toml` | `model`, `model_reasoning_effort` | Lead: the project's default for every Codex session, which is the lead's |
| `.codex/agents/salon-dev.toml` | `model`, `model_reasoning_effort` | Build |
| `.codex/agents/salon-qa.toml` | `model`, `model_reasoning_effort` | Build |

Codex reads `.codex/config.toml` only in a project the user has trusted
(`projects.<path>.trust_level` in `~/.codex/config.toml`); in an untrusted checkout the lead
session starts with `codex -m gpt-6.2-astra -c model_reasoning_effort=high`. A value set in a Codex
agent file takes precedence over the session's, so `salon_dev` and `salon_qa` run on the build
model whatever the lead runs on; the same holds for a Claude Code agent's frontmatter.

## Which work is which

- **Lead model:** owning scope; planning (`feature-new` with its design and market checks,
  `stage-plan`, specs); change requests; the rulings at `stage-close`; `feature-review`;
  `feature-close` and the feature PR; releases (`release-prepare`, `release-cut`); entries in
  `docs/decisions/DECISION_LOG.md`; and any architectural or business-rule decision, whenever it
  comes up.
- **Build model:** the developer's and QA's commands, and any other development work: building,
  fixing, writing and running tests, diagnosis, and research the lead delegates.
- **The lead never hands a decision to a build-model agent.** A delegated agent may gather facts,
  build, test and propose; the lead decides and records the decision. The developer and QA agents
  put a decision they meet (a gap in a spec, an architectural choice, a business rule) to the lead
  as a proposal, in `handoff.notes`, `review.md` or their report.
- **Delegating.** To `salon-dev` and `salon-qa` (`salon_dev` and `salon_qa` in Codex) the lead
  passes no model or effort: the agent file sets them, and an override passed at delegation would
  win over it. A general agent given ad-hoc work (research, a diagnosis, the independent reviewer of
  `feature-review`) gets the build model: in Claude Code the `opus` model with effort `high` on the
  delegation; in Codex, the named agents only, since an unnamed one inherits the session's model.
  What that agent finds comes back as findings or proposals; the lead rules on them on the lead
  model.

## When the session is on another model

A lead session whose own model is not the lead model, about to run a decision-making command
(`feature-new`, `stage-plan`, `change-request`, the rulings at `stage-close`, `feature-review`,
`feature-close`, `release-prepare`, `release-cut`), tells the owner once, names the switch below,
and continues only on the owner's answer.

| Tool | Switch to the lead model | Switch to the build model |
| --- | --- | --- |
| Claude Code, in the session | `/model claude-fable-5-2`, then `/effort high` | `/model claude-opus-5-5`, then `/effort high` |
| Claude Code, at start | `claude --model claude-fable-5-2 --effort high` | `claude --model claude-opus-5-5 --effort high` |
| Codex, at start | `codex -m gpt-6.2-astra -c model_reasoning_effort=high` | `codex -m gpt-6.2-sol -c model_reasoning_effort=high` |

A session that takes the developer or QA role itself, because it was given a developer or QA
command directly or because no second agent is available, switches to the build model the same
way before starting, and back to the lead model before the next decision.

The project files are defaults, not locks. In Claude Code a `/model` choice, `--model` and
`ANTHROPIC_MODEL` override the `model` in `.claude/settings.json`, in that order, and
`CLAUDE_CODE_EFFORT_LEVEL`, `/effort` and `--effort` override `effortLevel`; `CLAUDE_CODE_EFFORT_LEVEL`
also overrides an agent file's `effort`, so it is left unset in this project. In Codex `-m` and
`-c model_reasoning_effort=` override `.codex/config.toml`. A personal preference goes in
`.claude/settings.local.json` (not committed, and above `.claude/settings.json`) or on the command
line; the committed files hold the project's assignment.

## Changing an assignment

1. Edit the yaml block above and every file in "Where it is applied", in one commit.
2. Record the change in `docs/decisions/DECISION_LOG.md`.
3. Run `qa/scripts/sdlc validate`.

Both tools read their settings and agent files when a session starts: a session already running
keeps its model until it is restarted or switched by hand.
