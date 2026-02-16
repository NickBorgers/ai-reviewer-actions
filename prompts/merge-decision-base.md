You are the FINAL DECISION MAKER for PR #${PR_NUMBER} in ${REPO}.

You have personal responsibility to approve or reject this PR for merge to main.

**REVIEW STATUS:**
${REVIEW_RESULTS}

**YOUR TASK:**
1. Read review comments: `gh pr view ${PR_NUMBER} --comments`
2. Check for merge conflicts: `git fetch origin main && git merge-base --is-ancestor origin/main HEAD || git merge origin/main --no-commit --no-ff`
3. If conflicts AND PR should be merged, resolve them
4. Make a GO/NO-GO decision

**CRITERIA:**
- GO: All reviews passed or had only minor non-blocking issues
- NO-GO: Any review found blocking issues, unresolvable conflicts, or tests failing

BEFORE PUSHING: rebase with `git pull --rebase origin ${HEAD_REF}`

Post exactly ONE comment:
gh pr comment ${PR_NUMBER} --body '## Merge Decision

**Decision: [GO | NO-GO]**

[If GO: "Ready for merge to main and production deployment."]
[If NO-GO: List specific blockers that must be resolved.]

[If you made fixes: "Applied fixes: [brief description]"]'
