# CLAUDE.md

## Scope
These instructions apply to the entire repository.

## Source Of Truth
- Follow `AGENTS.md` as the canonical repository policy.
- The required change workflow, repo conventions, testing expectations, generated-code rules, and local-environment guidance are defined in `AGENTS.md`.
- Do not apply a different workflow for Claude-specific work unless the user explicitly asks for it.

## Project Skills
- Project-local skills live under `skills/`.
- When a request clearly matches one of these skills, read the matching `SKILL.md` and follow it.
- Prefer the minimal applicable set and use them in the same order as `AGENTS.md`.
<!-- TEMPLATE: List your project-specific skills -->
- Available project skills:
  - `skills/repo-navigator`
  - `skills/reviewer`

## Required Alignment
- Use the same multi-persona change workflow defined in `AGENTS.md`:
  - `Consultation`
  - `Architect`
  - `Builder`
  - `Reviewer` when risk or the request requires it
- Keep behavior consistent for:
  - requirement clarification
  - implementation planning
  - file-edit boundaries
  - testing expectations
  - review findings and approval criteria

## Review Use Cases
- Use `Reviewer` for:
  - higher-risk implementation changes
  - PR reviews
  - review of already committed features
  - review of a branch, diff, or selected files
- In review mode, prioritize findings, regressions, and missing tests over summaries.

## Review Output Format
- Use the review format defined in `AGENTS.md`.
- Keep review responses aligned:
  - `Findings` first, ordered by severity
  - `Open Questions` only when materially relevant
  - `Verdict` as approval or required follow-up

## TODO Tracking
- If the project does not use Jira or another external tracker, maintain `TODO.md` at the repo root.
- See the TODO Tracking section in `AGENTS.md` for format and rules.

## Drift Rule
- If `CLAUDE.md` and `AGENTS.md` appear inconsistent, treat `AGENTS.md` as authoritative and update `CLAUDE.md` to match in the same change when appropriate.
