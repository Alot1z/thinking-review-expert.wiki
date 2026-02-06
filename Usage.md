# Usage Guide

## Basic Usage

The `thinking-review-expert` skill automatically activates when you use thinking MCP tools. No manual invocation is required.

### Automatic Activation

```
User: "Let me think through this problem using sequential-thinking."

[Sequential Thinking MCP executes...]

[thinking-review-expert automatically activates and validates the thinking process]
```

## Manual Invocation

You can also manually invoke the skill for explicit review:

```
"Use thinking-review-expert to validate my Circle 2 Research 7-circle thinking flow:
1. T→S→D rotation (Tractatus → Sequential → Debug) - CORRECT for Circle 2
2. Quality of cognitive reasoning
3. Proper use of thinking MCPs
4. Overall thinking methodology score
5. Research depth and comprehensiveness"
```

## Seven-Stage Review Workflow

### Stage 1: Preflight Context

Gather thinking context:
- Identify which thinking MCPs were used
- Determine the thinking cycle count
- Establish the intended purpose
- Review the task or problem being addressed

### Stage 2: 7-Circle Compliance Check

Validate all 7 circles:
- **Circle 1 (Vision)**: Purpose defined, intent extracted
- **Circle 2 (Research)**: Information gathered, perspectives considered
- **Circle 3 (Structure)**: Architecture designed, components organized
- **Circle 4 (Design)**: Design decisions justified, trade-offs evaluated
- **Circle 5 (Build)**: Implementation planned, integration considered
- **Circle 6 (Validate)**: Quality checks defined, approach validated
- **Circle 7 (Integrate)**: Components integrated, system unified

### Stage 3: Logical Structure Analysis

Validate reasoning quality:
- Atomic decomposition completeness (Tractatus)
- Sequential progression (Sequential)
- Problem-solution tracking (Debug)
- Coherence between thoughts
- Integration of insights

### Stage 4: Depth & Quality Scan

Check cognitive depth:
- Sufficient thought cycles per circle (target: 8+)
- Cognitive depth achieved
- Insights are meaningful
- Analysis is comprehensive
- Conclusions are justified

### Stage 5: Tool Rotation Validation

Verify correct T→S→D rotation:
- **All Circles**: Sequential → Tractatus → Debug
- All three thinking tools utilized
- Tools used in proper sequence

### Stage 6: Enhancement Opportunities

Identify improvements:
- Where thinking could be deeper
- Missing connections or insights
- Alternative perspectives
- Integration improvements

### Stage 7: Output Format

Review generates structured report:
1. Executive Summary
2. Per-Circle Analysis
3. Issue Report (P0-P3)
4. Enhancement Guide
5. Next Steps

## Severity Levels

| Severity | Description | Action Required |
|----------|-------------|-----------------|
| **P0** (Critical) | Circular reasoning, logical fallacies, premature termination | MUST fix immediately |
| **P1** (High) | Insufficient depth, missing circles, wrong tool rotation | SHOULD fix before proceeding |
| **P2** (Medium) | Weak connections, unclear progression, minimal integration | CONSIDER fixing for quality |
| **P3** (Low) | Minor formatting, stylistic improvements | OPTIONAL enhancement |

## Quality Gates

- Minimum 80/100 score to proceed
- All P0 issues must be resolved
- Maximum 2 P1 issues allowed
- Tool rotation must be correct

## Usage Patterns

### Pattern 1: Code Review Integration

```
"Review my thinking process for this architecture decision:
1. Use sequential-thinking to analyze requirements
2. Apply tractatus-thinking for logical structure
3. Use debug-thinking to track considerations"
```

### Pattern 2: Research Validation

```
"Validate my Circle 2 Research phase:
1. Information gathering (Sequential)
2. Concept analysis (Tractatus)  
3. Research tracking (Debug)"
```

### Pattern 3: Problem Solving

```
"Think through this debugging session:
1. Sequential analysis of symptoms
2. Tractatus logical decomposition
3. Debug thinking graph tracking"
```

## Integration with Other Skills

### code-review-expert

```
"Use thinking-review-expert + code-review-expert to validate:
1. My cognitive process for this code change
2. The code quality itself"
```

### skill-creator

```
"Review my thinking process for creating a new skill:
1. Use sequential-thinking for requirements
2. Use tractatus-thinking for structure
3. Validate with thinking-review-expert"
```

## Best Practices

1. **Always Complete All 7 Circles**: Don't skip circles for speed
2. **Follow T→S→D Rotation**: Consistent tool usage
3. **Aim for 80+ Quality Score**: Ensure thorough analysis
4. **Address P0 Issues Immediately**: Critical flaws block progress
5. **Document Your Thinking**: Clear reasoning aids validation

## Common Mistakes

### Mistake 1: Skipping Circles

❌ **Wrong**: Only using 3-4 circles
✅ **Correct**: Always use all 7 circles

### Mistake 2: Wrong Tool Rotation

❌ **Wrong**: Using tools in random order
✅ **Correct**: Always Sequential → Tractatus → Debug

### Mistake 3: Insufficient Depth

❌ **Wrong**: 1-2 thoughts per circle
✅ **Correct**: 8+ thoughts per circle

### Mistake 4: Ignoring Validation

❌ **Wrong**: Proceeding despite P0 issues
✅ **Correct**: Address all P0 issues first

## Advanced Usage

### Custom Quality Thresholds

You can configure custom quality thresholds in `SKILL.md`:

```yaml
quality_thresholds:
  minimum_score: 85
  max_p0_issues: 0
  max_p1_issues: 1
  max_p2_issues: 5
```

### Integration with CI/CD

Add thinking validation to your workflow:

```bash
# Validate thinking before commit
npx thinking-review-expert validate --thinking-session ./thinking-session.json
```

### Batch Validation

Validate multiple thinking sessions:

```bash
npx thinking-review-expert batch ./thinking-sessions/
```

## Troubleshooting

### Issue: Low Quality Scores

**Solution**: 
- Increase thought cycles per circle
- Ensure proper T→S→D rotation
- Complete all 7 circles

### Issue: Tool Rotation Errors

**Solution**:
- Verify MCP servers are running
- Check tool invocation order
- Review tool usage patterns

### Issue: P0 Issues Persist

**Solution**:
- Address logical fallacies
- Ensure complete reasoning chains
- Verify circular reasoning is absent

## Next Steps

- [API Reference](API-Reference) - Complete API documentation
- [Examples](Examples) - More usage examples
- [Configuration](Configuration) - Advanced configuration
