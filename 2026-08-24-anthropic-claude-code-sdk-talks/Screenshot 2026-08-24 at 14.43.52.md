Context as a box

# The KV cache is a second constraint

This looks like an LRU cache problem. *It isn't.*

```
TURN N:
[ system | tools | CLAUDE.md | skills | conversation | new msg ]
(cached ~90% off)

TURN N+1 - ONE TOOL DEFINITION CHANGED:
[ system (cached) | tools+1 (changed) | CLAUDE.md (recomputed) | skills (recomputed) | conversation (recomputed) | new msg (recomputed) ]
```

Legend:
- green: cached (~90% off)
- olive: changed
- red: recomputed
