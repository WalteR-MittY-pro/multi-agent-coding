# MCoding

MCoding is a Codex skill for coordinating a multi-agent coding workflow around GitHub Pull Requests.

It turns a coding request into an iterative collaboration loop: a main orchestrator agent manages the task, a coding agent implements the change, and a review agent inspects the diff, prepares or posts GitHub PR review feedback, and drives follow-up fixes until no actionable findings remain.

## Why MCoding?

PR work is more than writing code. It usually includes planning, implementation, review, CI checks, feedback triage, and careful iteration. MCoding packages that process into a reusable Codex skill with clear agent responsibilities, safe GitHub boundaries, and a repeatable fix-review loop.

## Agent Roles

- **Main Agent**: Coordinates the workflow, manages scope, checks PR context, runs verification, and decides when the loop is complete.
- **Coding Agent**: Implements requested changes, updates tests, and addresses review feedback without touching unrelated work.
- **Review Agent**: Reviews the PR diff, identifies actionable findings, and prepares or posts GitHub review comments.

## Key Features

- Multi-agent coding workflow for GitHub PRs
- Iterative implement-review-fix loop
- Structured coding and review agent handoffs
- GitHub PR review support via `gh` CLI and GitHub API
- Safe defaults: no merge, approve, force-push, or comment dismissal without explicit user approval
- Supports local-only, mediated GitHub review, or direct reviewer posting modes

## Installation

Clone this repository into your Codex skills directory:

```bash
git clone https://github.com/WalteR-MittY-pro/multi-agent-coding.git ~/.codex/skills/mcoding
```

Restart Codex after installation so the skill can be discovered.

## Usage

Invoke the skill with:

```text
Use $mcoding to coordinate a coding agent and review agent through a GitHub PR review loop.
```

Typical requests:

```text
Use $mcoding to implement this feature on the current branch, open or use the existing PR, review the diff, and iterate until the review agent has no findings.
```

```text
Use $mcoding to address the current PR's review comments and re-run the review loop.
```

## Repository Structure

```text
.
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    ├── github-pr-review.md
    └── subagent-contracts.md
```

## Safety Model

MCoding is designed with conservative GitHub defaults. It does not merge PRs, approve PRs, force-push, delete branches, or dismiss other reviewers' comments unless the user explicitly authorizes that action.

## License

MIT
