# Build your own actions

## Built in 3 layers:
- **PR Action**: This is the action we saw in the demo
- **Base Action**: No frills action that queries claude code
- **SDK**: The foundation of the actions that ultimately interacts with Claude Code

Build your own actions by utilizing the SDK directly or the base action

```
        /\
       /  \       Claude PR Action
      /----\
     /      \     Claude Code Base Action
    /--------\
   /          \   Claude Code SDK
  --------------
```
