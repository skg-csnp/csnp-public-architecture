# Shared AI Engineering Framework

## Purpose

This framework defines reusable AI-agent roles, common Work Item workflow behavior, shared engineering guardrails, and documentation practices for projects that provide their own project-specific adapters.

It is the canonical source for behavior that is genuinely common across projects. It deliberately does not define a project's Work Item identifiers, repository ownership, authorization, approvals, branch or pull-request conventions, tracking systems, or delivery closeout.

## Framework documents

| Document | Responsibility |
|---|---|
| [Agent Model](./AGENT-MODEL.md) | GPT1–GPT6 roles, role boundaries, and the shared command contract |
| [Work Item Workflow](./WORK-ITEM-WORKFLOW.md) | Reusable Work Item discovery, specification, implementation, correction, review, and handoff lifecycle |
| [Shared Guardrails](./SHARED-GUARDRAILS.md) | Common scope, authorization, evidence, and change-discipline rules |
| [Documentation Standard](./DOCUMENTATION-STANDARD.md) | Reusable engineering documentation and learning-material practices |
| [Code Change Guardrails](./prompts/CODE-CHANGE-GUARDRAILS.md) | Minimal, evidence-led code-change behavior |
| [MJS Fix Workflow](./prompts/MJS-FIX-WORKFLOW.md) | The standalone AUDIT → MJS → ZIP workflow |
| [Task Focus & Scope Control](./prompts/TASK-FOCUS-AND-SCOPE-CONTROL.md) | Understand intent and remain within the assigned scope |

## Project adapter boundary

Each adopting project must provide its own Handoff and DoTask entry points. Those adapters load this framework and then apply only that project's verified context, canonical Work Item location, governance, permissions, authorization gates, repository operations, and delivery procedures.

A shared command name never grants permissions that the project adapter does not grant. When a project-specific procedure is missing, do not invent one or borrow another project's rules.

## Usage

- Start a project conversation with that project's Handoff entry point.
- Execute, correct, or independently review an existing Work Item through that project's DoTask entry point and one of the shared command forms in [Agent Model](./AGENT-MODEL.md).
- Load standalone prompts only when they apply to the assigned work; do not mechanically apply every prompt to every task.

This framework is reusable guidance, not evidence that any adopting project has implemented or validated its adapter.