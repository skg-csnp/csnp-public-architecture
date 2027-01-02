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
| [Prompt Creation](./prompts/PROMPT-CREATION.md) | Create concise prompts consistent with existing prompt conventions |
| [Code Change Guardrails](./prompts/CODE-CHANGE-GUARDRAILS.md) | Minimal, evidence-led code-change behavior |
| [Lesson Study](./prompts/LESSON-STUDY.md) | Teach a lesson faithfully, then review understanding through its Check Questions and learner explanation |
| [Lesson Completion](./prompts/LESSON-COMPLETION.md) | Finalize a completed lesson, prepare its reference note, update progress, and publish the Git change |
| [Lesson Playground](./prompts/LESSON-PLAYGROUND.md) | Create or update a focused Playground only when explicitly requested for a selected topic |
| [MJS Fix Workflow](./prompts/MJS-FIX-WORKFLOW.md) | The standalone AUDIT → MJS → ZIP workflow |
| [Task Focus & Scope Control](./prompts/TASK-FOCUS-AND-SCOPE-CONTROL.md) | Understand intent and remain within the assigned scope |
| [Technical Interview Coach](./interview/README.md) | Reusable mock-interview method and technology-specific interview prompts |

## Project adapter boundary

Each adopting project must provide its own Handoff and DoTask entry points. Those adapters load this framework and then apply only that project's verified context, canonical Work Item location, governance, permissions, authorization gates, repository operations, and delivery procedures.

A shared command name never grants permissions that the project adapter does not grant. When a project-specific procedure is missing, do not invent one or borrow another project's rules.

## Usage

- Start a project conversation with that project's Handoff entry point.
- Execute, correct, or independently review an existing Work Item through that project's DoTask entry point and one of the shared command forms in [Agent Model](./AGENT-MODEL.md).
- Load standalone prompts only when they apply to the assigned work; do not mechanically apply every prompt to every task.
- When creating a prompt, load [Prompt Creation](./prompts/PROMPT-CREATION.md) and inspect existing prompts before drafting.
- For lesson teaching and review, load [Lesson Study](./prompts/LESSON-STUDY.md); after the learner completes the study and review, use [Lesson Completion](./prompts/LESSON-COMPLETION.md) for the documentation and publishing workflow.
- For on-demand code practice, load [Lesson Playground](./prompts/LESSON-PLAYGROUND.md) only when the learner selects a topic; lesson completion does not automatically require a Playground.
- For a technical mock interview, load [Technical Interview Coach](./interview/README.md) and combine the common interview-method prompt with one relevant technology-specific prompt.

This framework is reusable guidance, not evidence that any adopting project has implemented or validated its adapter.
