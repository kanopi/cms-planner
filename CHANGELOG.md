# Changelog

All notable changes to CMS Planner will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.3.0] - 2026-03-16

### Added

#### WordPress Block Theme Expertise
- **Comprehensive WordPress support** matching Drupal recipe depth
- **wordpress-analyzer skill** (328 lines) with 4 templates (1,242 lines):
  - `block-patterns.md` - Pattern-first decision framework
  - `block-theme-structure.md` - FSE architecture and theme.json v3
  - `performance-optimization.md` - Core Web Vitals targets
  - `plugin-ecosystem.md` - Plugin justification framework
- **WordPress documentation** (`docs/wordpress-block-themes.md`, 792 lines):
  - Block vs pattern vs ACF vs custom block decision framework
  - theme.json v3 specifications and best practices
  - Core Web Vitals performance budget (LCP < 2.5s, INP < 200ms, CLS < 0.1)
  - Plugin justification framework (< 15 plugins target)
  - Pattern-first workflow enforcement

#### WordPress Discovery & Requirements
Added 7 WordPress-specific sections to command file (202 lines):
1. **Platform Requirements** - WordPress 6.8+, PHP 8.1+, block editor capabilities
2. **Block/Pattern Inventory Analysis** - Decision matrix with core blocks → patterns → ACF → custom blocks hierarchy
3. **Discovery Questions** - Block theme vs classic, editor skill level, ACF license, Core Web Vitals targets, plugin count
4. **Story Point Estimation** - WordPress-specific patterns with hour conversion tables
5. **Risk Assessment** - Performance degradation, scope creep from unnecessary custom blocks
6. **Success Criteria** - Core Web Vitals pass, Lighthouse > 90, Theme Check compliance
7. **Example FRD Sections** - WordPress block theme project examples

#### Enhanced Estimation
- **Hour conversion tables** added to story-point-estimator skill (220 lines in `hour-conversion-table.md`)
- WordPress platform estimates (601 lines in `platform-estimates.md`):
  - Block theme foundation: 5-8 points (20-32 hours)
  - Pattern creation: 1-5 points per pattern
  - Custom Gutenberg blocks: 3-21 points
  - ACF blocks: 2-5 points
  - Performance optimization: 5-13 points

### Changed
- **Command file expanded** from 195 to 397 lines (WordPress sections)
- **Updated documentation**:
  - `README.md` - Added WordPress use cases and features
  - `docs/quick-start.md` - Expanded WordPress example with block inventory
  - `docs/story-points.md` - Added WordPress estimation section with hour tables
  - `zensical.toml` - Added wordpress-block-themes.md to navigation
  - `.claude-plugin/plugin.json` - Added WordPress keywords (block-themes, gutenberg, acf-blocks, core-web-vitals, theme-json)

### Technical Details

**WordPress Features Summary**:
- Pattern-first workflow (core blocks > patterns > ACF > custom Gutenberg)
- theme.json v3 configuration specifications
- Core Web Vitals performance budget as hard requirement
- Plugin dependency justification framework
- Hour estimation tables (1pt=2h to 34+pt=decompose)
- Risk mitigation for performance degradation and scope creep

**New Files** (Phase 2):
- `skills/wordpress-analyzer/SKILL.md` (328 lines)
- `skills/wordpress-analyzer/templates/` (4 files, 1,242 lines)
- `docs/wordpress-block-themes.md` (792 lines)

**Total New Content**: 4,551 lines across 13 files

### Backward Compatibility

**Unchanged**:
- ✅ Drupal recipe functionality 100% maintained
- ✅ Story point scale unchanged (Fibonacci 1-34+)
- ✅ CSV format and hierarchy unchanged
- ✅ Ticket template format unchanged
- ✅ FRD structure unchanged (10 sections)

**Enhanced**:
- WordPress projects now get specialized deliverables
- Platform detection auto-selects Drupal or WordPress patterns
- Both platforms fully supported with equal depth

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

[Unreleased]: https://github.com/kanopi/cms-planner/compare/v0.3.0...HEAD
[0.3.0]: https://github.com/kanopi/cms-planner/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/kanopi/cms-planner/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/kanopi/cms-planner/releases/tag/v0.1.0
