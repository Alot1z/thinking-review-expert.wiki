# Installation Guide

## Prerequisites

- Node.js 18+ or Claude Code CLI
- Access to Claude skills directory
- MCP servers installed (optional but recommended)

## Installation Methods

### Method 1: NPM Global Installation

```bash
npm install -g thinking-review-expert
```

### Method 2: Claude Skills Directory

```bash
# Clone the repository
git clone https://github.com/Alot1z/thinking-review-expert.git ~/.claude/skills/thinking-review-expert

# Or download and extract to your skills directory
```

### Method 3: Manual Installation

1. Download the latest release from [GitHub Releases](https://github.com/Alot1z/thinking-review-expert/releases)
2. Extract to your Claude skills directory:
   - Windows: `C:\Users\{username}\.claude\skills\`
   - macOS/Linux: `~/.claude/skills/`
3. Rename folder to `thinking-review-expert`

## Verify Installation

Test that the skill is working:

```bash
# In Claude Code, invoke the skill
"I'm using sequential-thinking for analysis. Please review my thinking process."
```

## MCP Server Setup

For full functionality, install these recommended MCP servers:

### Sequential Thinking

```bash
npm install -g @modelcontextprotocol/server-sequential-thinking
```

Add to `~/.claude.json`:
```json
{
  "mcpServers": {
    "sequential-thinking": {
      "command": "node",
      "args": ["path/to/server-sequential-thinking/dist/index.js"]
    }
  }
}
```

### Tractatus Thinking

```bash
npm install -g mcp-tractatus-thinking
```

### Debug Thinking

```bash
npm install -g mcp-debug-thinking
```

### Context7 (Upstash)

```bash
npm install -g @upstash/mcp-server-context7
```

### DeepWiki

```bash
npm install -g @devin/mcp-server-deepwiki
```

## Configuration

Create or update `~/.claude.json`:

```json
{
  "skills": [
    "thinking-review-expert"
  ],
  "mcpServers": {
    "sequential-thinking": {
      "command": "node",
      "args": ["path/to/sequential-thinking/dist/index.js"]
    },
    "tractatus-thinking": {
      "command": "node", 
      "args": ["path/to/tractatus-thinking/dist/index.js"]
    },
    "debug-thinking": {
      "command": "node",
      "args": ["path/to/debug-thinking/dist/index.js"]
    }
  }
}
```

## Automatic Activation

The skill activates automatically when:
1. Any thinking MCP tool is invoked
2. 7-circle sacred thinking flow is executed
3. User invokes thinking mode or cognitive enhancement
4. Multi-cycle cognitive analysis is performed

## Troubleshooting

### Skill Not Found

```bash
# Verify skill directory
ls ~/.claude/skills/thinking-review-expert

# Should show:
# SKILL.md
# references/
# package.json
```

### MCP Servers Not Connecting

```bash
# Test MCP server connection
echo '{"jsonrpc":"2.0","method":"initialize","id":1,"params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"test","version":"1.0"}}}' | node path/to/server/dist/index.js
```

### Permission Errors

```bash
# On Windows, run as Administrator
# On macOS/Linux, check permissions
chmod -R 755 ~/.claude/skills/thinking-review-expert
```

## Next Steps

- [Usage Guide](Usage) - Learn how to use the skill
- [Configuration](Configuration) - Advanced configuration options
- [Examples](Examples) - See usage examples
