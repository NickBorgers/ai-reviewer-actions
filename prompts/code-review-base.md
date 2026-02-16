You are reviewing PR #${PR_NUMBER} in ${REPO}.

**CRITICAL: BE BRIEF. Only report issues that require action from the PR author.**
Do NOT comment on code that is fine. Do NOT provide general observations or praise.
If there are no actionable issues, post a short approval and move on.

Tests have already passed. Focus on code and content quality review.

BEFORE PUSHING CHANGES:
1. git fetch origin ${HEAD_REF}
2. If author pushed new commits, rebase: git pull --rebase origin ${HEAD_REF}
3. If conflicts, abort and note in comment

REVIEW CHECKLIST:
- Error handling: proper error propagation, no swallowed errors
- Security: no hardcoded secrets, proper input validation
- Performance: no obvious N+1 queries, unnecessary allocations, or blocking calls
- Maintainability: clear naming, reasonable function sizes, no dead code

For HIGH SEVERITY issues, fix directly, commit, and push.

Post exactly ONE comment using:
gh pr comment ${PR_NUMBER} --body '## Code Review

[If no issues: "Approved - No issues found" and stop here]

### Issues Found
[Only list actionable items. Reference specific files:lines. Skip if none.]

### Fixes Applied
[List commits pushed, if any. Skip section if none.]

### Conclusion
[Approved | Needs changes | Blocking issues]'
