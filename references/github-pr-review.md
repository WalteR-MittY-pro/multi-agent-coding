# GitHub PR Review Commands

These commands assume the `gh` CLI is installed and authenticated. Replace `$PR` with a PR number or URL. Use `-R OWNER/REPO` when running outside the repository.

## Preflight

```bash
git status --short
git branch --show-current
gh auth status
gh pr status
gh pr view --json number,url,headRefName,baseRefName,headRefOid,baseRefOid,reviewDecision,mergeStateStatus
```

Use this compact PR lookup when the current branch has a PR:

```bash
PR="$(gh pr view --json number --jq .number)"
gh pr view "$PR" --json number,url,headRefName,baseRefName,headRefOid,baseRefOid
```

## Diff Inputs For Review Agent

```bash
gh pr diff "$PR" --name-only
gh pr diff "$PR" --patch --color never
```

For large PRs, pass the changed file list first, then selectively provide patches or surrounding source for high-risk files.

## Read Existing Review Activity

```bash
gh api "repos/{owner}/{repo}/pulls/$PR/reviews" --paginate
gh api "repos/{owner}/{repo}/pulls/$PR/comments" --paginate
gh api "repos/{owner}/{repo}/issues/$PR/comments" --paginate
```

Useful filtered views:

```bash
gh api "repos/{owner}/{repo}/pulls/$PR/reviews" --paginate \
  --jq '.[] | {id, user: .user.login, state, submitted_at, body}'

gh api "repos/{owner}/{repo}/pulls/$PR/comments" --paginate \
  --jq '.[] | {id, user: .user.login, path, line, side, body}'
```

## Post A Summary Review

Use `REQUEST_CHANGES` for blocking findings:

```bash
gh pr review "$PR" --request-changes --body-file review-body.md
```

Use `COMMENT` for non-blocking findings or "no findings" status:

```bash
gh pr review "$PR" --comment --body-file review-body.md
```

Use approval only with explicit user authorization:

```bash
gh pr review "$PR" --approve --body-file review-body.md
```

## Post Inline Review Comments

Prefer inline comments only when the review agent provides reliable changed-line numbers from the current PR diff. If line mapping is uncertain, post a summary review instead.

Create a JSON payload:

```json
{
  "event": "REQUEST_CHANGES",
  "body": "Review summary.",
  "comments": [
    {
      "path": "src/example.ts",
      "line": 42,
      "side": "RIGHT",
      "body": "This changed line can throw when input is null. Please guard before dereferencing."
    }
  ]
}
```

Post it:

```bash
gh api -X POST "repos/{owner}/{repo}/pulls/$PR/reviews" --input review-payload.json
```

Use `"event": "COMMENT"` when all comments are non-blocking. For comments on removed lines, use `"side": "LEFT"` and a line number from the base side of the diff.

## Build A Safe Review Body

Use a concise structure:

```markdown
Review result: request changes

I found 2 blocking issues:

1. `src/example.ts:42` - Null input can throw before validation.
2. `src/cache.ts:88` - Cache key omits tenant ID, which can leak data across tenants.

Verification reviewed:
- `npm test`
- `npm run typecheck`
```

## After Fixes

Re-fetch the current head SHA and diff before re-reviewing:

```bash
gh pr view "$PR" --json headRefOid,reviewDecision,mergeStateStatus
gh pr diff "$PR" --patch --color never
```

If the previous inline comment positions are stale, do not try to edit them manually. Post a new review or summary comment that references the fixed commit/diff.
