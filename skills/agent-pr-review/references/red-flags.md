# Red flags — expanded checklists

Detailed checklists for each of the five red flags in agent PR review.

---

## 1. CI gaming

Any change that weakens CI is a **blocker**. Full stop.

### Questions to ask

- Did coverage thresholds change (lowered or removed)?
- Were any tests removed, renamed, or marked as skipped?
- Did the workflow stop running on forks or pull requests?
- Are any CI steps now gated behind conditions they weren't before?
- Were lint or type-check steps disabled, made optional, or wrapped in `continue-on-error`?
- Do test commands now include `|| true`, `--force`, or similar escape hatches?
- Were flaky tests "fixed" by deleting assertions instead of fixing behavior?

### What to require before merge

- Explicit justification for every CI config change
- Proof that test coverage and quality gates are unchanged or intentionally improved
- If tests were removed, evidence they were redundant or replaced with equivalent coverage

---

## 2. Code reuse blindness

The highest-ROI check in agent PR review. Agents replicate patterns without knowing what already exists across the full repository.

### Symptoms

- New utility functions that duplicate existing ones with slightly different names
- Validation logic reimplemented in multiple places
- Middleware written from scratch that already lives in a shared module
- Helpers that are "almost the same" but with different names or signatures
- Copy-pasted error handling instead of using a shared handler
- New constants/enums that mirror existing ones elsewhere

### Review workflow

For every new helper, utility, or module in the diff:

1. Search the repo for the function's purpose (not just the name)
2. Check `utils/`, `lib/`, `shared/`, `common/`, and similar directories
3. If an equivalent exists, **require consolidation before merge** — do not just comment
4. For PRs above a size threshold, require justification for each new utility added

### Why this matters

Duplicated logic becomes prior art. Future agent sessions will find it and replicate it further, compounding technical debt.

---

## 3. Hallucinated correctness

Code that compiles, passes every test, and is still wrong.

### What gets caught vs. what doesn't

| Caught in CI | Missed by CI |
|---|---|
| API that doesn't exist | Off-by-one in pagination |
| Variable out of scope | Missing permission check on untested branch |
| Type errors | Validation that short-circuits under edge case |
| Syntax errors | Wrong behavior under race conditions at scale |

### Critical path trace checklist

Pick the most important logic change. Trace input → every transform → output:

- [ ] Boundary conditions: zero, max, empty, null, undefined
- [ ] Missing validation on external/user-provided values
- [ ] Permission checks on **every** branch (not just the happy path)
- [ ] Surprising conditional logic or early returns
- [ ] Error handling: are failures surfaced or silently swallowed?
- [ ] Concurrency: shared state, race conditions, stale reads
- [ ] Idempotency: what happens if this runs twice?

### Evidence requirement

For any non-trivial logic change, require a test that **fails on the pre-change behavior**.

If the agent can't write a test that would have caught the bug it claims to fix, the fix is incomplete or the understanding is wrong.

---

## 4. Agentic ghosting

Large PRs with no structured plan correlate strongly with agent abandonment or misalignment.

### Warning signs

- PR goes quiet after a thorough review
- Agent responds but misses the point and runs in circles
- Multiple review rounds with no meaningful progress
- No implementation plan in the PR body
- Agent started writing code without scoping the task

### Before investing deep review

- Check PR history: has it been responsive in previous rounds?
- Is there a clear implementation plan, or did the agent just start writing?
- Can you describe the PR's purpose in one sentence?

### Request template

If there's no plan, request a breakdown before writing a single comment:

> This pull request is too large for me to review without a clearer implementation plan. Can you break it into smaller scoped units, or add a summary of what each part does and why it's structured this way? Happy to review after that.

### When to request a smaller PR

1. The diff touches more than five unrelated files
2. You can't describe the purpose in one sentence
3. The agent has no implementation plan or the PR body is empty
4. CI is failing and the only changes in the diff are to test files

---

## 5. Untrusted input in workflows

See [security-workflows.md](security-workflows.md) for the full security checklist and required mitigations.
