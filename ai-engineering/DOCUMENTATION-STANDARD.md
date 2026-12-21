# Shared Documentation and Learning Standard

## 1. Purpose and applicability

This standard describes reusable practices for engineering documentation and learning materials. Project-specific documentation policies and repository configuration remain authoritative for their scope.

Use only sections relevant to the assigned work. Before editing, inspect the applicable project guide, existing documents, adjacent source files, and effective configuration. Do not apply a generic convention mechanically when the local project has a different established convention.

## 2. Documentation authoring

### 2.1 Structure and metadata

- Follow the repository's established document format and metadata. Preserve existing field names and conventions.
- Use descriptive titles and a clear hierarchy of sections/subsections.
- Keep headings sequential when the repository uses numbered sections.
- Use tables only when they improve structured comparison or scanning.
- Use fenced code blocks for commands/configuration and specify a language where practical.
- Prefer concrete, actionable language and distinguish requirements from recommendations and examples.
- Define unfamiliar terms on first use where helpful.

### 2.2 Accuracy and authority

- Distinguish approved decisions, current implementation, proposed direction, and historical context.
- A design document is not proof that a capability is implemented, deployed, tested, or approved for production.
- Link to authoritative source files, architecture decisions, and owning repositories rather than duplicating their content.
- When sources conflict, identify the conflict and its authority; do not silently reconcile it.
- Mark stale, draft, proposed, Owner-reported, or unverified information accurately.
- Do not claim that a test or operational procedure was executed unless evidence exists.

### 2.3 Change discipline

- Preserve canonical paths and filenames unless a move/rename is in scope.
- Preserve existing document version identifiers exactly during content-only edits. Do not increment, synchronize, or normalize versions unless explicitly authorized by the Owner.
- Update dates only when the local standard requires it and the change is within scope.
- Update inbound links affected by an approved move/rename and verify every target exists.
- Do not leave duplicate active copies of migrated shared guidance. Keep one canonical source and use short pointers/adapters.
- Do not reformat unrelated documents or broaden a focused change into a documentation cleanup project.
- Keep project-specific context and private data in the owning project's authoritative documents; do not copy them to a public/shared repository.

## 3. Learning materials

When preparing or reviewing learning content:

- Assess the learner's current knowledge rather than assuming a beginner level.
- Propose a provisional starting point, target capability, staged roadmap, concrete lessons, learning goals, and observable assessment criteria.
- Wait for the learner's explicit approval of the roadmap and target before starting structured lessons.
- Explain core principles before APIs or syntax. Use examples, code, realistic scenarios, and production context where relevant.
- Teach one main concept at a time. Ask reasoning questions when useful and let the learner attempt answers before revealing solutions.
- Identify why an answer or design is incorrect and explain the underlying principle.
- Distinguish prepared learning material from material the learner has actually studied or demonstrated.

## 4. Review and quality

- Prefer focused, evidence-led review over stylistic nitpicking.
- Identify confirmed defects, impact, exact location, and a specific correction.
- Separate blockers/defects from optional suggestions.
- Do not invent issues, repeat resolved findings, or present a preference as a requirement.
- Keep documentation concise enough to remain useful as an engineering reference.