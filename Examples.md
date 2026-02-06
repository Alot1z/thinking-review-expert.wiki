# Examples

## Example 1: Basic Thinking Review

Validate a simple sequential thinking session:

```
User: "Let me think through this API design problem."

[Uses sequential-thinking for 10 thoughts]

[thinking-review-expert automatically validates]

Output:
## Thinking Review Report

### Session Info
- Agent: claude-opus-4-6
- Task: API design problem
- Review Time: 2024-01-15T10:30:00Z

### Overall Assessment
- Quality Score: 82/100
- Status: good
- Recommendation: proceed

### Severity Breakdown
- P0: 0
- P1: 1
- P2: 3
- P3: 2

### Per-Circle Analysis
Circle 1 (Vision): 85/100 ✓
- Intent clearly defined
- Purpose established

Circle 2 (Research): 78/100 ⚠
- Information gathered
- Missing: alternative perspectives

[Recommendation: Consider exploring alternative approaches]
```

## Example 2: Full 7-Circle Validation

Complete 7-circle sacred thinking flow:

```
User: "Design a user authentication system"

Circle 1 (Vision) - Sequential → Tractatus → Debug:
- Sequential: Define purpose - secure user authentication
- Tractatus: Logical structure - auth components
- Debug: Problem definition - security requirements

Circle 2 (Research) - Sequential → Tractatus → Debug:
- Sequential: Research existing auth methods
- Tractatus: Analyze auth concepts
- Debug: Track research findings

Circle 3 (Structure) - Sequential → Tractatus → Debug:
- Sequential: Break down auth components
- Tractatus: Design auth architecture
- Debug: Identify structure issues

Circle 4 (Design) - Sequential → Tractatus → Debug:
- Sequential: Plan auth solution
- Tractatus: Validate design logic
- Debug: Track design decisions

Circle 5 (Build) - Sequential → Tractatus → Debug:
- Sequential: Plan implementation
- Tractatus: Structure build approach
- Debug: Identify build problems

Circle 6 (Validate) - Sequential → Tractatus → Debug:
- Sequential: Verify auth solution
- Tractatus: Validate logic
- Debug: Track test results

Circle 7 (Integrate) - Sequential → Tractatus → Debug:
- Sequential: Integrate components
- Tractatus: Ensure system unity
- Debug: Final issue check

[thinking-review-expert validates all circles]

Output:
### Overall Assessment
- Quality Score: 91/100
- Status: excellent
- Recommendation: proceed

### All Circles Passed ✓
- Tool Rotation: CORRECT (T→S→D for all circles)
- Depth: Sufficient (8+ thoughts per circle)
- Quality: High across all dimensions
```

## Example 3: Manual Skill Invocation

Explicitly invoke thinking-review-expert:

```
User: "Use thinking-review-expert to validate my Circle 2 Research:
1. T→S→D rotation (Tractatus → Sequential → Debug) 
2. Quality of cognitive reasoning
3. Proper use of thinking MCPs
4. Overall thinking methodology score
5. Research depth and comprehensiveness"

[thinking-review-expert processes validation request]

Output:
## Circle 2 Research Validation

### Tool Rotation ✓
- Correct pattern: Tractatus → Sequential → Debug (for Circle 2)
- All three tools utilized
- Proper sequence maintained

### Quality Assessment
- Cognitive Reasoning: 85/100
- Research Depth: 82/100
- Comprehensiveness: 80/100
- Overall Score: 82/100

### Findings
**P1 - High Priority:**
- Missing alternative perspectives on research problem
- Suggestion: Explore at least 3 different sources

**P2 - Medium Priority:**
- Could benefit from deeper analysis of key concepts
- Suggestion: Use tractatus-thinking for concept decomposition

### Recommendation
PROCEED with minor improvements suggested
```

## Example 4: Integration with Code Review

```
User: "Review both my thinking process and the resulting code"

[Uses 7-circle thinking for architecture decision]

[thinking-review-expert validates thinking]

[code-review-expert validates code]

Output:
## Combined Review

### Thinking Review (thinking-review-expert)
- Quality Score: 87/100
- Status: good
- Tool Rotation: CORRECT

### Code Review (code-review-expert)
- Overall: APPROVE
- Issues: 2 P2, 1 P3
- SOLID Principles: Followed
- Security: No concerns

### Integration Assessment
The thinking process directly informed good code quality:
- Architecture decisions justified
- Trade-offs evaluated
- Implementation follows design

### Final Recommendation
APPROVE with minor improvements
```

## Example 5: Troubleshooting Failed Validation

```
User: "My thinking validation failed with P0 issues"

[thinking-review-expert analyzes]

Output:
## Critical Issues Found (P0)

### Issue 1: Circular Reasoning
**Location**: Circle 3, Thought 5
**Description**: Thought references itself as justification
**Impact**: Invalid logical conclusion
**Fix**: Break circular reference by adding external evidence

### Issue 2: Premature Termination
**Location**: Circle 5, Thought 3
**Description**: Build circle stopped after 3 thoughts (minimum 8)
**Impact**: Incomplete implementation planning
**Fix**: Continue build analysis with at least 5 more thoughts

### Action Required
MUST fix all P0 issues before proceeding
```

## Example 6: CLI Usage

```bash
# Validate thinking session from file
npx thinking-review-expert validate --session ./thinking-session.json

# Specify output format
npx thinking-review-expert validate -s ./session.json -o html

# Set custom quality threshold
npx thinking-review-expert validate -s ./session.json -t 85

# Verbose output
npx thinking-review-expert validate -s ./session.json -v

# Save report to file
npx thinking-review-expert validate -s ./session.json --output ./report.md

# CI/CD mode (fail on issues)
npx thinking-review-expert validate -s ./session.json --ci

# Full example with all options
npx thinking-review-expert validate \
  --session ./thinking-session.json \
  --output ./reports/validation-report.html \
  --threshold 90 \
  --format html \
  --verbose \
  --ci
```

## Example 7: JavaScript API

```javascript
import { ThinkingReviewExpert } from 'thinking-review-expert';

// Create reviewer with custom config
const reviewer = new ThinkingReviewExpert({
  qualityThresholds: {
    minimumScore: 85,
    maxP0Issues: 0,
    maxP1Issues: 1
  },
  reporting: {
    format: 'detailed',
    includeSuggestions: true
  }
});

// Validate thinking session
const session = loadThinkingSession('./session.json');
const result = await reviewer.validate(session);

// Check results
if (result.overallAssessment.qualityScore >= 85) {
  console.log('Quality threshold met!');
} else {
  console.log('Score below threshold:', result.overallAssessment.qualityScore);
}

// Access per-circle analysis
result.perCircleAnalysis.forEach(circle => {
  console.log(`Circle ${circle.circle}: ${circle.score}/100`);
  if (circle.issues.length > 0) {
    console.log('Issues:', circle.issues);
  }
});

// Get suggestions
if (result.issueReport.P0.length > 0) {
  console.error('Critical issues found:');
  result.issueReport.P0.forEach(issue => {
    console.error(`- ${issue.description}`);
    console.error(`  Suggestion: ${issue.suggestion}`);
  });
}
```

## Example 8: Webhook Integration

```javascript
import { ThinkingReviewExpert } from 'thinking-review-expert';

const reviewer = new ThinkingReviewExpert({
  integration: {
    webhook: {
      enabled: true,
      url: 'https://your-server.com/webhook',
      events: ['review_complete', 'quality_gate_failed']
    }
  }
});

// When validation completes, webhook fires:
// POST https://your-server.com/webhook
// Content-Type: application/json
// {
//   "eventType": "review_complete",
//   "timestamp": "2024-01-15T10:30:00Z",
//   "sessionId": "abc-123",
//   "data": {
//     "qualityScore": 87,
//     "status": "passed",
//     "recommendation": "proceed"
//   }
// }
```

## Example 9: Batch Validation

```bash
# Validate multiple thinking sessions
npx thinking-review-expert batch ./thinking-sessions/

# Output:
# Processing 5 sessions...
# 
# session-1.json: PASSED (87/100)
# session-2.json: FAILED (72/100) - below threshold
# session-3.json: PASSED (91/100)
# session-4.json: PASSED (83/100)
# session-5.json: FAILED (68/100) - P0 issues found
# 
# Summary: 3 passed, 2 failed
# Report saved to: ./batch-report.json
```

## Example 10: Custom Configuration Profile

```javascript
import { ThinkingReviewExpert } from 'thinking-review-expert';

// Development profile - lenient thresholds
const devReviewer = new ThinkingReviewExpert({
  profile: 'development',
  qualityThresholds: {
    minimumScore: 70,
    maxP1Issues: 5
  },
  reporting: {
    format: 'detailed',
    includeExamples: true
  }
});

// Production profile - strict thresholds
const prodReviewer = new ThinkingReviewExpert({
  profile: 'production',
  qualityThresholds: {
    minimumScore: 90,
    maxP0Issues: 0,
    maxP1Issues: 0
  },
  reporting: {
    format: 'normal',
    includeSuggestions: false
  },
  integration: {
    webhook: {
      enabled: true,
      url: process.env.WEBHOOK_URL
    }
  }
});

// Use appropriate reviewer based on environment
const reviewer = process.env.NODE_ENV === 'production' 
  ? prodReviewer 
  : devReviewer;

const result = await reviewer.validate(session);
```

## Real-World Scenarios

### Scenario 1: Architecture Decision

```
"Design microservices architecture for e-commerce platform"

[7-circle thinking process]
- Vision: Define architecture goals
- Research: Study microservices patterns
- Structure: Design service boundaries
- Design: Plan API contracts
- Build: Implementation strategy
- Validate: Proof of concept
- Integrate: System integration

[Validation result: 94/100 - excellent]
- Tool rotation correct
- All circles complete
- Deep analysis (10+ thoughts per circle)
```

### Scenario 2: Debug Session

```
"Debug performance issue in database queries"

[7-circle thinking process]
- Vision: Identify performance problem
- Research: Query optimization techniques
- Structure: Analyze query structure
- Design: Optimization strategy
- Build: Implement optimizations
- Validate: Performance testing
- Integrate: Deploy to production

[Validation result: 78/100 - needs improvement]
- Issue: Circle 2 insufficient research
- Fix: Add more research on indexing strategies
```

### Scenario 3: Feature Implementation

```
"Implement user notification system"

[7-circle thinking process]
...

[Validation result: 89/100 - good]
- Minor issues in Circle 4 (design trade-offs)
- Suggestion: Consider alternative notification channels
```

## Next Steps

- [Configuration](Configuration) - Customize behavior
- [API Reference](API-Reference) - Full API documentation
- [Troubleshooting](Troubleshooting) - Common issues
