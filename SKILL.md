---
name: mcoding
description: "Coordinate a multi-agent coding workflow for GitHub pull requests. Use when the user asks for MCoding, a main/orchestrator agent to manage a coding agent and review agent, post or address GitHub PR reviews/comments, run iterative fix-review loops until no review findings remain, or describes 多agent协作, coding agent, review agent, GitHub review, PR review, or review-loop workflows."
---

# MCoding

## Overview

Use this skill to run a disciplined GitHub PR loop: the main agent coordinates work, a coding agent implements changes, a review agent reviews the resulting diff, review feedback is posted to GitHub when appropriate, and the coding agent addresses findings until the review agent reports no remaining issues.

Load these references only when needed:

- `references/subagent-contracts.md`: prompts and handoff formats for the coding and review agents.
- `references/github-pr-review.md`: `gh` CLI and GitHub API commands for finding PRs, reading comments, and posting reviews.

## Operating Rules

- Keep the main agent responsible for project coordination, scope control, final integration, user updates, and stopping criteria.
- Use runtime subagent/delegation tools only when the user has requested a multi-agent or delegated workflow and the runtime policy permits it. If subagents are unavailable, execute the same roles sequentially and state that fallback.
- Give the coding agent file/module ownership, acceptance criteria, test commands, and a reminder not to revert unrelated changes.
- Give the review agent a read-only mandate unless the user explicitly asks the reviewer to post to GitHub directly. Prefer a mediated mode where the review agent returns findings and the main agent posts the GitHub review after sanity-checking payload safety.
- Never merge a PR, force-push, delete branches, approve a PR, or dismiss/resolve someone else's comments unless the user explicitly asks.
- Treat GitHub posting as an external side effect. Before the first post, verify the target repo, PR number, branch, and review event.

## Workflow

1. Establish PR context.
   - Verify the repository is clean enough to work safely: `git status --short`.
   - Identify branch and PR: `git branch --show-current`, `gh pr status`, or `gh pr view --json number,url,headRefName,baseRefName,headRefOid,baseRefOid`.
   - Verify GitHub authentication before posting: `gh auth status`.
   - If no PR exists, ask before creating or pushing one.

2. Plan and delegate implementation.
   - Summarize the user request, repo context, acceptance criteria, and likely verification commands.
   - Spawn or emulate a coding agent using the coding prompt in `references/subagent-contracts.md`.
   - Continue non-overlapping coordination work locally while the coding agent works.

3. Integrate the coding agent's result.
   - Inspect changed files and confirm the diff matches the requested scope.
   - Run the relevant tests, linters, type checks, or build commands.
   - If the coding agent returns incomplete work, send a focused follow-up before review.

4. Run review.
   - Provide the review agent the PR number, base/head refs, changed files, test results, and diff access.
   - Ask for structured findings with severity, file, line, rationale, and suggested fix.
   - If the review agent has GitHub posting access and the user asked for direct posting, have it post the review using `references/github-pr-review.md`. Otherwise, have it return a review payload for the main agent to post.

5. Post or record feedback.
   - For blocking defects, post a GitHub review with `REQUEST_CHANGES`.
   - For non-blocking notes, post a `COMMENT` review or leave the feedback local if the user does not want GitHub side effects.
   - For no findings, do not approve unless explicitly authorized; prefer a concise comment or local status summary.

6. Iterate fixes.
   - If there are findings, pass the exact review feedback to the coding agent with a narrow fix task.
   - Re-run verification after each fix.
   - Re-run the review agent on the updated diff.
   - Stop when the review agent reports no findings, verification passes, and no new relevant GitHub review comments remain. Use a practical default cap of 5 iterations to avoid infinite loops; if reached, summarize remaining findings and ask the user how to proceed.

7. Close out.
   - Report the PR URL, iteration count, verification commands run, review status, and any residual risks.
   - Do not merge or approve unless the user explicitly requests that final action.

## Review Quality Bar

The review agent should focus on correctness, security, data loss, concurrency, API compatibility, test coverage, and behavior regressions. Style-only comments should be posted only when they materially affect maintainability or violate project conventions.

Prefer fewer high-signal findings over noisy reviews. A finding should include enough context for the coding agent to fix it without rediscovering the issue.

## GitHub Posting Modes

- Mediated mode: the review agent returns findings and a proposed review body; the main agent posts to GitHub after confirming the target PR and event type. Use this by default.
- Direct reviewer mode: the review agent posts the GitHub review itself and returns links or IDs for the posted review/comments. Use this only when the user explicitly wants the reviewer to push comments and the runtime gives that agent repository access.
- Local-only mode: no GitHub comments are posted; the main agent uses review findings to drive fixes locally.

## Failure Handling

- If `gh` is missing or unauthenticated, continue with local review and tell the user what prevented GitHub posting.
- If inline comment positions fail because the diff changed, post a summary review and include file/line references in the body.
- If tests fail for unrelated reasons, separate pre-existing failures from new regressions before asking the coding agent to fix them.
- If user or external changes appear in touched files, pause before overwriting or reverting them.
