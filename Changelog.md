# Changelog

All notable changes to `thinking-review-expert` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [6.0.6] - 2024-01-15

### Changed
- Update context7 link to correct repository (github.com/upstash/context7)
- Update deepwiki link to correct documentation (docs.devin.ai/work-with-devin/deepwiki)
- Simplify tool rotation description (remove mermaid diagram, use plain text)

### Fixed
- Fix broken context7 repository reference
- Fix broken deepwiki documentation reference

---

## [6.0.5] - 2024-01-15

### Added
- Add comprehensive wiki documentation
- Add installation guide
- Add usage guide with examples
- Add API reference documentation
- Add configuration guide
- Add troubleshooting guide
- Add contributing guidelines

---

## [6.0.4] - 2024-01-14

### Changed
- Update SKILL.md with improved prompt structure
- Enhance reference documentation organization

### Fixed
- Fix validation logic for tool rotation patterns
- Fix quality score calculation edge cases

---

## [6.0.3] - 2024-01-13

### Added
- Add support for custom validation profiles
- Add webhook integration support
- Add batch validation CLI command

### Changed
- Improve error messages for clarity
- Enhance validation report formatting

---

## [6.0.2] - 2024-01-12

### Fixed
- Fix P0 issue detection for circular reasoning
- Fix tool rotation validation for all 7 circles
- Fix quality threshold enforcement

### Changed
- Update 7-circle compliance checklist
- Improve depth & quality scan metrics

---

## [6.0.1] - 2024-01-11

### Fixed
- Fix automatic activation trigger points
- Fix integration with thinking MCP servers
- Fix validation report JSON structure

### Changed
- Improve documentation quality
- Update examples for clarity

---

## [6.0.0] - 2024-01-10

### Added
- Initial release as thinking-review-expert (forked from code-review-expert)
- Complete 7-circle sacred thinking validation
- Tool rotation validation (T→S→D pattern)
- Quality gates with configurable thresholds
- Severity classification (P0-P3)
- Per-circle analysis
- Enhancement opportunities detection
- Integration with sequential-thinking, tractatus-thinking, and debug-thinking MCP servers
- Comprehensive reference documentation
- Automatic activation on thinking MCP usage

### Changed
- Redesign from code review to thinking review
- Implement 7-stage validation workflow
- Add cognitive quality metrics
- Add logical structure analysis

### Breaking Changes
- Different from code-review-expert: validates thinking processes instead of code
- New configuration structure
- Different output format

---

## [5.x.x] - Previous Versions (code-review-expert)

For versions prior to 6.0.0, see [code-review-expert changelog](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md).

---

## Version Classification

- **Major (X.0.0)**: Breaking changes, major features
- **Minor (0.X.0)**: New features, backward compatible
- **Patch (0.0.X)**: Bug fixes, minor improvements

## Release Notes

Each release includes:
- Version number
- Release date
- Summary of changes
- Breaking changes (if any)
- Migration guide (if needed)

## Upgrade Guide

### From 5.x to 6.0

1. Update package name:
```bash
npm uninstall code-review-expert
npm install thinking-review-expert
```

2. Update configuration:
```json
{
  "skills": ["thinking-review-expert"]
}
```

3. Update usage:
- Automatic activation on thinking MCP usage
- No manual invocation needed for basic use

### From 6.0.x to 6.0.6

1. Update package:
```bash
npm update thinking-review-expert@latest
```

2. No configuration changes required
3. New documentation available in wiki

## Future Roadmap

### [6.1.0] - Planned
- [ ] Add ML-based quality scoring
- [ ] Add custom validation rules engine
- [ ] Add visualization of thinking flows
- [ ] Add team collaboration features
- [ ] Add performance analytics dashboard

### [7.0.0] - Exploring
- [ ] Multi-language support (Python, Go, Rust)
- [ ] Standalone CLI application
- [ ] Desktop GUI application
- [ ] Real-time collaboration
- [ ] Integration with more MCP servers

## Contributing

See [Contributing Guide](https://github.com/Alot1z/thinking-review-expert/wiki/Contributing) for details on how to contribute to this project.

## Support

- **Issues**: https://github.com/Alot1z/thinking-review-expert/issues
- **Discussions**: https://github.com/Alot1z/thinking-review-expert/discussions
- **Email**: support@example.com

---

**Current Version**: 6.0.6  
**Repository**: https://github.com/Alot1z/thinking-review-expert  
**License**: MIT
