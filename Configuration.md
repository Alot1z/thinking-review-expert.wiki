# Configuration

## Overview

`thinking-review-expert` can be configured through multiple methods depending on your use case. This guide covers all configuration options.

## Configuration File Location

The main configuration file is located at:
- **Windows**: `C:\Users\{username}\.claude\skills\thinking-review-expert\SKILL.md`
- **macOS/Linux**: `~/.claude/skills/thinking-review-expert/SKILL.md`

## Configuration Options

### Quality Thresholds

Control the minimum acceptable quality scores:

```yaml
quality_thresholds:
  minimum_score: 80          # Minimum quality score (0-100)
  max_p0_issues: 0          # Maximum critical issues allowed
  max_p1_issues: 2          # Maximum high priority issues
  max_p2_issues: 10         # Maximum medium priority issues
  require_all_circles: true # Require all 7 circles to pass
```

### Tool Rotation

Configure tool rotation validation:

```yaml
tool_rotation:
  pattern: "T→S→D"          # Sequential → Tractatus → Debug
  require_all_tools: true   # All three tools must be used
  strict_order: true        # Tools must be in correct order
  validate_per_circle: true # Validate rotation for each circle
```

### Reporting

Control output format and verbosity:

```yaml
reporting:
  format: "detailed"        # minimal | normal | detailed
  include_suggestions: true # Include improvement suggestions
  include_examples: true    # Include usage examples
  output_format: "markdown" # json | markdown | html
  save_to_file: false      # Save reports to file
  output_directory: "./reports"
```

### Integration

Configure automatic activation:

```yaml
integration:
  auto_activate: true                    # Auto-activate on thinking MCP use
  trigger_points:
    - "after_sequential"                 # After sequential-thinking
    - "after_tractatus"                 # After tractatus-thinking
    - "after_debug"                     # After debug-thinking
    - "after_full_7circle"              # After complete 7-circle flow
    - "thinking_mode_active"            # When thinking mode is active
  
  webhook:
    enabled: false
    url: "https://your-server.com/webhook"
    events:
      - "review_complete"
      - "quality_gate_failed"
      - "issue_found"
  
  callback:
    enabled: false
    function_name: null
```

### Advanced Settings

Advanced configuration options:

```yaml
advanced:
  # Caching
  cache_results: true
  cache_ttl: 3600  # seconds
  
  # Performance
  max_thought_cycles: 100
  validation_timeout: 30000  # milliseconds
  
  # Debugging
  debug_mode: false
  log_level: "info"  # debug | info | warn | error
  log_to_file: false
  log_file: "./thinking-review.log"
  
  # Experimental
  enable_ml_scoring: false
  use_llm_for_suggestions: false
```

## Claude Configuration

Add to your `~/.claude.json`:

```json
{
  "skills": [
    "thinking-review-expert"
  ],
  "skillSettings": {
    "thinking-review-expert": {
      "quality_thresholds": {
        "minimum_score": 85,
        "max_p0_issues": 0,
        "max_p1_issues": 1
      },
      "tool_rotation": {
        "strict_order": true
      },
      "reporting": {
        "format": "detailed",
        "include_suggestions": true
      }
    }
  }
}
```

## Environment Variables

Configure via environment variables:

```bash
# Quality thresholds
export THINKING_REVIEW_MIN_SCORE=80
export THINKING_REVIEW_MAX_P0=0
export THINKING_REVIEW_MAX_P1=2

# Tool rotation
export THINKING_REVIEW_STRICT_ORDER=true

# Reporting
export THINKING_REVIEW_FORMAT=detailed
export THINKING_REVIEW_OUTPUT=markdown

# Integration
export THINKING_REVIEW_WEBHOOK_URL=https://your-server.com/webhook
export THINKING_REVIEW_WEBHOOK_ENABLED=true

# Advanced
export THINKING_REVIEW_DEBUG=false
export THINKING_REVIEW_LOG_LEVEL=info
export THINKING_REVIEW_CACHE_ENABLED=true
```

## Programmatic Configuration

### JavaScript/TypeScript

```javascript
import { ThinkingReviewExpert } from 'thinking-review-expert';

const reviewer = new ThinkingReviewExpert({
  qualityThresholds: {
    minimumScore: 85,
    maxP0Issues: 0,
    maxP1Issues: 1,
    maxP2Issues: 5,
    requireAllCircles: true
  },
  toolRotation: {
    pattern: 'T→S→D',
    requireAllTools: true,
    strictOrder: true,
    validatePerCircle: true
  },
  reporting: {
    format: 'detailed',
    includeSuggestions: true,
    includeExamples: true,
    outputFormat: 'json'
  },
  integration: {
    autoActivate: true,
    triggerPoints: [
      'after_sequential',
      'after_tractatus',
      'after_debug'
    ],
    webhook: {
      enabled: false,
      url: '',
      events: ['review_complete']
    }
  }
});
```

### Python

```python
from thinking_review_expert import ThinkingReviewer

config = {
    "quality_thresholds": {
        "minimum_score": 85,
        "max_p0_issues": 0,
        "max_p1_issues": 1
    },
    "tool_rotation": {
        "pattern": "T→S→D",
        "strict_order": True
    },
    "reporting": {
        "format": "detailed",
        "include_suggestions": True
    }
}

reviewer = ThinkingReviewer(config)
```

### Go

```go
package main

import (
    "github.com/alot1z/thinking-review-expert-go"
)

func main() {
    config := thinkingreview.Config{
        QualityThresholds: thinkingreview.QualityThresholds{
            MinimumScore: 85,
            MaxP0Issues:  0,
            MaxP1Issues:  1,
        },
        ToolRotation: thinkingreview.ToolRotation{
            Pattern:     "T→S→D",
            StrictOrder: true,
        },
        Reporting: thinkingreview.Reporting{
            Format:             "detailed",
            IncludeSuggestions: true,
        },
    }
    
    reviewer := thinkingreview.NewReviewer(config)
}
```

## Configuration Profiles

Create different profiles for different use cases:

### Development Profile

```yaml
profile: development
quality_thresholds:
  minimum_score: 70        # Lower threshold for iteration
  max_p1_issues: 5         # Allow more issues during development
reporting:
  format: "detailed"        # More details for development
  include_suggestions: true
  include_examples: true
integration:
  auto_activate: true
  webhook:
    enabled: false
```

### Production Profile

```yaml
profile: production
quality_thresholds:
  minimum_score: 90        # Higher threshold for production
  max_p0_issues: 0
  max_p1_issues: 0
reporting:
  format: "normal"         # Concise output
  include_suggestions: false
integration:
  auto_activate: true
  webhook:
    enabled: true
    url: "https://your-server.com/webhook"
```

### CI/CD Profile

```yaml
profile: ci
quality_thresholds:
  minimum_score: 85
  max_p0_issues: 0
reporting:
  format: "json"           # Machine-readable for CI
  save_to_file: true
  output_directory: "./reports"
integration:
  auto_activate: true
  exit_on_failure: true    # Fail CI on validation failure
```

## Switching Profiles

```bash
# Set profile via environment
export THINKING_REVIEW_PROFILE=production

# Or via CLI flag
npx thinking-review-expert validate --profile production

# Or programmatically
const reviewer = new ThinkingReviewExpert({
  profile: 'production'
});
```

## Validation Rules

Customize validation rules:

```yaml
validation_rules:
  # Circle-specific rules
  circle_1_vision:
    require_intent: true
    require_purpose: true
    min_thoughts: 5
  
  circle_2_research:
    require_sources: true
    require_perspectives: true
    min_thoughts: 8
  
  circle_3_structure:
    require_architecture: true
    require_components: true
    min_thoughts: 8
  
  circle_4_design:
    require_justification: true
    require_trade_offs: true
    min_thoughts: 8
  
  circle_5_build:
    require_implementation: true
    require_integration: true
    min_thoughts: 8
  
  circle_6_validate:
    require_quality_checks: true
    require_validation: true
    min_thoughts: 8
  
  circle_7_integrate:
    require_integration: true
    require_unity: true
    min_thoughts: 8
```

## Custom Checklists

Add custom validation checklists:

```yaml
custom_checklists:
  my_project_checks:
    - check: "API design documented"
      severity: "P1"
      circle: 4
    
    - check: "Tests included"
      severity: "P1"
      circle: 6
    
    - check: "Documentation updated"
      severity: "P2"
      circle: 7
```

## Troubleshooting Configuration

### Issue: Configuration Not Loading

**Symptoms**: Default values being used instead of configured values

**Solutions**:
1. Verify file path is correct
2. Check YAML/JSON syntax
3. Ensure file permissions allow reading
4. Check for typos in configuration keys

### Issue: Webhook Not Firing

**Symptoms**: No webhook callbacks received

**Solutions**:
1. Verify webhook URL is accessible
2. Check webhook enabled setting
3. Verify network connectivity
4. Check webhook payload format

### Issue: Quality Score Inconsistent

**Symptoms**: Same session gets different scores

**Solutions**:
1. Clear cache
2. Verify configuration consistency
3. Check for random factors in scoring
4. Ensure deterministic validation

## Next Steps

- [Examples](Examples) - See configuration in action
- [API Reference](API-Reference) - Full configuration API
- [Troubleshooting](Troubleshooting) - Common issues
