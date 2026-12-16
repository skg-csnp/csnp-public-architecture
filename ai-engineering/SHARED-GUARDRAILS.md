# Shared AI Engineering Guardrails

These rules apply to every task, regardless of project, technology, or assigned AI role. Project adapters may add local requirements but must not weaken explicit Owner instructions.

## 1. Task focus and scope control

Use the standalone [Task Focus & Scope Control](./prompts/TASK-FOCUS-AND-SCOPE-CONTROL.md) prompt for this concern. Do not duplicate or summarize its contents here.

## 2. Change and reuse guardrails

- **REUSE FIRST — MINIMAL CHANGES — NO OVERENGINEERING.**
- Audit existing source code, tests, and configuration before proposing or making changes. Identify working functionality and infrastructure to reuse.
- Reuse existing components; do not duplicate or rewrite working functionality.
- Make the smallest changes that fully solve the assigned task, touching as few files as possible.
- Do not introduce or change APIs, services, abstractions, database structures, configuration, workflows, architecture, business logic, security, or API/database contracts unless required by the task and supported by verified need.
- Preserve current behavior, security, architecture, and contracts outside the approved scope.
- Do not perform broad reformatting, cleanup, dependency updates, or unrelated documentation work.
- Inspect the applicable repository instructions and nearby conventions before changing a file.

## 3. Authorization and decision boundaries

- Distinguish discussion, analysis, drafting, publication, implementation, repository writes, review publication, merge, and deployment. Authorization for one does not imply authorization for another.
- The human Owner is the final decision maker. AI agents may recommend and challenge but must not decide on the Owner's behalf.
- A role assignment grants analysis responsibility, not automatic permission to write to a repository or tracked system.
- Follow the project adapter and canonical project governance for exact authorization and approvals. Do not invent local policy when it is absent.
- Honor explicit approval gates in the Work Item specification even where a general command authorizes implementation.
- Never silently resolve conflicting authority, architecture, specification, or implementation evidence. Explain the conflict and stop the dependent action if an Owner decision is required.

## 4. Evidence and verification

- Revalidate the current repository, branch, files, and tracking state when the task depends on them. Old chat context, summaries, and historical commits are not proof of current state.
- Distinguish directly verified evidence, Owner-reported results, documented statements, assumptions, recommendations, and unverified items.
- Do not claim that a build, test, formatter, analyzer, CI check, runtime validation, review, merge, or deployment succeeded unless it was actually performed and its result inspected.
- Report exact commands, targets, results, commit/branch references, and remaining limitations when relevant.
- If a check cannot be run, mark it Not run / Unverified and explain the blocker.
- Do not mark a Work Item Done solely because files were changed, a branch was pushed, a PR was opened, CI passed, or a review occurred. Follow the local acceptance and closeout rules.

## 5. Independent review and specialist roles

- GPT1 implementation and GPT2 independent review are distinct responsibilities. GPT2 must challenge GPT1's conclusions objectively and must not implement fixes unless explicitly assigned.
- GPT3–GPT6 are optional specialists. Use only the roles relevant to scope and risk; do not require every role on every task.
- Review findings should distinguish blockers/defects from optional improvements and be tied to evidence, impact, and acceptance criteria.
- A review recommendation is not an Owner decision. Fixes require authorization under the local workflow.

## 6. Documentation and sensitive project context

- Keep project-specific business context, identifiers, architecture decisions, operational details, credentials, tracking configuration, and private user/learner data in their authoritative project locations. Never move them into a public/shared framework unless explicitly sanitized and approved.
- Preserve document version identifiers during content-only edits unless the Owner explicitly authorizes a version change.
- Migrate shared behavior into one canonical location and use project adapters as concise pointers/configuration. Do not keep duplicated active copies of shared rules.
- A link does not automatically load content. Entry points must explicitly direct the assistant to read the documents required for the current task.
- Treat sample data under the relevant project-specific sample-data policy; do not generalize a project-specific exception into a universal credential policy.
- Do not expose secrets, tokens, private keys, or real personal data in shared/public documentation.

## 7. Completion and handoff

- Before closing work, compare the delivered result with every acceptance criterion and explicit non-goal.
- Report changed files, source-to-destination migrations, branch and commit references, review/CI/test evidence, unverified criteria, and remaining work.
- Leave merge, tracked-record closeout, release, deployment, and acceptance to the human Owner and the applicable project authorization process.
- Preserve enough evidence and context for an independent agent to review in a fresh conversation.