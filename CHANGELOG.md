# Changelog

All notable changes to CMS Planner will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.0] - 2026-03-16

### Changed
- **BREAKING ARCHITECTURE**: Transformed from single-command to agent/skill architecture
  - Command reduced from 485 lines to 195 lines (delegation pattern)
  - Created `frd-specialist` agent (616 lines) for orchestration
  - Created 3 specialized skills: `frd-generator`, `story-point-estimator`, `csv-exporter`
  - Added 16 template files for reusable patterns and documentation
- **100% Backward Compatible**: `/functional-requirements` behavior unchanged for users
- Command now delegates to `frd-specialist` agent via Task tool
- Agent uses skills for modular FRD generation, estimation, and CSV export

### Added

#### Agent Architecture
- `agents/frd-specialist/AGENT.md` (616 lines) - Core FRD orchestration agent
  - Platform detection (Drupal/WordPress via codebase scanning)
  - Interactive discovery workflow (5-15 questions based on depth mode)
  - Requirements analysis and organization
  - Skill delegation and coordination
  - Quality validation
- Agent templates (3 files, 1,946 lines total):
  - `drupal-requirements.md` - Recipe-based patterns and examples
  - `estimation-framework.md` - Comprehensive story point guidelines
  - `csv-export-format.md` - Complete Teamwork CSV specifications

#### Skills
- `skills/frd-generator/SKILL.md` (519 lines) - FRD markdown structure generation
  - 10-section FRD framework
  - Requirement numbering conventions (FR-XXX, TR-XXX, US-XXX, etc.)
  - Platform-specific section additions
  - Output format guidelines
  - Templates (2 files, 1,786 lines):
    - `frd-structure.md` - Complete FRD template with all sections
    - `risk-framework.md` - Risk assessment patterns and examples
- `skills/story-point-estimator/SKILL.md` (325 lines) - Fibonacci-based estimation
  - Story points to hours conversion (1pt=2h, 2pt=4h, 3pt=1 day, etc.)
  - Team velocity calculations
  - Platform-specific adjustments (Drupal recipes)
  - Timeline projections with buffer
  - Templates (4 files, 1,732 lines):
    - `fibonacci-scale.md` - Detailed point value definitions
    - `hour-conversion-table.md` - Story points to hours mapping
    - `velocity-calculation.md` - Team velocity formulas and examples
    - `platform-estimates.md` - Drupal and WordPress estimation patterns
- `skills/csv-exporter/SKILL.md` (347 lines) - Teamwork CSV export
  - 10-column CSV format specification
  - Task hierarchy conventions (-, --, ---)
  - Priority mapping (must/should/nice → high/medium/low)
  - **Estimated time population** from story points (automated hour calculations)
  - Complete ticket template formatting
  - Templates (2 files, 1,274 lines):
    - `teamwork-format.md` - Complete CSV format specification
    - `hierarchy-examples.md` - Task hierarchy examples with validation

#### Enhanced Features
- **Estimated hours in CSV**: "Estimated time" column now auto-populated from story points
  - 1pt → 2h, 2pt → 4h, 3pt → 8h, 5pt → 16h, 8pt → 32h, 13pt → 80h, 21pt → 120h
- **Argument support prepared** (for v0.4.0):
  - `--platform=drupal|wordpress` - Skip platform detection
  - `--depth=quick|standard|comprehensive` - Adjust discovery thoroughness
  - Inline project details support
- **Comprehensive templates**: 16 template files (7,290 total lines) for consistent patterns

### Technical Details

**Architecture Pattern**: Following CMS Cultivator model
- Agent: Orchestrates workflow, delegates to skills
- Skills: Reusable components (can be auto-invoked conversationally)
- Templates: Reference documentation for patterns and examples

**File Structure**:
```
cms-planner/
├── agents/frd-specialist/
│   ├── AGENT.md (616 lines)
│   └── templates/ (3 files, 1,946 lines)
├── skills/
│   ├── frd-generator/ (SKILL.md + 2 templates, 2,305 lines)
│   ├── story-point-estimator/ (SKILL.md + 4 templates, 2,057 lines)
│   └── csv-exporter/ (SKILL.md + 2 templates, 1,621 lines)
└── commands/functional-requirements.md (195 lines, delegates to agent)
```

**Total Code**: 9,737 lines (agent + skills + templates + command)

### Backward Compatibility

**Unchanged for Users**:
- ✅ `/functional-requirements` command works identically
- ✅ FRD structure and sections unchanged
- ✅ CSV format and hierarchy unchanged
- ✅ Story point scale (Fibonacci) unchanged
- ✅ Ticket template format unchanged
- ✅ Drupal recipe patterns unchanged

**Enhanced (Under the Hood)**:
- Agent/skill architecture provides modularity
- Skills can be reused in other workflows
- Improved platform detection logic
- Better separation of concerns

### Migration Notes

No migration required. v0.2.0 is 100% backward compatible with v0.1.0.

Users running `/functional-requirements` will see identical behavior and output.

## [0.1.0] - 2025-01-21

### Added
- Initial release of CMS Planner plugin
- `/functional-requirements` command for FRD generation
- Comprehensive FRD structure with 10+ sections
- Story point estimation using Fibonacci sequence (1, 2, 3, 5, 8, 13, 21, 34+)
- Teamwork CSV export with phase-based organization
- Recipe-based architecture support (Drupal recipes)
- Shared field storage documentation
- Risk assessment framework
- Success criteria framework (functional, technical, business)
- Interactive project discovery process
- Sprint velocity calculation guidance
- Complete ticket template for Teamwork import
- Documentation site with MkDocs Material theme
- Quick start guide and examples
- Recipe projects guide
- Story point estimation guide

### Features

#### FRD Generation
- Executive summary with business objectives
- Technical requirements with architecture patterns
- Functional requirements with user stories
- UI/UX requirements with accessibility standards
- Data models and entity relationships
- Non-functional requirements (performance, security, SEO)
- Phase-based implementation plans
- Testing requirements and UAT process
- Risk assessment with mitigation strategies
- Success criteria in three categories

#### Estimation
- Fibonacci sequence: 1, 2, 3, 5, 8, 13, 21, 34+
- Time mappings for each point value
- Velocity calculation formula
- Team size and sprint considerations
- Buffer recommendations (20%)

#### Teamwork Integration
- CSV export with proper column structure
- Hierarchical task organization (Epic/Story/Task)
- Story point tags (SP-X format)
- Phase tags (Phase-X format)
- Complete ticket descriptions
- Priority levels (high/medium/low)
- Active status for all new tasks

#### Recipe-Based Projects
- Self-contained recipe structure guidelines
- Configuration entity specifications
- Shared field storage documentation
- Installation order dependencies
- Demo content integration patterns
- Flat naming conventions
- Dependency diagrams in appendices

[Unreleased]: https://github.com/kanopi/cms-planner/compare/v0.2.0...HEAD
[0.2.0]: https://github.com/kanopi/cms-planner/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/kanopi/cms-planner/releases/tag/v0.1.0
