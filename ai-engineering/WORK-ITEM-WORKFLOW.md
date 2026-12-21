# Shared Work Item Workflow

## 1. Purpose and boundary

This document defines a reusable Work Item lifecycle. Each adopting project remains authoritative for identifiers, canonical storage, taxonomy, publication, tracking, authorization, repository/branch/commit/PR operations, and closeout.

The workflow is not a mandate to create an artifact at every stage. Use the lightest process that satisfies the owning project's rules and the Work Item's risk.

## 2. Understand and discover

1. Identify the outcome the Owner wants and the requested mode: advice, discovery, drafting, review, publication, implementation, or correction.
2. Read the owning project's Handoff and the minimum applicable project context.
3. For existing work, resolve the Work Item only through the owning project's canonical location and read its complete current specification.
4. Inspect related decisions, dependencies, current implementation, tests, and repository guidance as relevant.
5. Distinguish verified facts, documented statements, Owner-reported information, assumptions, and unknowns.

Do not infer an identifier, specification, repository, permission, or acceptance criterion.

## 2.1 Session context reuse and revalidation

- GPT1 and GPT2 operate in separate conversations. Never assume they share context, findings, actions, or decisions.
- Within one active conversation, retain a lightweight manifest of stable governance sources (path, ref/branch, version, and blob SHA when available).
- Reuse a loaded governance document only while its current version is known to be unchanged. Reload only a source that changed or whose current version can no longer be established.
- Always read the exact canonical specification for a new Work Item. A continuation may reuse the same specification only while its version remains unchanged.
- Context reuse never applies to another Work Item's scope, code findings, branch/commit/PR state, CI results, or validation evidence.
- Revalidate current repository branch heads, Task branches, PRs, and remote changes for every implementation, correction, or review command.

## 2.2 Stop conditions and conflict handling

Stop the affected operation and report evidence when:
- The canonical Work Item cannot be found or does not match the supplied ID.
- A repository/ownership matrix is required by the Work Item or the owning project's rules, but is missing or insufficient to identify where the work belongs; or repository ownership remains unresolved after consulting the project's authoritative ownership documentation.
- A required repository or specified base branch cannot be accessed or does not exist.
- An existing Task branch has ambiguous ownership/base or contains unrelated work.
- Scope, acceptance criteria, execution rules, or an accepted architecture decision materially conflict.
- The Work Item changed materially after implementation began and the existing branch/PR may no longer match its approved scope.
- A specific separate Owner Approval Gate documented by the Work Item or a higher-level Owner decision remains unsatisfied.

Stop only the dependent operation. Continue independent, clearly authorized discovery, implementation, documentation, or validation where possible. Do not infer a gate from a Draft label or stale tracking metadata unless the owning project explicitly makes it a gate. Do not silently substitute repositories/branches, invent missing requirements, or choose between conflicting authoritative sources.

## 3. Shape and specify the Work Item

1. Choose the Work Item type that best describes the outcome using the owning project's taxonomy. Do not create extra hierarchy levels merely to fill a structure.
2. Define the primary outcome, intended users/systems, expected behavior, constraints, bounded scope, explicit non-goals, dependencies, and measurable acceptance criteria.
3. Establish ownership and affected repositories from authoritative project documentation and the actual outcome. Identify a parent only for a genuine parent-child relationship; record related, blocking, and dependency relationships separately.
4. Inspect likely affected repositories before making implementation claims:
   - Verify each repository and its current default/target branch.
   - Read repository-local instructions and inspect current branch heads.
   - Locate relevant source files, APIs, configuration, tests, and documentation.
   - Trace request/data/event flows when needed and verify whether a capability exists before describing it as missing.
   - Record exact paths and branch names; mark inaccessible or stale findings unverified.
5. Select the lightest canonical artifact supported by project governance. Use a dedicated Markdown specification for cross-repository, multi-step, architecturally significant, long-lived, dependency-heavy, or evidence-intensive work. A small contained item may be adequately tracked in the project's Issue if its rules allow it.
6. Keep one canonical specification when Markdown is required. Do not duplicate it in Issues or Project fields; tracking surfaces should link to the canonical source rather than copy it.
7. Keep a proposal unnumbered and unpublished until the owning project's formal acceptance/registration rules permit those steps. Formal acceptance, identifier allocation, canonical document publication, tracking-record creation, and implementation authorization are distinct permissions.
8. Draft with precise, actionable language. Include the sections appropriate to the Work Item type: purpose, scope, ownership/repository matrix, current evidence, invariants, required work, acceptance criteria, non-goals, dependencies, and validation expectations.
9. Review the draft for duplicate intent, correct ownership, meaningful relationships, bounded scope, complete acceptance criteria, and current source evidence. Separate verified facts from assumptions and unknowns.
10. Have the Project Owner make the final scope/acceptance and publication decisions required by the owning project's governance. A peer review or roadmap discussion is not Owner approval.

Do not create a Markdown file solely to duplicate an Issue. Do not invent a project taxonomy, identifier, status/priority model, template, approval sequence, or publication process.

## 4. Implementation — GPT1

When assigned `gpt1 do <ID>` or its alias `gpt do <ID>`:

1. Resolve the Work Item using the project adapter and verify its canonical specification.
2. Revalidate current repository state, relevant branches, existing work, and local instructions.
3. Determine the affected repositories from the specification; do not add repositories simply because they are referenced.
4. Follow the owning project's base-branch, Task-branch, commit, push, and PR conventions.
5. Make the smallest changes that fully satisfy the accepted scope. Preserve explicit invariants and non-goals.
6. Add or update focused tests/validation required by the specification.
7. Inspect actual test and CI results. Mark unavailable checks `Not run`; never report proposed commands as executed.
8. Complete focused validation before opening or updating the project's authorized PR(s).
9. Provide a concise evidence-based handoff with files, branch/commit/PR details, tests, not-run checks, and remaining work.

A direct implementation command is interpreted under the project's documented authorization model. A real, explicit Owner Approval Gate remains binding. Do not infer such a gate merely from a draft label or stale tracking metadata unless the project rules say so.

## 5. Correction — GPT1

When assigned `gpt1 fix <ID>`:

- Continue the existing Work Item delivery on its current branch and PR as defined by the project adapter.
- Address only confirmed, assigned, in-scope review findings or Owner-reported local build/test/smoke-test failures.
- Inspect the latest remote branch head before pushing. Preserve history and work from other contributors; do not force-push or rewrite commits unless explicitly authorized.
- Do not create a competing branch or PR for the same delivery.
- Treat Owner-reported outcomes as Owner-reported unless independently rerun.

If the project has not established a required continuation permission or procedure, stop only the dependent write action and report the gap; do not borrow another project's process.

## 6. Independent review — GPT2

When assigned `gpt2 review <ID>`:

1. Resolve the Work Item through the project adapter.
2. Discover all affected implementation branches and PRs rather than relying only on a supplied summary.
3. Verify the head/base branches, current head SHAs, changed files, full available diff, relevant source/tests/configuration, and CI evidence.
4. Evaluate each acceptance criterion, invariant, and non-goal independently.
5. Separate BLOCKER, DEFECT, and OPTIONAL findings. For actionable findings, give exact file/path and line evidence, impact, and expected correction.
6. Report the result for each affected repository and the overall review conclusion.

GPT2 is read-only by default. Publishing a GitHub review, inline comment, or review state is a separate write action and requires explicit permission under the project adapter.

## 7. Evidence and delivery handoff

Every handoff must distinguish:
- **Verified:** directly inspected or executed in the current session.
- **Owner-reported:** reported by the Owner but not independently rerun.
- **Documented:** stated by a canonical document but not verified against current source/runtime.
- **Assumption / unknown:** not confirmed.

For each affected repository, include:
- Exact repository, branch/base branch, commit SHAs, and PR references when they exist.
- Safe Owner commands to fetch/check out the Task branch and run the documented build/test/run workflows.
- The exact build/test/run commands derived from current repository instructions, project files, package scripts, or established CI workflows; do not invent commands.
- Prerequisites documented for local validation, actual GPT1-executed results, CI links, and checks marked `Not run`.
- Known limitations, remaining findings, and Owner decisions.

Checkout guidance must respect the Owner's current local state. Never tell the Owner to overwrite, reset, clean, or discard uncommitted local changes to switch branches. For a branch not present locally, provide a safe fetch/tracking-branch command; for an existing local branch, provide a safe switch/update sequence. When uncommitted changes may be affected, explain the risk and ask the Owner to preserve/commit/stash them before switching.

Treat Owner-reported results as **Owner-reported** unless independently rerun. Report actual changes, commits, PRs, tests, CI links, not-run checks, known limitations, and remaining Owner decisions. Do not call the Work Item Done merely because code was pushed, a PR was opened, CI passed, or GPT2 reviewed it.

## 8. Project-controlled closeout

The owning project defines its closeout process. Keep the Work Item tracking record open and do not merge, release, deploy, close, or mark a project item Done unless the Owner explicitly authorizes the operation and the required acceptance evidence is verified.