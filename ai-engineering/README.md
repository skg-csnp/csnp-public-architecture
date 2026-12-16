# Shared AI Engineering Framework

This directory is the canonical source for reusable AI-assisted engineering practices. It defines common agent roles, Work Item lifecycle, guardrails, and documentation standards. Project-specific repositories must provide short adapters that load these shared documents and then apply their own context, authorization, and delivery governance.

## Framework map

| Document | Responsibility |
|---|---|
| [Agent Model](./AGENT-MODEL.md) | GPT1–GPT6 responsibilities, authority boundaries, collaboration, and specialist invocation |
| [Work Item Workflow](./WORK-ITEM-WORKFLOW.md) | Drafting, acceptance, execution, independent review, verification, and handoff |
| [Shared Guardrails](./SHARED-GUARDRAILS.md) | Change and reuse discipline, authorization boundaries, evidence, and handoff; references the standalone Task Focus prompt |
| [Documentation Standard](./DOCUMENTATION-STANDARD.md) | Documentation and learning practices, a reusable mentor prompt, plus conditional C#/.NET coding guidance |

## Supplemental standalone prompts

These reusable prompts are independently invokable when a task specifically needs the associated workflow. They complement the framework; they do not replace the project Handoff/DoTask adapters or local governance.

| Prompt | When to use it |
|---|---|
| [CODE-CHANGE-GUARDRAILS.md](./prompts/CODE-CHANGE-GUARDRAILS.md) | Requesting code changes or implementation advice; emphasizes reuse, minimal scope, and avoiding overengineering. |
| [TASK-FOCUS-AND-SCOPE-CONTROL.md](./prompts/TASK-FOCUS-AND-SCOPE-CONTROL.md) | Reinforcing intent understanding, scope discipline, requested mode, and authorization boundaries. |
| [MJS-FIX-WORKFLOW.md](./prompts/MJS-FIX-WORKFLOW.md) | Specifically requesting the one-file **AUDIT → MJS → ZIP** repair workflow. |

## How project adapters use this framework

Each project owns its context, local Work Item specification store, governance, and delivery permissions. Its Handoff adapter is the entry point for a new project conversation. Its DoTask adapter is the entry point for execution or independent review of an existing Work Item.

A project adapter must explicitly instruct the assistant to read the relevant documents in this framework; a Markdown link alone does not load content. The adapter then loads only the project-specific sources needed for the request. Do not copy the complete shared rules into project repositories.

For Work Item execution, the DoTask adapter determines the project from the repository that contains it and resolves the supplied Work Item ID only within the project's canonical Work Item store as defined by that project's adapter and governance. Follow the project's established ID, storage, index, and filename rules if they exist. Do not assume a `delivery/tasks/` directory, infer a filename from an ID, or create conventions for a project that has not established them. If the canonical specification cannot be uniquely identified, report the ambiguity instead of guessing.

## Applicability

Use only the sections relevant to the assigned mode and risk. GPT1/GPT2 retain distinct implementation and independent-review responsibilities; specialist agents are optional. Project-specific rules supplement the shared framework and remain authoritative for local delivery details, provided they do not override explicit Owner instructions.

This framework intentionally contains no project-specific IDs, Issue/Project settings, repository names, branches, credentials, internal endpoints, or private learner profile.