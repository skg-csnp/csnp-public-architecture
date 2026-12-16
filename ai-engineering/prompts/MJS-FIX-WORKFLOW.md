# MJS Fix Workflow

For task `[TASK]`, follow **AUDIT → MJS → ZIP**.

1. Audit the actual repository source on GitHub or GitLab. Identify the exact files and logic to change; do not delegate the audit to a script or Codex.
2. Create exactly one self-contained `.mjs` script, runnable with Node.js from the repository root on Windows.
3. Support `--check` (preview) and `--apply` (execute). Validate all expected source files before writing anything. If any mismatch is found, abort without modifying any file.
4. Change only the requested scope. Preserve architecture, business logic, behavior, security, and API/DB contracts.
5. Do not require `npm install`, create helper files, or commit/push changes.
6. Create a ZIP containing exactly one `.mjs` file. Verify the script and ZIP contents, then provide a download link.
7. Briefly report completed work and remaining limitations.

I will run the script, build/test the repository, and send you the Git diff for review. Do not create a new project or change the architecture.
