# Contributing

## Contributing to thinking-review-expert

We welcome contributions from the community! This guide will help you get started.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [How to Contribute](#how-to-contribute)
- [Development Setup](#development-setup)
- [Project Structure](#project-structure)
- [Pull Request Process](#pull-request-process)
- [Coding Standards](#coding-standards)
- [Testing](#testing)
- [Documentation](#documentation)

## Code of Conduct

- Be respectful and inclusive
- Provide constructive feedback
- Focus on what is best for the community
- Show empathy towards other community members

## How to Contribute

### Reporting Bugs

1. Check existing issues first
2. Create a bug report with:
   - Title and description
   - Steps to reproduce
   - Expected behavior
   - Actual behavior
   - Environment details
   - Screenshots/logs if applicable

### Suggesting Enhancements

1. Check existing feature requests
2. Explain the enhancement rationale
3. Provide use cases
4. Consider implementation complexity

### Submitting Pull Requests

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests
5. Update documentation
6. Submit pull request

## Development Setup

### Prerequisites

- Node.js 18+
- Git
- Claude Code CLI (for testing)

### Fork and Clone

```bash
# Fork the repository on GitHub
# Then clone your fork
git clone https://github.com/YOUR_USERNAME/thinking-review-expert.git
cd thinking-review-expert

# Add upstream remote
git remote add upstream https://github.com/Alot1z/thinking-review-expert.git
```

### Install Dependencies

```bash
npm install
```

### Development Mode

```bash
# Watch for changes
npm run dev

# Run tests in watch mode
npm run test:watch

# Lint code
npm run lint

# Format code
npm run format
```

## Project Structure

```
thinking-review-expert/
├── SKILL.md                 # Main skill file
├── package.json            # Package configuration
├── README.md               # Project documentation
├── references/             # Reference documentation
│   ├── 7circle-checklist.md
│   ├── logical-structure-checklist.md
│   ├── depth-quality-checklist.md
│   └── enhancement-plan.md
├── src/                    # Source code (if applicable)
│   ├── validators/
│   ├── reporters/
│   └── utils/
├── tests/                  # Test files
│   ├── unit/
│   └── integration/
└── wiki/                   # Wiki documentation
```

## Pull Request Process

### 1. Create Branch

```bash
git checkout -b feature/your-feature-name
# or
git checkout -b fix/your-bug-fix
```

### 2. Make Changes

- Write clean, readable code
- Follow coding standards
- Add tests for new features
- Update documentation

### 3. Test Changes

```bash
# Run all tests
npm test

# Run linting
npm run lint

# Run type checking (if applicable)
npm run type-check
```

### 4. Commit Changes

```bash
git add .
git commit -m "feat: add new validation rule

- Add validation for custom checklists
- Include tests
- Update documentation

Closes #123"
```

### 5. Push and Create PR

```bash
git push origin feature/your-feature-name
```

Then create a pull request on GitHub.

### PR Description Template

```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Testing
- [ ] Unit tests added/updated
- [ ] Integration tests added/updated
- [ ] Manual testing completed

## Checklist
- [ ] Code follows style guidelines
- [ ] Self-review completed
- [ ] Documentation updated
- [ ] No new warnings generated
- [ ] Tests pass locally
- [ ] Added tests for changes
```

## Coding Standards

### JavaScript/TypeScript

- Use 2 spaces for indentation
- Use semicolons
- Use single quotes for strings
- Prefer const over let
- Use arrow functions
- Add JSDoc comments for functions

```javascript
// Good
const validateCircle = (circle) => {
  // Validate circle logic
  return isValid;
};

// Bad
function validateCircle(circle) {
  // Validate circle logic
  return isValid;
}
```

### YAML/Markdown

- Use 2 spaces for indentation
- Wrap lines at 80 characters
- Use consistent header levels
- Add blank lines between sections

### Naming Conventions

- Files: kebab-case (`my-validator.js`)
- Variables: camelCase (`myVariable`)
- Constants: UPPER_SNAKE_CASE (`MAX_SCORE`)
- Classes: PascalCase (`MyValidator`)
- Functions: camelCase (`validateCircle`)

## Testing

### Unit Tests

```javascript
import { validateCircle } from '../src/validators';

describe('validateCircle', () => {
  it('should pass valid circle', () => {
    const circle = createValidCircle();
    const result = validateCircle(circle);
    expect(result.passed).toBe(true);
  });

  it('should fail invalid circle', () => {
    const circle = createInvalidCircle();
    const result = validateCircle(circle);
    expect(result.passed).toBe(false);
    expect(result.issues).toHaveLength(1);
  });
});
```

### Integration Tests

```javascript
import { ThinkingReviewExpert } from '../src';

describe('ThinkingReviewExpert', () => {
  it('should validate complete 7-circle session', async () => {
    const session = createCompleteSession();
    const reviewer = new ThinkingReviewExpert();
    const result = await reviewer.validate(session);
    
    expect(result.overallAssessment.qualityScore).toBeGreaterThanOrEqual(80);
    expect(result.perCircleAnalysis).toHaveLength(7);
  });
});
```

### Running Tests

```bash
# All tests
npm test

# Unit tests only
npm run test:unit

# Integration tests only
npm run test:integration

# Coverage report
npm run test:coverage
```

## Documentation

### Code Documentation

Use JSDoc for JavaScript:

```javascript
/**
 * Validates a single thinking circle
 * @param {CircleData} circle - The circle to validate
 * @param {ValidationOptions} options - Validation options
 * @returns {ValidationResult} Validation result with score and issues
 * @example
 * const result = validateCircle(circleData, { strictMode: true });
 */
const validateCircle = (circle, options = {}) => {
  // Implementation
};
```

### README Documentation

- Update README.md for user-facing changes
- Update CHANGELOG.md for version changes
- Update wiki for conceptual changes

### Wiki Documentation

- Update relevant wiki pages
- Add examples for new features
- Update API reference for new functions

## Release Process

Maintainers follow this process for releases:

1. Update version in package.json
2. Update CHANGELOG.md
3. Create git tag
4. Publish to npm
5. Create GitHub release

```bash
npm version patch|minor|major
npm run changelog
git commit -m "chore: release v{version}"
git tag v{version}
git push && git push --tags
npm publish
```

## Community Guidelines

### Discussion Etiquette

- Stay on topic
- Be concise and clear
- Use GitHub issues for bugs/features
- Use Discussions for questions

### Review Process

- Maintainers will review PRs within 7 days
- Provide constructive feedback
- Help iterate on solutions
- Appreciate all contributions

### Recognition

Contributors will be:
- Listed in CONTRIBUTORS.md
- Mentioned in release notes
- Credited in related documentation

## Getting Help

- GitHub Issues: Bug reports and feature requests
- GitHub Discussions: Questions and ideas
- Discord: Real-time chat (if available)

## License

By contributing, you agree that your contributions will be licensed under the MIT License.

## Additional Resources

- [GitHub Flow](https://guides.github.com/introduction/flow/)
- [Angular Convention](https://github.com/angular/angular/blob/master/CONTRIBUTING.md)
- [Semantic Commits](https://www.conventionalcommits.org/)

---

Thank you for contributing to `thinking-review-expert`!
