# Code Change Guardrails

**Mandatory: REUSE FIRST — MINIMAL CHANGES — NO OVERENGINEERING.**

- Audit existing source code, tests, and configuration before proposing or making changes. Identify working functionality and infrastructure to reuse.
- Reuse existing components; do not duplicate or rewrite working functionality.
- Make the smallest changes that fully solve the task, touching as few files as possible.
- Do not introduce or change APIs, services, abstractions, database structures, configuration, workflows, architecture, business logic, security, or API/DB contracts unless the task requires it and the need is verified.
- Verify findings and distinguish facts from assumptions. Inspect or test when evidence is missing.
- Avoid unnecessary refactoring and overengineering.

**Goal: Solve the problem without creating new ones.**
