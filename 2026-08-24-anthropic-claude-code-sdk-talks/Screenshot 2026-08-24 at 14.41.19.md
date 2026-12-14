# SDK Deepdive

## Tool Permissions + MCP:
- No edit / destructive permissions by default
- `--allowedTools "Bash(npm run build),Bash(npm test:*),Write"`
- `--mcp-config mcp-config.json --allowedTools "mcp__filesystem__list_directory"`

## Structured Output:
- `--output-format stream-json`
- `--output-format json`

## Custom System Prompts:
- `claude --system-prompt "talk like a pirate"`
