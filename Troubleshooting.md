# Troubleshooting

## Common Issues and Solutions

### Issue: Skill Not Found

**Symptoms**:
- Error: "Skill 'thinking-review-expert' not found"
- Skill doesn't activate when thinking MCPs are used

**Diagnosis**:
```bash
# Check if skill directory exists
ls ~/.claude/skills/thinking-review-expert

# Verify SKILL.md exists
cat ~/.claude/skills/thinking-review-expert/SKILL.md
```

**Solutions**:

1. **Reinstall the skill**:
```bash
# Remove existing
rm -rf ~/.claude/skills/thinking-review-expert

# Reinstall
git clone https://github.com/Alot1z/thinking-review-expert.git ~/.claude/skills/thinking-review-expert
```

2. **Verify directory structure**:
```
thinking-review-expert/
├── SKILL.md (required)
├── references/
│   ├── 7circle-checklist.md
│   ├── logical-structure-checklist.md
│   ├── depth-quality-checklist.md
│   └── enhancement-plan.md
└── package.json
```

3. **Check file permissions**:
```bash
chmod -R 755 ~/.claude/skills/thinking-review-expert
```

---

### Issue: MCP Servers Not Connecting

**Symptoms**:
- Error: "MCP server not available"
- Validation fails with "Tool rotation check failed"

**Diagnosis**:
```bash
# Check MCP server status
echo '{"jsonrpc":"2.0","method":"initialize","id":1,"params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"test","version":"1.0"}}}' | node path/to/server/dist/index.js
```

**Solutions**:

1. **Verify MCP server installation**:
```bash
# Check if sequential-thinking is installed
npm list -g @modelcontextprotocol/server-sequential-thinking

# If not installed, install it
npm install -g @modelcontextprotocol/server-sequential-thinking
```

2. **Check `~/.claude.json` configuration**:
```json
{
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

3. **Test MCP server individually**:
```bash
# Start server manually
node path/to/server/dist/index.js

# In another terminal, test connection
curl http://localhost:3000/health
```

---

### Issue: Low Quality Scores

**Symptoms**:
- Quality score below 80
- Validation fails consistently

**Diagnosis**:
```bash
# Check thought cycles per circle
npx thinking-review-expert validate --session ./session.json --verbose

# Look for:
# - Total thoughts: Should be 56+ (8 per circle × 7 circles)
# - Thoughts per circle: Should be 8+
# - Tool rotation: Should be T→S→D for all circles
```

**Solutions**:

1. **Increase thought depth**:
- Aim for 8+ thoughts per circle
- Use all three thinking tools per circle
- Ensure meaningful progression between thoughts

2. **Fix tool rotation**:
- Circle 1,3,5,7: Sequential → Tractatus → Debug
- Circle 2,4,6: Tractatus → Sequential → Debug
- OR use consistent T→S→D for all circles

3. **Improve thought quality**:
- Avoid circular reasoning
- Ensure logical progression
- Provide concrete examples
- Justify conclusions

---

### Issue: Tool Rotation Errors

**Symptoms**:
- Error: "Tool rotation incorrect"
- Validation fails at Stage 5

**Diagnosis**:
```bash
# Extract tool usage from session
cat session.json | grep -A 5 "tools_used"

# Expected output for all circles:
# ["sequential", "tractatus", "debug"]
```

**Solutions**:

1. **Use correct tool pattern**:
```javascript
// WRONG - tools in wrong order
mcp__debug-thinking__debug_thinking()
mcp__sequential-thinking__sequentialthinking()
mcp__tractatusthinking__tractatus_thinking()

// CORRECT - T→S→D pattern
mcp__sequential-thinking__sequentialthinking()
mcp__tractatusthinking__tractatus_thinking()
mcp__debug-thinking__debug_thinking()
```

2. **Verify all three tools used**:
```javascript
// Make sure to use all three:
mcp__sequential-thinking__sequentialthinking({ thought: "..." })
mcp__tractatusthinking__tractatus_thinking({ operation: "start", concept: "..." })
mcp__debug-thinking__debug_thinking({ action: "create", content: "..." })
```

---

### Issue: P0 Issues Persist

**Symptoms**:
- Validation keeps finding P0 (critical) issues
- Can't proceed with work

**Common P0 Issues**:

1. **Circular Reasoning**:
```
Problem: Thought A references Thought B, Thought B references Thought A
Solution: Add external evidence or premises
```

2. **Premature Termination**:
```
Problem: Circle stopped after 2-3 thoughts (minimum 8)
Solution: Continue analysis with more thoughts
```

3. **Logical Fallacies**:
```
Problem: Invalid deductions or assumptions
Solution: Validate logical structure
```

**Solutions**:

1. **Address each P0 issue individually**:
- Read the issue description
- Understand why it's critical
- Apply the suggested fix
- Re-validate

2. **Use tractatus-thinking for logical structure**:
```
Break down complex propositions
Validate each step
Ensure no circular dependencies
```

3. **Seek external validation**:
```
Ask for peer review
Consult documentation
Research best practices
```

---

### Issue: Webhook Not Firing

**Symptoms**:
- No callbacks received
- Webhook endpoint not called

**Diagnosis**:
```bash
# Test webhook endpoint
curl -X POST https://your-server.com/webhook \
  -H "Content-Type: application/json" \
  -d '{"test": true}'

# Check configuration
cat ~/.claude/skills/thinking-review-expert/SKILL.md | grep -A 10 "webhook"
```

**Solutions**:

1. **Verify webhook URL is accessible**:
```bash
curl -X POST https://your-server.com/webhook \
  -H "Content-Type: application/json" \
  -d '{"eventType":"test","timestamp":"2024-01-15T10:00:00Z"}'
```

2. **Check webhook enabled**:
```yaml
# In SKILL.md or config
integration:
  webhook:
    enabled: true  # Must be true
    url: "https://your-server.com/webhook"
```

3. **Verify network connectivity**:
```bash
# Test from same machine as Claude
ping your-server.com
telnet your-server.com 443
```

---

### Issue: Performance Problems

**Symptoms**:
- Validation takes too long
- High CPU/memory usage

**Diagnosis**:
```bash
# Check session size
wc -l session.json
du -h session.json

# Large sessions (>1MB) may cause slowdown
```

**Solutions**:

1. **Enable caching**:
```yaml
advanced:
  cache_results: true
  cache_ttl: 3600
```

2. **Reduce verbosity**:
```yaml
reporting:
  format: "minimal"  # Instead of "detailed"
```

3. **Split large sessions**:
```bash
# Break into smaller chunks
npx thinking-review-expert validate --session ./session-part1.json
npx thinking-review-expert validate --session ./session-part2.json
```

---

### Issue: Permission Errors

**Symptoms**:
- Error: "Permission denied"
- Can't read/write files

**Diagnosis**:
```bash
# Check permissions
ls -la ~/.claude/skills/thinking-review-expert

# Look for:
# - Directory: drwxr-xr-x (755)
# - Files: -rw-r--r-- (644)
```

**Solutions**:

1. **Fix directory permissions**:
```bash
chmod 755 ~/.claude/skills/thinking-review-expert
chmod 644 ~/.claude/skills/thinking-review-expert/SKILL.md
```

2. **Fix ownership** (if needed):
```bash
sudo chown -R $USER:$USER ~/.claude/skills/thinking-review-expert
```

---

### Issue: Wrong Tool Rotation

**Symptoms**:
- Validation fails tool rotation check
- Error: "Expected T→S→D pattern"

**Diagnosis**:
```bash
# Check actual tool usage
cat session.json | jq '.tool_usage'
```

**Solutions**:

1. **Use consistent T→S→D for all circles**:
```javascript
// Every circle should follow this pattern:
// 1. Sequential thinking
mcp__sequential-thinking__sequentialthinking({
  thought: "Analyze the problem...",
  nextThoughtNeeded: true,
  thoughtNumber: 1,
  totalThoughts: 8
})

// 2. Tractatus thinking
mcp__tractatusthinking__tractatus_thinking({
  operation: "start",
  concept: "What is X?",
  thoughts: "My initial thoughts..."
})

// 3. Debug thinking
mcp__debug-thinking__debug_thinking({
  action: "create",
  nodeType: "problem",
  content: "Define the problem..."
})
```

---

### Issue: Missing Circles

**Symptoms**:
- Error: "Circle X not found"
- Validation fails with incomplete circles

**Diagnosis**:
```bash
# Count circles in session
cat session.json | jq '.circles | length'

# Should be 7
```

**Solutions**:

1. **Ensure all 7 circles are present**:
```
Circle 1: Vision
Circle 2: Research
Circle 3: Structure
Circle 4: Design
Circle 5: Build
Circle 6: Validate
Circle 7: Integrate
```

2. **Don't skip circles**:
- Complete all 7 circles in order
- Each circle should have 8+ thoughts
- Use all three tools per circle

---

### Issue: Inconsistent Scoring

**Symptoms**:
- Same session gets different scores
- Random fluctuations in quality score

**Diagnosis**:
```bash
# Clear cache
rm -rf ~/.cache/thinking-review-expert

# Re-validate
npx thinking-review-expert validate --session ./session.json
```

**Solutions**:

1. **Disable caching during testing**:
```yaml
advanced:
  cache_results: false
```

2. **Check for non-deterministic elements**:
- Random number generation
- Timestamp-based logic
- External state changes

3. **Ensure session is complete**:
- All thoughts present
- No missing data
- Proper JSON structure

---

## Getting Help

If none of these solutions work:

1. **Check GitHub Issues**:
https://github.com/Alot1z/thinking-review-expert/issues

2. **Create a minimal reproducible example**:
```bash
# Export your session
npx thinking-review-expert export --session ./session.json --output ./debug.json

# Create issue with debug.json
```

3. **Include diagnostic information**:
```bash
npx thinking-review-expert --diagnostic > diagnostic.txt
cat diagnostic.txt
```

4. **Join the community**:
- Discord: [link to Discord]
- Discussions: https://github.com/Alot1z/thinking-review-expert/discussions

## Debug Mode

Enable debug mode for detailed logging:

```yaml
advanced:
  debug_mode: true
  log_level: "debug"
  log_to_file: true
  log_file: "./thinking-review-debug.log"
```

Then run validation:
```bash
npx thinking-review-expert validate --session ./session.json --verbose 2>&1 | tee debug-output.txt
```

## Next Steps

- [Installation](Installation) - Setup and installation
- [Configuration](Configuration) - Configuration options
- [API Reference](API-Reference) - Full API documentation
