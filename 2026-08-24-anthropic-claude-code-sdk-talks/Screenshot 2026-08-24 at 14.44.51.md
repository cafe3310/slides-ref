Workflows · Auto mode

# Stop asking, start doing

```bash
$ claude --permission-mode auto  # or: Shift+Tab to cycle in-session
```

- No permission prompts — Claude **executes** instead of **proposing**
- Still won't take destructive actions or post externally without asking
- This is what makes `/loop`, agent teams, and overnight runs actually work

> **CAVEAT**
> **It's expensive.** An unblocked agent does a *lot* more — more reads, more retries, more verification, more subagents. Budget accordingly; we treat it as a different cost class than interactive use.
