---
description: Review GitHub PR comments and help resolve them (fix now, fix later, or no changes needed)
allowed-tools: WebFetch, Bash, Read, Edit, Write, Grep, Glob, Task, AskUserQuestion
argument-hint: <github-pr-comment-url> [additional-urls...]
---

# Resolve GitHub PR Comments

You are helping the user resolve GitHub PR review comments. The user will provide one or more GitHub PR comment URLs.

## Input

Comment URL(s): $ARGUMENTS

## Workflow

For each comment URL provided:

### Step 1: Fetch the Comment

Use the `gh` CLI to fetch the comment details:

```bash
gh api <api-endpoint-for-comment>
```

For discussion comments (URLs like `#discussion_r<id>`), extract the comment ID and use:
```bash
gh api repos/{owner}/{repo}/pulls/comments/{comment_id}
```

For regular PR comments (URLs like `#issuecomment-<id>`), use:
```bash
gh api repos/{owner}/{repo}/issues/comments/{comment_id}
```

### Step 2: Understand the Context

1. Read the comment content and understand what changes are being requested
2. Find the relevant file and code section in the local codebase
3. Analyze whether the suggested change is valid and beneficial

### Step 3: Present Options to User

Use the AskUserQuestion tool to ask the user how they want to handle this comment:

**Options:**
1. **Fix it now** - Implement the change, respond to the comment, and mark as resolved
2. **Fix it later** - Create a GitHub issue to track the work, link to the comment
3. **No changes needed** - Reply explaining why no changes are needed, then resolve

### Step 4: Execute Based on User Choice

#### If "Fix it now":
1. Make the necessary code changes using Edit tool
2. Reply to the comment using:
   ```bash
   gh api repos/{owner}/{repo}/pulls/comments/{comment_id}/replies -f body="<your-response>"
   ```
3. Resolve the comment thread (for review comments):
   ```bash
   gh api graphql -f query='mutation { minimizeComment(input: {subjectId: "<node_id>", classifier: RESOLVED}) { minimizedComment { isMinimized } } }'
   ```
   Or for PR review threads, find and resolve the thread.

#### If "Fix it later":
1. Create a new GitHub issue with:
   - Clear, concise title describing the task
   - Link to the original comment
   - Context about what needs to be done
   ```bash
   gh issue create --title "<concise-title>" --body "<description-with-link>"
   ```
2. Reply to the comment with a link to the created issue
3. Optionally resolve the comment

#### If "No changes needed":
1. Reply to the comment explaining why no changes are needed:
   ```bash
   gh api repos/{owner}/{repo}/pulls/comments/{comment_id}/replies -f body="No changes needed: <explanation>"
   ```
2. Resolve/minimize the comment

## Important Notes

- Always be respectful and professional in comment responses
- Provide clear explanations for your decisions
- When fixing code, ensure the fix aligns with the codebase style and conventions
- For "fix it later" issues, include enough context so the issue is actionable standalone
