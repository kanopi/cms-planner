# Contributing to CMS Planner

Thank you for your interest in contributing to CMS Planner! This document provides guidelines for contributing to the project.

## Code of Conduct

By participating in this project, you agree to maintain a respectful and inclusive environment for all contributors.

## How to Contribute

### Reporting Issues

If you find a bug or have a feature request:

1. Check [existing issues](https://github.com/kanopi/cms-planner/issues) to avoid duplicates
2. Create a new issue with a clear title and description
3. Include:
   - Steps to reproduce (for bugs)
   - Expected vs actual behavior
   - Claude Code version
   - Example project context (if relevant)

### Submitting Changes

1. **Fork the repository**
   ```bash
   git clone https://github.com/kanopi/cms-planner.git
   cd cms-planner
   ```

2. **Create a feature branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

3. **Make your changes**
   - Follow existing code style and conventions
   - Update documentation as needed
   - Add examples for new features

4. **Test your changes**
   - Install plugin locally: `/plugin install /path/to/cms-planner`
   - Test `/functional-requirements` command
   - Verify FRD generation with different project types
   - Test CSV import in Teamwork

5. **Commit your changes**
   ```bash
   git add .
   git commit -m "feat: Add new feature description"
   ```

6. **Push and create pull request**
   ```bash
   git push origin feature/your-feature-name
   ```

## Development Guidelines

### Command Structure

The main command is located at `/commands/functional-requirements.md`.

**Structure:**
```markdown
---
description: One-line command description
argument-hint: (optional parameters)
allowed-tools:
  - Read
  - Write
  - Glob
  - Grep
  - AskUserQuestion
---

# Command Title

Full command documentation...
```

### Updating the Command

When modifying `/commands/functional-requirements.md`:

1. **Keep comprehensive context** - The command file contains the full FRD expertise prompt
2. **Update all affected sections** - If changing story points, update guidelines, examples, and CSV format
3. **Maintain consistency** - Ensure examples match current format
4. **Test thoroughly** - Generate FRDs with various project types

### Documentation Updates

When adding features:

1. Update `/commands/functional-requirements.md` (source of truth)
2. Update `README.md` if user-facing
3. Update relevant files in `/docs/`
4. Add examples and use cases
5. Update `CHANGELOG.md`

### Version Management

Follow [Semantic Versioning](https://semver.org/):

- **Major (X.0.0)** - Breaking changes to command interface or output format
- **Minor (0.X.0)** - New features, backward compatible
- **Patch (0.0.X)** - Bug fixes, backward compatible

Update version in:
- `.claude-plugin/plugin.json`
- `CHANGELOG.md`

### Commit Messages

Use conventional commit format:

- `feat:` - New features
- `fix:` - Bug fixes
- `docs:` - Documentation changes
- `style:` - Formatting, missing semicolons, etc.
- `refactor:` - Code restructuring
- `test:` - Adding tests
- `chore:` - Maintenance tasks

Examples:
```
feat: Add support for Laravel projects
fix: Correct CSV column header format
docs: Update quick start with inline examples
```

## Areas for Contribution

### High Priority

- **Additional project patterns** - Support for more frameworks (Laravel, Rails, etc.)
- **Enhanced estimation** - More granular time estimates, industry-specific factors
- **Example FRDs** - Real-world examples for different project types
- **Template customization** - Allow custom ticket templates
- **CSV format options** - Support for other project management tools

### Medium Priority

- **Multi-language support** - Internationalization of FRDs
- **PDF export** - Generate PDF version of FRDs
- **Interactive refinement** - Iterative FRD improvement workflow
- **Version comparison** - Diff between FRD versions
- **Budget estimation** - Convert story points to cost estimates

### Documentation

- **Video tutorials** - Screencasts showing FRD generation
- **Case studies** - Real project examples with lessons learned
- **Best practices** - Industry-specific FRD patterns
- **Troubleshooting** - Common issues and solutions

## Testing

### Manual Testing Checklist

- [ ] Install plugin from local directory
- [ ] Run `/functional-requirements` with minimal input
- [ ] Run with comprehensive inline answers
- [ ] Test with Drupal recipe-based project
- [ ] Test with WordPress project
- [ ] Test with custom framework
- [ ] Verify FRD structure and completeness
- [ ] Verify CSV format and import
- [ ] Check story point calculations
- [ ] Verify phase organization
- [ ] Test with different team sizes
- [ ] Test with different timelines

### Project Types to Test

1. **Drupal recipe-based** - Test shared field storage, recipe dependencies
2. **WordPress theme** - Test block patterns, custom post types
3. **E-commerce** - Test payment integrations, product models
4. **API-only** - Test endpoint specifications, authentication
5. **Static site** - Test build process, deployment

## Style Guidelines

### Markdown

- Use ATX-style headers (`#` not `===`)
- Include blank lines around code blocks
- Use fenced code blocks with language tags
- Keep lines under 120 characters when possible
- Use tables for structured data

### Command Documentation

- Write in second person ("You will...")
- Be explicit about requirements
- Provide examples for complex concepts
- Include both "what" and "why"
- Cross-reference related sections

### Example Quality

- Use realistic project names and details
- Include enough context to be standalone
- Show both input and output
- Highlight key patterns or decisions

## Project Structure

```
cms-planner/
├── .claude-plugin/
│   └── plugin.json           # Plugin manifest
├── commands/
│   └── functional-requirements.md  # Main command
├── docs/                     # MkDocs documentation
│   ├── index.md
│   ├── installation.md
│   ├── quick-start.md
│   ├── recipe-projects.md
│   ├── story-points.md
│   ├── teamwork-import.md
│   ├── contributing.md
│   ├── changelog.md
│   └── commands/
│       ├── overview.md
│       └── functional-requirements.md
├── mkdocs.yml                # Documentation config
├── README.md                 # Main description
├── CLAUDE.md                 # Developer context
├── LICENSE.md                # GPL-2.0-or-later
├── .gitignore
├── CHANGELOG.md
└── CONTRIBUTING.md
```

## Questions?

- **GitHub Issues**: https://github.com/kanopi/cms-planner/issues
- **Email**: code@kanopi.com
- **Documentation**: https://kanopi.github.io/cms-planner/

## License

By contributing, you agree that your contributions will be licensed under the GPL-2.0-or-later license.

---

**Thank you for contributing to CMS Planner!** 🎉
