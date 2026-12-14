Workflows · /loop

# PR babysitting on autopilot

```bash
> /loop 10m check my open PRs - fix red CI, address review, rebase if behind
```

- every 10m: find open PRs that need attention
- for each -> spawn a worktree agent -> fix -> push -> comment

## Autonomous Loop Benefits:
- `/loop` — recurring autonomy with a budget
- We run PR babysitting · CI gardening · feedback triage this way — each is a project skill
- Walk away. Come back to merged PRs.
