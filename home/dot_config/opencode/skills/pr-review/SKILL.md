---
name: pr-review
description: Use when explicitly asked to review a GitHub pull request, whether it is the user's or someone else's.
---

# PR review

1. Parse owner/repository from a supplied URL and pass `--repo owner/repo` to every
   `gh` command. For a bare number, verify the current repository first.
2. Read PR metadata/body, base/head, changed files, and full diff using `gh pr view`
   and `gh pr diff`. Read full affected files and related tests at the reviewed
   revision, not an unrelated local checkout. Fetch read-only source via GitHub
   when necessary. Clearly label limited/diff-only coverage.
3. Read applicable repository instructions and referenced standards. Review both
   correctness/security and explicit conventions/test quality. If delegating,
   pass the actual checkout, base/head, and rule-discovery requirement.
4. Lead with actionable findings in priority order, each with file:line and
   concrete impact. Cite explicit rules where applicable and separate optional
   suggestions. Say when there are no actionable findings, then state scope/base
   and material limits. Mark the review incomplete if missing required guidance
   or context prevents a reliable review.
5. Briefly answer both questions with evidence from the diff:
   - Is this the smallest change that actually solves the problem? If not, point
     out what can be removed without losing behavior or useful coverage.
   - Would you be proud to stand behind this diff, line by line? If not, say
     what you'd change and why.

Do not reset, clean, or switch an existing checkout. Do not create a worktree
unless requested. Do not fix code or publish comments/reviews without separate
authorization. Review only introduced issues; investigate uncertain findings and
distinguish suggestions from explicit rules. Show the full review to the user.
