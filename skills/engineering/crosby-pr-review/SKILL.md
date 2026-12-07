---
name: crosby-pr-review
description: 'Review a branch, a GitHub pull request, or a stack of dependent pull requests. Return a read-only report on correctness, simplicity, project fit, and test evidence.'
---

# SKILL: crosby-pr-review

## When to Use

- Reviewing a branch, a pull request, or a whole stack before merging
- Generating structured, tiered feedback across risk levels
- Checking compliance with `project-context.md` rules if the file exists

## Procedure

If the request names a stack or supplies a stack URL, use [Stacked pull requests](#stacked-pull-requests) to set the scope. Apply the same review criteria and report format below.

1. Identify the source and target from the request or PR metadata. For a local branch, use the current branch as source. Inspect the configured default branch or upstream for the target. Ask only if the target remains ambiguous and would change the review.
2. Review the merge-base diff and changed files. Include relevant uncommitted changes only when the user asks for them.
3. Apply the review criteria below.
4. Return the report in the format below. Keep the review read-only.

## Stacked pull requests

1. Review the whole stack when the user asks for it or supplies a stack URL. For one PR in a stack, use the other layers as context and report findings for the requested PR.
2. For a native stack, use the GitHub stack page or read `PullRequest.stack` from a member PR. For a manually linked chain, match each child's base repository and branch to its parent's head. If membership, order, or a layer's diff is unclear, report the gap and review the layers you can verify. [GitHub GraphQL reference](https://docs.github.com/en/graphql/reference/pulls#pullrequeststack)
3. For a whole stack, review open PRs bottom-up. Record each PR's base and head commit IDs before reading its GitHub diff. For a local comparison, use the merge base of that PR's declared base and head. Recheck both commit IDs and the stack order before reporting. If they changed, refresh the affected review or mark it incomplete. [GitHub review guide](https://docs.github.com/en/pull-requests/how-tos/review-pull-requests/reviewing-stacked-pull-requests)
4. Check whether each layer can land safely before later layers. Look for callers, tests, or migration steps that only appear in a later PR. Report each issue once under the PR that introduces it. For a whole stack, list the PRs in order and flag blockers or gaps in the summary. Include the owning PR link with each finding.

## Review Criteria

1. **Limit Scope** - Only focus on the changes and affected code and tests.
2. **System Integration** - Call out issues where the changes might break integration with other parts of the system.
3. **The KISS Check** — Is this the simplest possible solution? Flag premature abstractions or over-engineering.
4. **Context Alignment** — Does the change follow the rules in `project-context.md`?
5. **Evidence Over Explanation** — Flag high-risk areas (Auth, State, Data) that lack tests or safety evidence.
6. **Standard Metrics** — DRY, SOLID, YAGNI, and performance bottlenecks.

## Output Format

**CRITICAL:** Format output in a way that is easy to identify where/which file and copy/paste the feedback into the existing PR in github.

### 1. High-Level Summary

1. 2–3 sentences on the intent and overall risk of the changes.
2. For each issue identified provide a file path and line numbers for the copy-pasteable, conventional comments formatted output. Make sure the sentence immediatley after the label/decoration starts with a lowercase letter.

### 2. Action Required — High Priority

- **[Severity: Critical/Major]** Security, correctness, or architectural violations that should block merge.

### 3. Recommended — Medium Priority

- **[Severity: Moderate]** Improvements for maintainability or performance that are not merge-blocking.

### 4. Minor Suggestions — Low Priority

- Nits, future refactors, and "if you touch this again" items.
