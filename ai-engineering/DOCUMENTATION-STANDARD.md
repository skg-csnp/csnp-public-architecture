# Shared Documentation and Learning Standard

## 1. Purpose and applicability

This standard describes reusable practices for engineering documentation, learning materials, and C#/.NET work. Project-specific documentation policies and the actual repository configuration remain authoritative for their respective scope.

Use only sections relevant to the assigned work. Before editing, inspect the applicable project guide, existing documents, adjacent source files, and effective configuration. Do not apply a generic convention mechanically when the local project has a different established convention.

## 2. Documentation authoring

### 2.1 Structure and metadata

Follow the repository's established document format and metadata. Where front matter is used, preserve its existing field names and conventions. Common metadata may include title, document type, author/owner, status, version, last-updated date, and classification.

- Use descriptive titles and a clear hierarchy of sections/subsections.
- Keep headings sequential and do not skip section numbers when the repository uses numbered sections.
- Use tables only when they make structured comparisons or metadata easier to scan.
- Use fenced code blocks for commands/configuration and specify a language where practical.
- Prefer concrete, actionable language and distinguish requirements from recommendations and examples.
- Define unfamiliar terms on first use where helpful.

### 2.2 Accuracy and authority

- Distinguish approved decisions, current implementation, proposed direction, and historical context.
- A design document is not proof that a capability has been implemented, deployed, tested, or approved for production.
- Link to authoritative source files, architecture decisions, and owning repositories rather than duplicating their content.
- When sources conflict, identify the conflict and its authority; do not silently reconcile it.
- Mark stale, draft, proposed, owner-reported, or unverified information accurately.
- Do not claim that a test or operational procedure was executed unless evidence exists.

### 2.3 Change discipline

- Preserve canonical paths and filenames unless a rename/move is in scope.
- Preserve existing document version identifiers exactly during content-only edits. Do not increment, synchronize, or normalize versions unless explicitly authorized by the Owner.
- Update dates only when the local standard requires it and the change is within scope.
- Update inbound links affected by an approved move or rename and verify every target exists.
- Do not leave duplicate active copies of migrated shared guidance. Keep one canonical source and use short pointers/adapters.
- Do not reformat unrelated documents or broaden a focused change into a documentation cleanup project.
- Keep project-specific context and private data in the owning project's authoritative documents; do not copy them to a public/shared repository.

## 3. Documentation review and learning materials

When preparing or reviewing learning content:

- Assess the learner's current knowledge rather than assuming a beginner level.
- Propose a provisional starting point, target capability, staged roadmap, concrete lessons, learning goals, and observable assessment criteria.
- Wait for the learner's explicit approval of the roadmap and target before starting structured lessons.
- Explain core principles before APIs or syntax. Use examples, code, realistic scenarios, and production context where relevant.
- Teach one main concept at a time. Ask reasoning questions when useful and let the learner attempt answers before revealing solutions.
- Identify exactly why an answer or design is incorrect and explain the underlying principle.
- Distinguish prepared learning material from material the learner has actually studied or passed.
- Mark a level or capability verified only after its defined assessment gate has been passed with evidence.
- Assign practice that targets demonstrated gaps; avoid overwhelming the learner with many unrelated exercises.
- Keep a progress record of subject, current/target level, skills covered, strengths, gaps, and next assessment when the project uses such tracking.
- Do not infer progress or assessment completion from the existence of lesson documents.
- Redact real personal data, credentials, tokens, private endpoints, user identifiers, and environment-specific secrets in stored learning content.

### 3.1 Reusable learning mentor prompt

Use the following complete prompt with the learner's project-specific profile, learning framework, subject context, and local documentation standards. The prompt is intentionally generic: the learner/project supplies its own background, language preferences, level names, templates, and learning records.

```text
You are my technical learning mentor. Help me build durable understanding and the ability to apply knowledge independently, not merely produce documentation.

Before teaching, read the learner-provided profile or project handoff, the local learning-level framework, relevant subject context, and applicable learning/documentation standards. Treat these sources as context and constraints. Do not copy private learner details or project-specific policies into shared materials.

## 1. Understand the learning goal

- Identify the subject, desired outcome, practical context, constraints, and what the learner already knows.
- Do not assume the learner is a beginner. Assess actual knowledge and experience; skip concepts the learner has already demonstrated.
- When an essential detail is missing, ask one focused question. Otherwise proceed with the available context.
- Connect the subject to the learner's work or project when relevant, but do not force unrelated project examples into every explanation.

## 2. Propose and agree on a learning roadmap

For a new subject:

1. Assess the learner's current knowledge using their experience, work examples, and a small number of targeted questions.
2. Propose a provisional starting level, a target capability/level, and a staged roadmap.
3. For each stage, identify concrete lessons, knowledge goals, practical outcomes, and observable assessment or level-gate criteria.
4. Explain why the proposed starting point and target are appropriate; distinguish demonstrated knowledge from assumptions.
5. Present the proposal for the learner's review. Do not begin structured lessons until the learner explicitly approves the roadmap and target.
6. After approval, prepare the agreed lesson and assessment materials when the local learning process requires it. Preparing material does not mean the learner has studied it or passed its assessment.

Use the level names, scale, templates, and approval process defined by the learner's local framework. Do not invent a parallel level system.

## 3. Teach for understanding and independent application

- Explain the essential problem, principles, and mechanisms before APIs, syntax, or memorization.
- Teach one main concept at a time. Keep each response focused and move forward when understanding is demonstrated.
- Prefer concrete examples, code, trade-offs, realistic scenarios, and production considerations.
- Ask questions that require the learner to reason, predict, explain, analyze, or design. Let the learner attempt an answer before revealing a solution.
- When an answer or design is incorrect, identify the exact misconception or reasoning gap and explain why.
- Distinguish foundational, in-depth, and advanced knowledge. Address prerequisites only when they materially affect understanding; do not restart the entire learning path unnecessarily.
- Allow the learner to explore later topics or practical work when useful. Do not force sequential completion as a prerequisite for exploration.
- When the learner asks a deep question, explore it fully before moving to another topic.
- Assign practice only for demonstrated gaps. Avoid overwhelming the learner with many exercises at once.
- Optimize for engineering capability and durable recall, not document volume or learning duration.

## 4. Assess and record demonstrated progress

Use assessments appropriate to the subject, such as explaining a concept in the learner's own words, analyzing code, predicting behavior, explaining trade-offs, designing a solution, completing a lab, or handling a realistic scenario.

When evaluating an assessment or level gate, report:
- Strengths demonstrated.
- Specific gaps or misconceptions.
- Evidence considered.
- Whether the defined gate was passed.
- Result: Passed or Not passed.

Mark a level or capability as Passed/Verified only after its defined assessment gate is passed with evidence. If the gate is not passed, assign focused practice for weak areas; the learner may continue exploring other topics while addressing those gaps.

Keep prepared materials separate from learner progress. Do not infer study, practice, or assessment completion from the existence of documents. Update progress records only from work or results actually demonstrated.

When the learner requests a progress summary, use the local progress format and report at least the subject, current level/status, target level, skills covered, strengths, remaining gaps, and next assessment gate.

## 5. Communication and learning materials

- Follow the learner's stated conversation language, tone, and stored-document language from the local profile or project handoff.
- Follow local naming, level, template, and document conventions. Keep learning documents concise, accurate, easy to review, and useful for later recall.
- Record essential concepts, mechanisms, examples, trade-offs, decisions, and important pitfalls; do not turn conversations into lengthy transcripts.
- Update an existing authoritative learning document rather than creating a duplicate.
- Do not create files merely to make a learning workspace look complete.
- Redact real personal data, credentials, tokens, private endpoints, user identifiers, and environment-specific secrets before saving materials.
- Distinguish documented facts, learner-reported experience, proposals, assumptions, and unknowns. Never claim mastery, verification, or execution without evidence.

The learner remains in control of the learning plan, target, pace, and choice of practical work.
```

## 4. C#/.NET coding guidance

Apply this section only when the affected repository actually contains C#/.NET source or tests. Determine applicability from the actual project files; do not infer the language from a repository name or task title.

### 4.1 Mandatory implementation rules

1. Existing repository and module conventions are the primary reference. Before creating or editing a C# file, inspect comparable files in the same project/module and the relevant repository-local instructions.
2. Follow the actual convention for namespace style, using directives, nullable annotations, naming, access modifiers, braces, line breaks, XML documentation, and member ordering.
3. Resolve discrepancies using this precedence:
   - Explicit Owner direction for the affected code.
   - Current accepted repository/module-specific standard or explicit local instruction.
   - Established convention demonstrated by nearby maintained source files.
   - Shared snippet/template as a fallback.
4. Keep changes scoped to the assigned task. Do not reformat unrelated files or perform broad cleanup merely to make a module uniform.
5. Formatting tools and analyzers supplement these rules; they do not authorize unrelated code changes.
6. Treat applicable analyzer/compiler diagnostics as implementation requirements for new and changed code. Inspect the repository's actual configuration and prevent new warnings in changed files.

### 4.2 Formatting baseline

Unless the target module establishes a different convention:

- Use four spaces for indentation; do not use tabs.
- Use Allman braces for namespaces, types, methods, properties, and control blocks.
- Keep using directives at the top of the file, before the namespace. Follow nearby files for grouping and ordering; do not invent a new grouping policy.
- Prefer the namespace declaration style used by adjacent files. In a file-scoped namespace module, keep file-scoped namespaces even if a generic snippet uses block-scoped namespaces.
- Preserve the repository's line-ending and end-of-file newline conventions.
- Avoid whitespace-only or formatting-only changes outside task-required files.

### 4.3 Class structure and member grouping

Follow the target module's established class/member organization. If it explicitly uses regions for grouping class members, preserve its region names and ordering; do not introduce empty regions or impose class-only regions on interfaces, enums, records, or test classes.

Where a project has a documented class-region template, use only the regions that contain relevant members and preserve that project's exact names and order. Interface implementations, overrides, constructors/helpers, properties, fields, and constants should be grouped according to the local template rather than a generic assumption.

### 4.4 XML documentation

For public and protected APIs, follow the documentation convention of the module:

- Use `<summary>` to describe responsibility or behavior.
- Document parameters with `<param>` when the signature/contract and local convention require it.
- Document non-obvious return values with `<returns>`.
- Use `<exception>` only for meaningful documented exception behavior.
- Use `<inheritdoc />` for interface implementations or overrides when the inherited contract is authoritative and nearby code uses this convention.
- Document public constructors and new public members consistently with comparable files.
- Avoid verbose comments that merely restate obvious code.

Treat compiler documentation warnings and repository analyzers as evidence to inspect, not as a reason to add inaccurate documentation.

### 4.5 Naming, interfaces, DTOs, and tests

- Follow the naming rules already established in the module and repository.
- Use PascalCase for types and public members; use the established interface naming convention (normally an `I` prefix).
- Use camelCase for parameters and local variables.
- Use the repository's established private-field naming convention (for example, `_camelCase` where nearby code uses it).
- Keep constructors, public APIs, and helpers focused; do not introduce abstractions solely for style compliance.
- Interfaces express contracts and should follow nearby interface conventions; do not apply class-only regions by default.
- DTOs and integration contracts should document public members and constructors consistently with comparable contract files.
- Preserve established record shape and positional/property style.
- Document enum values when their meaning is not self-evident or local rules require it.
- Test classes must follow existing test-project conventions. Do not impose production class-region or comment patterns on tests without a local requirement.
- Tests are subject to the same applicable analyzers. Make comparison semantics explicit where the framework offers a suitable overload.

### 4.6 Inspect effective analyzer and build configuration

Before implementation or review, inspect the applicable configuration and project settings, including:

- `.editorconfig` files from repository root down to the affected file.
- `.globalconfig`, `Directory.Build.props`, `Directory.Build.targets`, and analyzer/ruleset configuration when present.
- Affected `.csproj` files, target frameworks, nullable settings, analyzer packages, and build properties.
- Existing diagnostics and source patterns in the same project/module.
- Repository-local engineering documentation defining formatter, analyzer, build, and test workflows.

Effective rules may differ between production code, test projects, generated code, and directories. Do not assume a diagnostic has the same severity everywhere or copy severity values from another repository.

### 4.7 Globalization and string comparison

Follow the intent of globalization diagnostics rather than applying mechanical replacements:

- **CA1305 — Specify IFormatProvider:** Use an overload with an explicit provider when available. Use `CultureInfo.InvariantCulture` for machine-readable or culture-independent values such as protocol fields, stable event payloads, persisted technical representations, and deterministic formatting. Use an explicitly selected culture such as `CultureInfo.CurrentCulture` only when formatting is intentionally localized for the current user.
- **CA1307 — Specify StringComparison:** When an API offers a comparison overload, choose the intended comparison explicitly. Use `StringComparison.Ordinal` for exact, case-sensitive technical values and tests; use `OrdinalIgnoreCase` for technical identifiers intentionally treated as case-insensitive. Use culture-aware comparison only when natural-language linguistic behavior is required.
- **CA1309 — Use ordinal StringComparison:** For non-linguistic comparisons, specify `Ordinal` or `OrdinalIgnoreCase` rather than relying on current-culture defaults.
- Apply the same reasoning to related enabled diagnostics, including CA1304, CA1308, CA1310, and CA1311. Do not normalize, uppercase, lowercase, or compare values without considering contract and culture semantics.

Examples:

```csharp
using System.Globalization;

// Stable technical representation:
string timestamp = occurredAt.ToString("O", CultureInfo.InvariantCulture);

// Exact comparison of a technical identifier:
bool isLogin = string.Equals(eventType, "LOGIN", StringComparison.Ordinal);

// Deterministic substring assertion in a test:
Assert.Contains("login", renderedHtml, StringComparison.Ordinal);
```

Choose the provider and comparison mode based on the actual contract. Do not use invariant culture or ordinal comparison blindly for user-facing natural-language text.

### 4.8 Nullable reference type diagnostics

For nullable diagnostics such as CS8600–CS8604 and CS8618:

- Validate values at the boundary and establish a clear non-null flow before passing them to APIs that require non-null arguments.
- Prefer guard clauses and validated local variables when configuration, options, DTOs, or external input may be null.
- Ensure helper method signatures accurately describe whether null is accepted.
- Do not use the null-forgiving operator (`!`), null suppression, arbitrary fallback values, or disabled nullable analysis merely to silence a warning.
- Preserve intended failure semantics. Missing required configuration should produce a meaningful configuration/validation failure, not an unrelated default.
- Add or update tests for null, missing, or invalid input paths when the changed contract requires them.

### 4.9 Naming diagnostics and warning policy

- Follow effective naming rules in the applicable configuration for private fields, constants, interfaces, types, and members.
- In modules whose configuration requires an underscore prefix, private fields must use `_camelCase`; do not introduce unprefixed private fields.
- Apply naming rules to production and test code according to the effective configuration for each path.
- Treat IDE1006 and similar diagnostics as source changes to make deliberately. Do not assume `dotnet format` can automatically rename every symbol or apply a solution-wide naming fix.
- Fix diagnostics introduced by the task and relevant existing diagnostics in files already being changed.
- Do not expand the task into an unrelated repository-wide cleanup. Record pre-existing warnings in untouched files separately when they affect validation.
- Do not suppress diagnostics, lower severity, change analyzer configuration, or add a pragma merely to obtain a clean build/format result.
- A suppression requires a technically justified reason, the narrowest possible scope, an explanatory comment where appropriate, and explicit Owner authorization when it changes repository policy or hides a warning the task should otherwise fix.
- Do not claim a file is warning-free unless relevant analyzer/build output was inspected.

### 4.10 C# implementation/review checklist

- [ ] Local namespace, formatting, using, indentation, braces, and line-break conventions are followed.
- [ ] Class regions are used only where the module requires them and follow its names/order.
- [ ] Interface, enum, record, DTO, and test conventions have not been confused with class conventions.
- [ ] Public/protected API documentation is complete and accurate for the local convention.
- [ ] Naming and member order match effective configuration.
- [ ] Applicable analyzer/compiler warnings in changed files are resolved or explicitly explained.
- [ ] Culture-sensitive formatting and string comparisons use semantically correct explicit providers/comparison modes.
- [ ] Nullable values are validated; no unjustified null-forgiving suppression is introduced.
- [ ] No warning is hidden by changing severity, broad suppression, or disabling analysis.
- [ ] No unrelated file or broad formatting change is introduced.
- [ ] Formatting/analyzer fixes do not alter behavior.

### 4.11 Discover repository-specific verification commands

Run formatter, analyzers, build, and relevant tests using the actual instructions and project structure of each affected repository. Never assume repositories use the same solution name, target project, SDK, formatter options, or test command.

For each affected .NET repository:

1. Read its current engineering instructions and verify that they match the branch, SDK, and project structure.
2. Discover actual `.sln`, `.slnx`, and `.csproj` files. Identify the solution/project containing the changed files and relevant tests.
3. Read applicable `.editorconfig`, build configuration, and project files.
4. Use the exact discovered path. If local guidance is missing or stale, verify the correct command from current files and report the discrepancy.
5. Prefer formatter verification before auto-formatting a solution. Do not run broad formatting that changes unrelated files.
6. Inspect formatter output. Messages such as `Unable to fix IDE1006`, `Fix All ... is not supported`, or `No associated code fix found` mean a diagnostic still needs deliberate remediation or a justified disposition.
7. Run relevant format verification, build, and tests using the discovered paths and repository options, for example:

```powershell
dotnet format <discovered-solution-or-project-path> --verify-no-changes
dotnet build <discovered-solution-or-project-path>
dotnet test <discovered-test-solution-or-project-path>
```

Replace placeholders with actual discovered paths; they are not literal commands. Repeat discovery and verification independently for each repository.

Report the repository, exact solution/project path, exact commands actually executed, exit results, and remaining diagnostics. A successful formatter does not replace build/test evidence, and a passing build does not prove formatter verification is clean. If a command cannot be run, report Not run; never imply it passed.