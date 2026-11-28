---
id: CR-031
title: Each role on its model
status: implemented
requested_by: owner
requested_on: 2026-11-28
decided_on: 2026-11-28
requirements: []
features: []
stages: []
---

# CR-031 Each role on its model

## Request

Decisions are made on Claude Fable 5.2 at high effort, as the architect and business analyst of the
application; development, QA and all other development work run on Claude Opus 5.5 at high effort.
The same split holds in Codex: GPT-6.2-Astra at high reasoning effort for decisions, GPT-6.2-Sol at
high reasoning effort for coding and QA. Update the lifecycle and the skills to match.

## Why

- **Decisions and plans are the most expensive place to be wrong.** A data model that is right for
  its own spec and wrong for the next feature is found by no test. `feature-new` already asked for
  its design check to be done "on the strongest model available", but nothing named that model,
  nothing applied it, and nothing checked it: a lead session on any model went ahead.
- **Building and testing are high-volume work** and are well served by the build model. The
  developer and QA agent files named `model: opus` and left the effort to the session, so the effort
  the owner chose was not applied either.
- **Two tools, one assignment.** The split was written only for Claude Code (`docs/operations/git-delivery.md`,
  "Models by role"); Codex agents ran on whatever the session used.

## Impact

| Area | Effect |
| --- | --- |
| Requirements | None |
| Features and stages | None reopened. Applies from the next session started in the repository |
| Lifecycle (`salon-sdlc`) | Each role runs on the model `docs/operations/agent-models.md` assigns it; the lead never hands a decision to a build-model agent; a lead session on another model says so before a decision-making command |
| Agents and configuration | `.claude/settings.json` and `.codex/config.toml` set the lead session's model; the developer and QA agent files in both tools set the build model and its effort |
| Tooling | `qa/scripts/sdlc validate` fails when a configuration file disagrees with the document |
| Test cases and automation | None |
| Data, API and released apps | None |
| Size and delay | Small: one document, skill and agent edits, one validator check. Delays nothing |

## Recommendation

Approve. It names the model the lifecycle already asked for, applies it by configuration rather
than memory, and checks the configuration so that the document and the files cannot drift apart.

## Decision

Approved by the owner on 2026-11-28 in the request itself. Decision 128.
