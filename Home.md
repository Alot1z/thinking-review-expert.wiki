# Thinking Review Expert

[![npm version](https://badge.fury.io/js/thinking-review-expert.svg)](https://www.npmjs.com/package/thinking-review-expert)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

**Expert validation for 7-circle sacred thinking flows and cognitive processes.**

## Overview

`thinking-review-expert` is a comprehensive skill that automatically validates and reviews cognitive processes using the 7-Circle Sacred Thinking methodology. It provides structured analysis of thinking flows, ensuring quality, logical coherence, and proper tool rotation.

### Key Features

- **Automatic Validation**: Triggers when any thinking MCP tool is used
- **7-Circle Compliance**: Validates all 7 circles of sacred thinking
- **Quality Gates**: Ensures 80+ quality score before proceeding
- **Severity Classification**: P0-P3 issue prioritization
- **Comprehensive Checklists**: Reference-based validation system

## Quick Start

```bash
# Install via npm
npm install -g thinking-review-expert

# Or install as a Claude skill
npx skill-install thinking-review-expert
```

## Tool Rotation (T→S→D)

**Every Circle**: Sequential (T) → Tractatus (S) → Debug (D)

This provides consistent cognitive enhancement across all 7 circles:

| Circle | Sequential | Tractatus | Debug |
|--------|------------|-----------|-------|
| 1 Vision | Intent extraction | Logical structure | Problem definition |
| 2 Research | Information gathering | Concept analysis | Research tracking |
| 3 Structure | Task breakdown | Architecture | Structure issues |
| 4 Design | Solution planning | Design logic | Design bugs |
| 5 Build | Implementation | Build structure | Build problems |
| 6 Validate | Verification | Validation logic | Test tracking |
| 7 Integrate | Integration | System unity | Final issues |

## Documentation

- [Installation Guide](Installation) - Setup and configuration
- [Usage Guide](Usage) - How to use the skill
- [API Reference](API-Reference) - Complete API documentation
- [Configuration](Configuration) - Configuration options
- [Examples](Examples) - Usage examples
- [Troubleshooting](Troubleshooting) - Common issues and solutions
- [Contributing](Contributing) - Contributing guidelines
- [Changelog](Changelog) - Version history

## Core Thinking MCP Servers

This skill integrates with these cognitive enhancement MCP servers:

- **sequential-thinking**: Step-by-step systematic reasoning
- **tractatus-thinking**: Logical concept analysis based on Wittgenstein
- **debug-thinking**: Graph-based debugging knowledge management
- **context7**: [Upstash Context7](https://github.com/upstash/context7) - Documentation retrieval
- **deepwiki**: [DeepWiki](https://docs.devin.ai/work-with-devin/deepwiki) - GitHub repository research

## License

MIT © 2024 Alot1z

---

**Version**: 6.0.6  
**Repository**: [https://github.com/Alot1z/thinking-review-expert](https://github.com/Alot1z/thinking-review-expert)
