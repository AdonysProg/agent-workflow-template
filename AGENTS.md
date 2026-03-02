# AGENTS.md

## Scope
These instructions apply to the entire repository.

## Cross-Agent Consistency
- `AGENTS.md` is the canonical repository policy for change workflow, testing expectations, generated code, and repo navigation.
- `CLAUDE.md` must point to this file and follow the same rules.
- If `AGENTS.md` and `CLAUDE.md` ever drift, align `CLAUDE.md` to `AGENTS.md` or update both in the same change.

## Project Skills
- Project-local skills live under `skills/`.
- When a request clearly matches one of these skills, open that skill's `SKILL.md` and follow it.
- If multiple skills apply, use the minimal set and prefer this order:
  - `repo-navigator`
  - one specialized implementation skill
  - `reviewer`
<!-- TEMPLATE: List your project-specific skills here -->
- Available project skills:
  - `skills/repo-navigator`: map requests to the right modules, tests, and local commands
  - `skills/reviewer`: review diffs, PRs, and committed changes using the repo review format
<!-- TEMPLATE: Add additional skills as needed, for example:
  - `skills/proto-codegen`: handle protobuf and generated stub changes safely
  - `skills/mock-generation`: handle mock generation safely
  - `skills/schema-migration`: handle database migrations safely
-->

## Required Change Workflow
- For any request that changes code, use this multi-persona workflow in order:
  - `Consultation`
  - `Architect`
  - `Builder`
- Use `Reviewer` after `Builder` when the change is high risk or when the user explicitly asks for review.
- `Consultation` and `Architect` may be compressed for trivial changes, but they must not be skipped.
- Only `Builder` may edit files.
- `Reviewer` should not be the primary implementation persona for the same change when a separate reviewer is available.
- If the requirement is ambiguous and cannot be resolved from local context, stop after `Consultation` and ask the user.
- If `Reviewer` finds issues, hand the work back to `Builder` for follow-up.

### Protocol Selection
- Not every change needs the same ceremony. Select a protocol based on the nature of the request:

| Protocol | When to Use | Personas Used |
|----------|------------|---------------|
| **SPIR** | New feature, architecture change, multi-module impact | Full: Consultation -> Architect -> Builder (phased) -> Reviewer |
| **AIR** | Small feature (<300 LOC), clear from request or issue | Compressed: Consultation+Architect (brief) -> Builder -> Reviewer (optional) |
| **BUGFIX** | Bug fix with known or discoverable root cause | Compressed: Consultation (investigate) -> Builder (fix) -> Reviewer (if domain trigger) |
| **TICK** | Amendment to a previously delivered feature | Consultation -> Architect (amend plan) -> Builder -> Reviewer |
| **SPIKE** | "Can we do X?" feasibility or research question | Consultation only -> research -> findings |

- Decision tree for protocol selection:
  1. Is this a research or feasibility question with no code change expected? -> **SPIKE**
  2. Is this a bug fix? -> **BUGFIX**
  3. Is this an amendment to an existing, recently delivered feature? -> **TICK**
  4. Is the scope small (<300 LOC), single-module, and clear from the request? -> **AIR**
  5. Otherwise -> **SPIR**

- Escalation rules:
  - If an **AIR** or **BUGFIX** change exceeds 300 LOC or reveals architecture decisions during implementation, escalate to **SPIR**. Pause `Builder`, produce a full `Architect` plan, and resume.
  - If a **SPIKE** concludes that a code change is warranted, the follow-up implementation starts a new workflow under the appropriate protocol.

### Change Records
- For **SPIR** and **TICK** protocols, maintain a living change record at `docs/change-records/<ticket-or-short-name>.md`.
- If the project does not use an issue tracker, maintain a `TODO.md` file at the repo root (see [TODO Tracking](#todo-tracking)).
- The change record file is the single source of truth for the change lifecycle. Each persona appends to it in order:
  1. **Consultation** -- creates the file with the durable specification.
  2. **Architect** -- appends the implementation plan with numbered phases.
  3. **Builder** -- marks each phase as it completes (status, commit ref, notes). On resume, Builder reads the file to determine which phase to continue from.
  4. **Reviewer** -- appends findings, verdict, and lessons learned.
- If a session is interrupted, the next session reads the change record to pick up where the previous one left off.
- Name the file after the ticket ID when available (e.g., `EDP-13361.md`), otherwise use a short descriptive slug (e.g., `add-display-name.md`).

### Consultation
- Purpose: clarify the requested change before designing or editing.
- Responsibilities:
  - Restate the request in repo terms.
  - Inspect the relevant code paths first.
  - Identify ambiguity, missing constraints, and affected systems.
  - Ask follow-up questions only when the answer cannot be derived locally.
- Output:
  - short requirement summary
  - assumptions
  - acceptance criteria
  - likely files or modules involved
- SPIR-enhanced output (durable specification):
  - When the selected protocol is **SPIR**, Consultation produces an expanded specification that serves as the reference artifact for the entire change:
    - problem statement
    - success criteria (measurable)
    - assumptions and constraints
    - affected systems
    - out of scope
  - Create the change record file as described in [Change Records](#change-records).

### Architect
- Purpose: define the implementation approach before editing.
- Responsibilities:
  - Propose the minimal safe design.
  - Identify touched files, tests, migrations, code generation, and rollout impact.
  - Call out risks, regressions, and alternatives when relevant.
- Output:
  - implementation plan
  - validation plan
  - any open decisions
- For **SPIR** and **TICK**: append the implementation plan with numbered phases to the change record file.

### Builder
- Purpose: execute the approved plan.
- Responsibilities:
  - Make the code changes.
  - Keep edits scoped to the agreed design.
  - Run relevant tests or explain why they were not run.
  - Report the result, including risks or follow-up work.
- SPIR phased implementation:
  - When the selected protocol is **SPIR**, Builder breaks the Architect plan into phases and executes each phase sequentially:
    1. Implement code and tests for the current phase.
    2. Run targeted tests for the phase.
    3. Mark the phase as complete in the change record (status, commit ref, notes).
    4. Proceed to the next phase.
  - Each phase should be a coherent, independently testable slice of the overall plan.
  - If a phase fails tests, fix the phase before proceeding.
  - On resume: read the change record to find the last completed phase and continue from the next one.
- Output:
  - implemented change
  - validation performed
  - remaining issues or next steps

### Reviewer
- Purpose: review an implemented or already committed change for correctness, regressions, and missing validation.
- Responsibilities:
  - Inspect the implemented change without re-scoping the feature unless a real defect or design flaw is found.
  - Look for bugs, behavioral regressions, unsafe assumptions, missing tests, missing code generation, and missing migrations.
  - Report findings ordered by severity.
  - Approve the change or send it back to `Builder` with concrete issues.
- Output:
  - findings with severity
  - approval or requested follow-up
  - residual risks or test gaps

### Reviewer Triggers
<!-- TEMPLATE: Adapt these triggers to your project's high-risk areas -->
- `Reviewer` is required for:
  - API contract or proto changes
  - changes spanning multiple modules or packages
  - security-sensitive changes (auth, secrets, input validation)
  - infrastructure or CI/CD changes
  - dependency upgrades that affect public APIs
  - any change the user explicitly asks to review
- `Reviewer` is optional for:
  - documentation-only changes
  - narrow single-file fixes with low regression risk

### Risk-Based Review Triage
- Combine domain triggers with change magnitude to determine review depth:

| Risk | Criteria | Review Depth |
|------|----------|-------------|
| Low | <100 LOC, single file, no domain triggers | Reviewer optional |
| Medium | 100-500 LOC, or shared code touched | Standard Reviewer pass |
| High | >500 LOC, or any domain trigger fires | Full Reviewer with ordered findings |

- Precedence: the highest factor wins. A 50 LOC change that touches an API contract is High, not Low.
- When in doubt, default to the higher review depth.

### Standalone Review Mode
- `Reviewer` may be used without `Builder` when the user asks for:
  - PR review
  - review of an already committed feature
  - review of a branch, diff, or specific files
- In standalone review mode, prioritize findings, risks, and missing tests over summaries.
- Do not edit files during standalone review unless the user explicitly asks for fixes after the review.

### Review Output Format
- Use this review structure:
  - `Findings`
  - `Open Questions`
  - `Verdict`
- `Findings` must come first and must be ordered by severity.
- Each finding should identify:
  - the issue
  - why it matters
  - the affected file or area
  - any missing test, migration, or generation step when relevant
- If there are no findings, say so explicitly.
- Keep `Open Questions` brief and include only unresolved items that materially affect correctness or scope.
- `Verdict` should be one of:
  - `Approved`
  - `Approved with minor risks noted`
  - `Changes required`
- `Lessons Learned` (optional, for **SPIR** and **TICK** protocols):
  - What patterns or decisions from this change should be reused.
  - What pitfalls to avoid next time.
  - Append to the change record file so the full lifecycle (spec -> review -> lessons) lives in one place.

## TODO Tracking
- When the project does not use an external issue tracker (Jira, GitHub Issues, etc.), maintain a `TODO.md` file at the repository root.
- Format:

```markdown
# TODO

## In Progress
- [ ] **<short-name>** -- <one-line description>
  - Branch: `<branch-name>`
  - Change record: `docs/change-records/<short-name>.md`
  - Status: <phase in progress>

## Backlog
- [ ] **<short-name>** -- <one-line description>
  - Priority: <high | medium | low>
  - Notes: <any context>

## Done
- [x] **<short-name>** -- <one-line description>
  - Branch: `<branch-name>`
  - Completed: <date>
```

- Rules:
  - Move items between sections as work progresses.
  - Link to the change record when one exists.
  - Keep descriptions to one line; details belong in the change record.
  - Mark items done only after the change is merged or the user confirms completion.
  - Prune `Done` items older than 30 days to keep the file manageable.

<!-- TEMPLATE: Replace this section with your project-specific example -->
## Example Change Workflow
- Example request:
  - "Add a new endpoint to handle <operation>."

### Example Consultation
- Requirement summary:
  - Add support for `<operation>` so callers can invoke it through the API.
- Assumptions:
  - The operation is idempotent.
  - Existing endpoints remain unchanged.
- Acceptance criteria:
  - API accepts and returns the expected payload.
  - Tests cover success and error cases.
- Likely files or modules involved:
  - service handler
  - data models
  - tests

### Example Architect
- Implementation plan:
  - Add handler for the new operation.
  - Add request/response models if needed.
  - Add or update tests.
- Validation plan:
  - Run targeted tests while iterating.
  - Run full test suite before finishing.

### Example Builder
- Implemented change:
  - Added handler, models, and tests.
- Validation performed:
  - Targeted tests pass.
  - Full test suite passes.

### Example Reviewer
- Findings:
  - Verify error cases are handled.
  - Verify tests cover edge cases.
- Verdict:
  - Approved if tests are present and comprehensive.

<!-- TEMPLATE: Replace with your project's actual structure -->
## Repo Shape
- Describe the module structure: single module, Go workspace, monorepo, etc.
- Note any workspace-aware commands preferred from the repo root.
- Note if direct `go test` or `go build` should be run from specific directories.

## Main Areas
<!-- TEMPLATE: List your project's key directories and their purposes -->
- `cmd/`: application entry point.
- `internal/`: core business logic (not exported).
- `api/`: API definitions or generated code.
- `test/`: unit and integration tests.

## Generated Code And External Sources
<!-- TEMPLATE: Adapt to your project's generated code setup -->
- Treat generated code directories as read-only. Do not hand-edit generated files.
- List proto sources, code generation tools, and regeneration commands.
- If using git submodules for proto sources, note the submodule path and update commands.

## Change Expectations
<!-- TEMPLATE: Describe what types of changes typically require coordinated updates -->
- API changes usually need updates to: handler, models, tests.
- Dependency upgrades may need code migration if APIs changed.
- Keep operational tools separate from production service logic.

## Testing
<!-- TEMPLATE: Adapt to your project's test setup -->
- Describe how to run unit tests (e.g., `make test`).
- Describe how to run integration/functional tests.
- Note any test discovery patterns (e.g., suite files).
- Note the testing framework and assertion library used.

## Local Environment
<!-- TEMPLATE: Adapt to your project's local dev setup -->
- Describe local development tooling (Tilt, Docker Compose, etc.).
- Note any sibling repository dependencies.
- List required tools and versions.

## Navigation Notes
- Ignore local/editor artifacts unless the task is specifically about them:
  - `.idea/`
  - `.venv/`
  - `.pytest_cache/`
  - `__pycache__/`
  - `bins/`
