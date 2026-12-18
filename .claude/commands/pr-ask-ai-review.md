---
description: Leave a comment on the current PR asking AI reviewers to review it
allowed-tools: Bash
---

# Ask AI Reviewers to Review the Current PR

Use the `gh` CLI to leave a comment on the current PR requesting AI code review.

## Steps

1. Get the current PR number for the current branch
2. Leave a comment mentioning AI reviewers

```bash
gh pr comment --body "@codex @claude review it please"
```

This command will comment on the PR associated with the current branch. If no PR exists for the current branch, the command will fail with an appropriate error message.
