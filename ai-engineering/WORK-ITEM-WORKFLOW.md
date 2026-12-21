# Shared Work Item Workflow

## 1. Purpose and authority model

This document describes the reusable lifecycle for AI-assisted engineering work. Project adapters supply local terminology, specification locations, ID rules, tracking tools, branch conventions, approval gates, and closeout procedures.

The human Owner controls the desired outcome and all decisions requiring approval. The AI may analyze, draft, recommend, implement, and verify only within the mode and authorization that the Owner has given and that local governance permits.

Keep these activities distinct:

| Activity | Meaning |
|---|---|
| Analysis / advice | Inspect, explain, and recommend; do not alter project records or files |
| Drafting | Prepare a proposed Work Item or change for review; it is not yet accepted or published |
| Acceptance | Owner decides whether the proposal's outcome and scope are approved for tracking |
| ID allocation | Project-specific administrative step governed by local policy; never invent or reserve identifiers |
| Publication | Create canonical specifications or tracking records only when the relevant artifacts are authorized |
| Implementation | Modify source/documentation only when the implementation request and local workflow authorize it |
| Review | Independently assess the proposal or implementation; review is not implementation |
| Merge / release / deployment | Separate delivery operations requiring the permissions and approvals defined by project governance |
| Closeout | Reconcile evidence and update the authoritative delivery records only under the local closeout authorization |

Authorization for one activity does not imply permission for the next.

## 2. Work Item discovery and drafting

When asked to shape new work:

1. Understand the desired outcome, users, constraints, existing behavior, and reason for the change.
2. Inspect the current project context and relevant source of truth. Search for existing Work Items and related work before proposing a duplicate.
3. Identify the smallest coherent outcome. Determine which parts belong in scope and which are explicit non-goals.
4. Establish dependencies, constraints, assumptions, impacted systems, and ownership.
5. Define functional and non-functional requirements, measurable acceptance criteria, and required verification evidence.
6. Separate facts established by evidence from assumptions, proposals, Owner-reported statements, and unknowns.
7. Prepare a draft using the project's approved Work Item type, template, and terminology. Do not invent project-specific types, IDs, filename patterns, priorities, statuses, labels, or tracking conventions.
8. Stop for the Owner's review where acceptance or further authorization is required.

A useful Work Item specification normally identifies:
- Purpose and expected outcome.
- Scope, affected repositories/components, and ownership.
- Relevant architecture decisions and invariants.
- Current findings that must be revalidated before implementation.
- Required work and sequencing.
- Acceptance criteria with observable evidence.
- Explicit non-goals.
- Dependencies and constraints.
- Project-specific execution, validation, and authorization rules.

Use the lightest appropriate record. Small contained work may be fully represented by a project-local issue; cross-repository, multi-step, architecture-significant, or long-lived work may require a canonical specification plus lightweight tracking records. Follow the local project governance.

## 3. Acceptance, identifiers, and publication

- Keep a candidate as a draft until the Owner accepts its outcome and bounded scope for tracking.
- Allocate a formal identifier only through the project's established procedure and after acceptance. Never infer an identifier from a GitHub Issue number or guess the next sequence.
- Verify duplicates across the scope required by local governance before publication.
- Do not create canonical Markdown, Issues, project-board items, labels, milestones, or other records unless the specific publication actions are authorized.
- Keep canonical specifications authoritative for detailed scope when the project uses them. Tracking systems should link to the specification rather than duplicating its full content.
- Use existing templates and repository paths. Do not invent a taxonomy or additional governance for a project that has not established one.
- Verify every published artifact and every tracking-system mutation after writing it.

## 4. Implementation and task execution

The shared command forms select the same work modes in every project: `gpt1 do <ID>` and its exact alias `gpt do <ID>` assign GPT1 to initial implementation; `gpt1 fix <ID>` assigns GPT1 to correction/continuation of the existing delivery on its current branch/PR; and `gpt2 review <ID>` assigns GPT2 to independent, read-only review. These shared meanings do not grant project-specific permissions. The owning adapter supplies the canonical Work Item store, authorization, branch/PR continuation rules, and delivery procedures. If a required local correction or continuation procedure is not established, GPT1 must report the gap and stop the dependent write action rather than inventing a process or borrowing another project's rules.

When the Owner requests implementation of a registered Work Item:

1. Read this framework's [Agent Model](./AGENT-MODEL.md) and [Shared Guardrails](./SHARED-GUARDRAILS.md).
2. Identify the project from the invoked project adapter/repository. Resolve the supplied Work Item identifier only within that project's canonical task store as defined by the adapter. Do not infer a filename from the identifier. If no unique canonical specification is found, report the missing or ambiguous result.
3. Read the full canonical specification, relevant local governance, repository-specific instructions, and applicable architecture/standards.
4. Revalidate each affected repository's current base branch, existing work branches, pull requests, and current source. Do not rely on previous task state or old chat evidence.
5. Confirm whether any separate approval gate blocks a particular action. Continue only work that is authorized and not dependent on an unresolved gate.
6. Create or continue the exact branch strategy required by the Work Item and local governance. Do not overwrite unrelated work or rewrite history without explicit permission.
7. Implement the smallest complete change. Reuse existing code, tests, services, configuration, and documentation. Do not introduce unrelated refactoring or architecture changes.
8. Add/update tests and documentation required by the acceptance criteria.
9. Inspect the final diff and run the relevant format, analyzer, build, test, and validation workflows that are available for the affected repository.
10. Commit and push only when authorized by the local workflow. Use the project's commit-message convention; keep commits focused and traceable.
11. Create one pull request per affected repository that actually contains changes only when the Owner explicitly authorizes PR creation and the applicable project governance and Work Item approval gates permit it. PR creation is a remote publication/write operation; implementation or push authorization alone does not automatically authorize PR creation. Do not create empty PRs. Link the canonical tracking record without automatically closing it.
12. Record exact changed paths, commits, PRs, test commands/results, CI evidence, runtime validation, limitations, and unverified checks.

The four shared command forms and their role/work-mode semantics are defined canonically in the [Agent Model](./AGENT-MODEL.md) and must be recognized by every project adapter. Each adapter and its local governance define Work Item resolution, branch naming, commit format, target base branch, approval gates, correction/continuation mechanics, and project-specific permissions. Shared command semantics do not establish project-specific permission by themselves.

## 5. Independent review

A review must be conducted in an independent conversation or context when the workflow requires independent review. The reviewer should receive the canonical specification, repository/branch/commit/PR references, relevant diffs, test/build/CI output, and implementation handoff.

Review the work against:
- Accepted scope, requirements, and every acceptance criterion.
- Explicit non-goals and the no-unrelated-change constraint.
- Architecture decisions, local conventions, security/privacy requirements, and operational concerns.
- Correctness, edge cases, failure paths, data consistency, API/DB/event contracts, and regression risks where relevant.
- Test quality and evidence provenance.
- Documentation accuracy and completeness.
- Branch/commit/PR and authorization compliance.

Classify findings proportionately:
- **Blocker:** prevents safe delivery or violates a required acceptance/authorization condition.
- **Defect:** confirmed in-scope correctness or reliability problem.
- **Gap:** required evidence, acceptance criterion, test, or documentation is missing.
- **Observation:** non-blocking concern or improvement suggestion.

A reviewer reports findings and recommendations; it does not implement fixes or publish a GitHub review unless explicitly authorized. The implementing agent addresses only confirmed, assigned, in-scope findings. Re-review affected changes and update evidence after corrections.

## 6. Verification and acceptance

- Map each acceptance criterion to the command, test, inspection, or runtime evidence that proves it.
- Distinguish executed checks from proposed checks, CI results from local results, and Owner-reported results from independently reproduced results.
- A successful build does not replace tests, a successful formatter does not prove compilation, and CI does not prove runtime readiness.
- If a required environment/tool is unavailable, mark the criterion unverified and explain the exact limitation.
- Do not claim Done because implementation code was pushed, a PR was opened, CI passed, or a review finished.
- Final acceptance belongs to the Owner under local governance.

## 7. Documentation and focused script workflows

For documentation-only changes:
- Preserve existing document version identifiers unless the Owner explicitly authorizes a version change.
- Preserve canonical paths outside the approved scope.
- Update only references affected by an approved move/rename and verify each target exists.
- Avoid duplicate full copies of shared prompts or standards. Use a single canonical shared source and concise local adapters.
- Keep project-specific and private content in its owning project.

For a specifically requested one-file Node.js repair workflow, use the canonical standalone [MJS-FIX-WORKFLOW.md](./prompts/MJS-FIX-WORKFLOW.md). Do not duplicate that procedure here.

## 8. Handoff and closeout

A delivery handoff should include:
- Work Item identifier/title and canonical specification link.
- Summary of completed scope and changed files.
- Per-repository branches, base references, commits, and PR links.
- Exact test/build/format/analyzer/CI commands and verified results.
- Runtime validation and evidence provenance where applicable.
- Review findings, resolutions, and outstanding limitations.
- Acceptance criteria still unverified or blocked.
- Decisions or next actions required from the Owner.

Closeout must follow local policy. A PR merge does not automatically prove acceptance or authorize issue/project closure, release, or deployment. Leave any unapproved action untouched and report its status clearly.