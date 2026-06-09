# Security — untrusted input in CI workflows

Prompt injection in CI agents is real and underappreciated. Use this checklist when reviewing
any workflow that calls an LLM or processes untrusted content.

---

## The attack pattern

```
PR body / issue / commit message
  → interpolated into prompt (unsanitized)
    → sent to LLM
      → model output piped to shell command
        → runs with GITHUB_TOKEN permissions
```

An attacker crafts content in a PR body or commit message that manipulates the model's output
to execute arbitrary commands with the workflow's token permissions.

---

## Blockers

When reviewing any workflow that calls an LLM, flag these as **blockers**:

1. **Untrusted input in prompts** — Are PR bodies, issue bodies, or commit messages interpolated into prompts without sanitization?
2. **Over-scoped token** — Is `GITHUB_TOKEN` write-scoped when it only needs read access?
3. **Unvalidated model output execution** — Is model output executed as shell commands without validation?
4. **Secret exposure** — Are secrets accessible to the agent step or being printed to logs?

---

## Required mitigations

### Least-privilege permissions

Default to read-only. Only grant write permissions to steps that genuinely need them.

```yaml
permissions:
  contents: read
  pull-requests: read
```

`permissions: read-all` is a reasonable default for analysis-only workflows.

### Sanitize and quote untrusted content

Never interpolate user content directly into prompts or shell commands.

- Strip or escape control characters and shell metacharacters
- Quote all interpolated values
- Consider allowlisting expected input formats
- Truncate excessively long inputs

### Separate analysis from execution

Split the workflow into distinct steps:

1. **Analysis step** — LLM reads and analyzes (read-only permissions)
2. **Human approval gate** — Required before anything touches production
3. **Execution step** — Only runs after explicit approval, with minimal permissions

Never let model output flow directly into a shell command in the same step.

### Never eval model output

- Do not use `eval` on model output
- Do not pipe model output directly to `bash`, `sh`, or similar
- Validate model output against an expected schema before acting on it
- Use structured output (JSON with a defined schema) instead of free-form text when possible

---

## Review checklist

When a PR touches `.github/workflows/` or similar CI config:

- [ ] Identify every step that calls an LLM or AI service
- [ ] Trace what inputs feed into each prompt
- [ ] Check whether any input comes from user-controlled content (PR body, issue, commit message, PR comments)
- [ ] Verify `permissions` block uses least privilege
- [ ] Confirm model output is not executed as shell commands without validation
- [ ] Check that secrets are not logged or exposed to agent steps unnecessarily
- [ ] Verify there is a human approval gate for any step that modifies production or writes to the repo
