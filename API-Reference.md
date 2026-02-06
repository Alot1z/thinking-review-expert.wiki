# API Reference

## Overview

The `thinking-review-expert` skill provides a structured API for validating 7-circle sacred thinking flows. This reference documents all validation stages, output formats, and configuration options.

## Validation Stages

### Stage 1: Preflight Context

Gathers initial thinking context:

```typescript
interface PreflightContext {
  thinkingMCPs: ('sequential-thinking' | 'tractatus-thinking' | 'debug-thinking')[];
  cycleCount: number;
  intendedPurpose: string;
  task: string;
  sessionId?: string;
}
```

**Commands**:
- Identify thinking tool type
- Count thought cycles
- Extract session IDs

### Stage 2: 7-Circle Compliance Check

Validates all 7 circles:

```typescript
interface CircleCompliance {
  circle: 1 | 2 | 3 | 4 | 5 | 6 | 7;
  circleName: string;
  checks: CircleCheck[];
  passed: boolean;
  issues: Issue[];
}

interface CircleCheck {
  check: string;
  passed: boolean;
  description: string;
}
```

**Checks by Circle**:

| Circle | Checks |
|--------|--------|
| 1 Vision | Purpose defined, intent extracted |
| 2 Research | Information gathered, perspectives considered |
| 3 Structure | Architecture designed, components organized |
| 4 Design | Design decisions justified, trade-offs evaluated |
| 5 Build | Implementation planned, integration considered |
| 6 Validate | Quality checks defined, approach validated |
| 7 Integrate | Components integrated, system unified |

### Stage 3: Logical Structure Analysis

```typescript
interface LogicalStructure {
  atomicDecomposition: {
    complete: boolean;
    score: number;
  };
  sequentialProgression: {
    coherent: boolean;
    score: number;
  };
  problemSolutionTracking: {
    tracked: boolean;
    score: number;
  };
  overallCoherence: number;
}
```

### Stage 4: Depth & Quality Scan

```typescript
interface DepthQualityMetrics {
  totalThoughts: number;
  averagePerCircle: number;
  depthScore: number; // 0-100
  qualityScore: number; // 0-100
  insightsMeaningful: boolean;
  analysisComprehensive: boolean;
  conclusionsJustified: boolean;
}
```

**Metrics**:
- Target: 8+ thoughts per circle
- Depth score: 0-100
- Quality score: 0-100

### Stage 5: Tool Rotation Validation

```typescript
interface ToolRotation {
  pattern: 'T→S→D';
  correct: boolean;
  toolsUsed: {
    sequential: boolean;
    tractatus: boolean;
    debug: boolean;
  };
  sequence: string[];
}
```

**Required Pattern**: Sequential → Tractatus → Debug

### Stage 6: Enhancement Opportunities

```typescript
interface EnhancementOpportunity {
  category: 'critical' | 'quality' | 'optional';
  description: string;
  priority: 'P0' | 'P1' | 'P2' | 'P3';
  suggestion: string;
}

interface EnhancementAnalysis {
  criticalGaps: EnhancementOpportunity[];
  qualityImprovements: EnhancementOpportunity[];
  optionalEnhancements: EnhancementOpportunity[];
}
```

### Stage 7: Output Format

```typescript
interface ThinkingReviewReport {
  sessionInfo: SessionInfo;
  overallAssessment: OverallAssessment;
  severityBreakdown: SeverityBreakdown;
  perCircleAnalysis: PerCircleAnalysis[];
  issueReport: IssueReport;
  enhancementGuide: EnhancementGuide;
  nextSteps: NextSteps;
}

interface SessionInfo {
  agent: string;
  task: string;
  reviewTime: string;
  timestamp: string;
}

interface OverallAssessment {
  qualityScore: number; // 0-100
  status: 'excellent' | 'good' | 'acceptable' | 'needs-improvement';
  recommendation: 'proceed' | 'rethink' | 'redo';
}

interface SeverityBreakdown {
  P0: number;
  P1: number;
  P2: number;
  P3: number;
}

interface PerCircleAnalysis {
  circle: number;
  circleName: string;
  score: number;
  status: 'pass' | 'fail';
  thoughtCycles: number;
  strengths: string[];
  issues: Issue[];
  recommendations: string[];
}

interface Issue {
  severity: 'P0' | 'P1' | 'P2' | 'P3';
  category: string;
  description: string;
  suggestion: string;
}

interface IssueReport {
  P0: Issue[];
  P1: Issue[];
  P2: Issue[];
  P3: Issue[];
}

interface EnhancementGuide {
  whereDeeper: string[];
  missingConnections: string[];
  alternativePerspectives: string[];
  integrationImprovements: string[];
  nextTimeAdjustments: string[];
}

interface NextSteps {
  foundIssues: number;
  breakdown: string;
  options: string[];
  howToProceed: string;
}
```

## Severity Classification

```typescript
enum Severity {
  P0 = 'Critical',     // MUST fix immediately
  P1 = 'High',         // SHOULD fix before proceeding
  P2 = 'Medium',       // CONSIDER fixing for quality
  P3 = 'Low'           // OPTIONAL enhancement
}

interface IssueSeverity {
  level: Severity;
  description: string;
  actionRequired: string;
  examples: string[];
}
```

## Quality Gates

```typescript
interface QualityGates {
  minimumScore: number;      // Default: 80
  maxP0Issues: number;       // Default: 0
  maxP1Issues: number;       // Default: 2
  toolRotationCorrect: boolean;
  allCirclesComplete: boolean;
}

interface GateResult {
  passed: boolean;
  score: number;
  violations: string[];
  canProceed: boolean;
}
```

## Integration API

### Automatic Trigger Points

```typescript
interface TriggerPoint {
  type: 'after_sequential' | 'after_tractatus' | 'after_debug' | 
         'after_full_7circle' | 'thinking_mode_active';
  condition: () => boolean;
  action: 'review' | 'monitor' | 'validate';
}

const triggerPoints: TriggerPoint[] = [
  {
    type: 'after_sequential',
    condition: () => sequentialThinkingUsed(),
    action: 'review'
  },
  {
    type: 'after_tractatus',
    condition: () => tractatusThinkingUsed(),
    action: 'review'
  },
  {
    type: 'after_debug',
    condition: () => debugThinkingUsed(),
    action: 'review'
  },
  {
    type: 'after_full_7circle',
    condition: () => all7CirclesComplete(),
    action: 'validate'
  },
  {
    type: 'thinking_mode_active',
    condition: () => thinkingModeActive(),
    action: 'monitor'
  }
];
```

## Configuration API

```typescript
interface ThinkingReviewConfig {
  qualityThresholds: QualityThresholds;
  toolRotation: ToolRotationConfig;
  reporting: ReportingConfig;
  integration: IntegrationConfig;
}

interface QualityThresholds {
  minimumScore: number;
  maxP0Issues: number;
  maxP1Issues: number;
  maxP2Issues: number;
  requireAllCircles: boolean;
}

interface ToolRotationConfig {
  pattern: 'T→S→D';
  requireAllTools: boolean;
  strictOrder: boolean;
}

interface ReportingConfig {
  format: 'json' | 'markdown' | 'html';
  verbosity: 'minimal' | 'normal' | 'detailed';
  includeSuggestions: boolean;
  includeExamples: boolean;
}

interface IntegrationConfig {
  autoActivate: boolean;
  triggerPoints: string[];
  callbackUrl?: string;
  webhookEnabled: boolean;
}
```

## CLI API

```bash
# Validate thinking session
npx thinking-review-expert validate [options]

# Options:
  --session, -s     Path to thinking session file
  --output, -o      Output format (json|markdown|html)
  --threshold, -t   Minimum quality score (default: 80)
  --verbose, -v     Detailed output
  --help, -h        Show help

# Examples:
npx thinking-review-expert validate --session ./thinking.json
npx thinking-review-expert validate -s ./session.json -t 85 -v
```

## JavaScript API

```javascript
import { ThinkingReviewExpert } from 'thinking-review-expert';

// Create reviewer instance
const reviewer = new ThinkingReviewExpert({
  qualityThresholds: {
    minimumScore: 80,
    maxP0Issues: 0,
    maxP1Issues: 2
  },
  reporting: {
    format: 'json',
    verbosity: 'detailed'
  }
});

// Validate thinking session
const result = await reviewer.validate(thinkingSession);

console.log(result.overallAssessment);
// {
//   qualityScore: 87,
//   status: 'good',
//   recommendation: 'proceed'
// }

// Get per-circle analysis
result.perCircleAnalysis.forEach(circle => {
  console.log(`Circle ${circle.circle}: ${circle.score}/100`);
});
```

## TypeScript Types

```typescript
// Main types exported from package
export type {
  ThinkingReviewReport,
  PreflightContext,
  CircleCompliance,
  LogicalStructure,
  DepthQualityMetrics,
  ToolRotation,
  EnhancementOpportunity,
  Issue,
  Severity,
  QualityGates,
  GateResult,
  ThinkingReviewConfig
};

// Main class
export class ThinkingReviewExpert {
  constructor(config?: ThinkingReviewConfig);
  validate(session: ThinkingSession): Promise<ThinkingReviewReport>;
  reviewThinking(thinking: ThinkingData): ReviewResult;
  checkCompliance(circles: CircleData[]): ComplianceResult;
}

// Utility functions
export function calculateQualityScore(metrics: DepthQualityMetrics): number;
export function classifyIssue(issue: IssueData): Severity;
export function validateToolRotation(tools: string[]): boolean;
```

## Error Handling

```typescript
interface ReviewError extends Error {
  code: string;
  stage: string;
  details: any;
}

type ErrorCode = 
  | 'INVALID_SESSION'
  | 'MISSING_CIRCLES'
  | 'WRONG_TOOL_ROTATION'
  | 'QUALITY_GATE_FAILED'
  | 'P0_ISSUES_FOUND';

try {
  const result = await reviewer.validate(session);
} catch (error) {
  if (error.code === 'P0_ISSUES_FOUND') {
    console.error('Critical issues found:', error.details);
  }
}
```

## Webhook Integration

```typescript
interface WebhookPayload {
  eventType: 'review_complete' | 'quality_gate_failed' | 'issue_found';
  timestamp: string;
  sessionId: string;
  data: any;
}

// Configure webhook
const reviewer = new ThinkingReviewExpert({
  integration: {
    webhookEnabled: true,
    callbackUrl: 'https://your-server.com/webhook'
  }
});

// Webhook payload example
{
  "eventType": "review_complete",
  "timestamp": "2024-01-15T10:30:00Z",
  "sessionId": "abc-123",
  "data": {
    "qualityScore": 87,
    "status": "passed"
  }
}
```

## Next Steps

- [Configuration](Configuration) - Advanced configuration options
- [Examples](Examples) - Code examples and usage patterns
- [Troubleshooting](Troubleshooting) - Common issues and solutions
