# Claude Context for CMS Planner Development

## Project Overview

**CMS Planner** is a Claude Code plugin that transforms project ideas into comprehensive Functional Requirements Documents (FRDs) with story point estimates, Teamwork-ready CSV backlogs, and implementation roadmaps.

**Primary Use Case**: AI-powered project planning for web development projects, especially Drupal and WordPress sites with recipe-based architectures.

## Plugin Architecture

### Simple Single-Command Plugin

Unlike CMS Cultivator which has multiple commands and agent skills, CMS Planner is focused on a single powerful command:

```
cms-planner/
├── .claude-plugin/
│   └── plugin.json           # Plugin manifest
├── commands/
│   └── functional-requirements.md  # Main FRD generation command
├── docs/                     # MkDocs documentation
│   ├── index.md
│   ├── installation.md
│   ├── quick-start.md
│   └── recipe-projects.md
├── mkdocs.yml                # Documentation site config
├── README.md                 # Plugin description for marketplace
├── CLAUDE.md                 # This file - developer context
├── LICENSE.md                # GPL-2.0-or-later
├── .gitignore               # Standard ignores
└── CHANGELOG.md             # Version history
```

## Core Command: /functional-requirements

**Location**: `/commands/functional-requirements.md`

**Purpose**: Generate comprehensive Functional Requirements Documents with:
- Project discovery and requirements gathering
- Technical architecture specifications
- Story point estimation (Fibonacci sequence)
- Phase-based implementation plans
- Risk assessment and mitigation strategies
- Success criteria framework
- Teamwork-ready CSV backlog export

**Allowed Tools**:
- `Read` - Read project files for context
- `Write` - Create FRD and CSV files
- `Glob` - Find relevant project files
- `Grep` - Search for existing requirements
- `AskUserQuestion` - Interactive discovery process

## Key Features

### 1. Comprehensive FRD Generation

The command creates markdown FRDs with these sections:
- **Executive Summary** - Vision, objectives, scope, business value
- **Technical Requirements** - Platform, architecture, tech stack, dependencies
- **Functional Requirements** - User stories, acceptance criteria, priorities
- **User Interface Requirements** - Flows, accessibility, responsive design
- **Data Requirements** - Models, relationships, validation, migration
- **Non-Functional Requirements** - Performance, scalability, security, SEO
- **Implementation Plan** - Phases, epics, stories, dependencies, risks
- **Testing Requirements** - Scenarios, benchmarks, UAT process
- **Risk Assessment** - Technical and project risks with mitigation
- **Success Criteria** - Functional, technical, and business metrics

### 2. Story Point Estimation

Uses Fibonacci sequence: 1, 2, 3, 5, 8, 13, 21, 34+

**Time Mappings**:
- 1 point = <2 hours (simple changes)
- 2 points = 2-4 hours (small features)
- 3 points = 1 day (standard features)
- 5 points = 2-3 days (complex features)
- 8 points = 3-5 days (major features)
- 13 points = 1-2 weeks (epics)
- 21 points = 2-3 weeks (large epics)
- 34+ points = Must be decomposed

**Velocity Calculation**:
```
(Team size × Hours per sprint × Productive %) / Hours per point
Example: 3 devs × 80 hrs × 70% = 168 hrs / 6 hrs per point = 28 points/sprint
```

### 3. Teamwork CSV Export

Generates CSV with these columns:
- **Tasklist** - Phase grouping (e.g., "Phase 1: Setup")
- **Task** - Task name with hierarchy prefixes (`-`, `--`, `---`)
- **Description** - Complete ticket template with user story
- **Assign to** - Email (initially blank)
- **Start date** - Date (initially blank)
- **Due date** - Date (initially blank)
- **Priority** - high/medium/low
- **Estimated time** - Hours (initially blank)
- **Tags** - SP-X (story points), Phase-X (phase number)
- **Status** - Active (all new tasks)

**Task Naming Convention**:
```
[EPIC] Feature Name [21 points]
- [STORY] Sub-feature [8 points]
-- [TASK] Specific work [3 points]
-- [TASK] More work [2 points]
```

### 4. Recipe-Based Architecture Support

Special handling for Drupal recipes and similar patterns:

**Recipe Structure Guidelines**:
- Recipes must be self-contained with ALL related config entities
- Include: content types, fields, taxonomies, views, pathauto, metatag, image styles
- Do NOT include simple config (core.extension.yml, system.site.yml)
- Use flat naming: `[project]_[feature]` (e.g., `saplings_person`)
- Master recipe installs all dependencies and demo content

**Shared Field Storage**:
- Document which recipes create shared field storage
- Map field reuse across content types
- Define installation order based on dependencies
- Include dependency diagram in appendix

**Example FRD Format for Recipes**:
```markdown
## FR-001: saplings_person Recipe [MUST HAVE]

**Purpose**: Provider/staff directory with biographical information

**Recipe Structure**:
- Content Type: Person
- Taxonomies: Specialties, Languages
- Fields: field_phone (SHARED), field_services (SHARED), field_department (SHARED)
- Views: Provider Directory with filters
- Pathauto: /providers/[node:title]
- Image Style: person_headshot (300×300)
```

### 5. Ticket Template

Standardized ticket description format:
```markdown
## Description
> As a [user type], I need to [action] so that [benefit].

## Working With this Epic
- Integration branch/PR/multidev
- QA on Epic multidev
- Client UAT after internal validation

## Acceptance Criteria
* Specific testable criteria

## Assumptions
* Known issues or constraints

## Steps to Validate
1. Explicit validation steps

## Affected URL
[link_to_test_site]

## Designs
- Desktop
- Mobile

## Helpful Resources
Links and references

## Technical Details
Implementation specifics

## Deployment Notes
Post-launch requirements
```

## Development Workflow

### When to Update the Command

Update `/commands/functional-requirements.md` when:
- Adding new FRD sections or patterns
- Updating story point guidelines
- Changing CSV export format
- Adding new project-specific patterns (beyond recipe-based)
- Improving discovery questions
- Enhancing ticket templates

### Testing Changes

1. Install plugin locally: `/plugin install /path/to/cms-planner`
2. Test command: `/functional-requirements`
3. Verify FRD generation with complete sections
4. Verify CSV format matches Teamwork requirements
5. Test with recipe-based project to verify special handling

### Documentation Updates

When updating command functionality:
1. Update `/commands/functional-requirements.md` (source of truth)
2. Update `README.md` if user-facing changes
3. Update `/docs/` files if substantial changes
4. Build docs: `zensical build` (verify no errors)
5. Update `CHANGELOG.md` with version and changes
6. Increment version in `.claude-plugin/plugin.json`

## Plugin Metadata

**Name**: `cms-planner`
**Current Version**: `0.1.0`
**License**: GPL-2.0-or-later
**Author**: Kanopi Studios
**Repository**: https://github.com/kanopi/cms-planner
**Homepage**: https://kanopi.github.io/cms-planner/

**Keywords for Marketplace**:
- claude-code, slash-commands
- frd, functional-requirements, project-planning
- story-points, agile, scrum, backlog
- teamwork
- drupal, wordpress, cms, recipes
- architecture, estimation, documentation

## File Locations

**Plugin manifest**: `~/Projects/cms-planner/.claude-plugin/plugin.json`
**Main command**: `~/Projects/cms-planner/commands/functional-requirements.md`
**Documentation**: `~/Projects/cms-planner/docs/`
**Zensical config**: `~/Projects/cms-planner/zensical.toml`
**GitHub Action**: `~/Projects/cms-planner/.github/workflows/deploy-docs.yml`

## Common Development Tasks

### Adding a New FRD Section

1. Edit `/commands/functional-requirements.md`
2. Add section description in "Document Structure"
3. Add any special formatting guidelines
4. Update example output structure
5. Test generation to verify section appears

### Updating Story Point Scale

1. Edit story point guidelines in command file
2. Update estimation best practices
3. Update velocity calculation example
4. Update README.md with new scale
5. Update docs/quick-start.md

### Adding Project Pattern Support

1. Add new section under "Project-Specific Patterns"
2. Document structure guidelines
3. Add estimation considerations
4. Provide example FRD format
5. Update README.md and docs/

### Updating CSV Format

1. Edit CSV table in "CSV Export for Teamwork"
2. Update CSV generation guidelines
3. Update example CSV row
4. Test CSV import in Teamwork
5. Update docs with new format

## Architecture Decisions

### Why Single Command?

- **Focused Purpose**: FRD generation is a distinct, self-contained task
- **No Auto-Invocation Needed**: Users explicitly request FRDs (not conversational)
- **Complete Workflow**: All FRD generation logic in one place
- **Easy Maintenance**: Single source of truth for all FRD patterns

### Why Include Full Prompt in Command?

- **Comprehensive Context**: Claude needs full FRD expertise in scope
- **Consistent Output**: All FRD sections and formats documented
- **Self-Contained**: No dependencies on external skills or commands
- **User Transparency**: Users can read command file to understand process

### Why Support Recipe-Based Projects?

- **Kanopi Focus**: Many Kanopi projects use Drupal recipes
- **Unique Complexity**: Recipes have special structure and dependency requirements
- **Reusable Pattern**: Other architectures have similar patterns
- **Market Differentiation**: Few tools handle recipe-based planning

## Related Projects

- **CMS Cultivator** - Sister plugin with 14 commands + 9 skills for development
- **Claude Toolbox** - Marketplace hosting both plugins
- **Vital** - Example project using FRD generated by this plugin

## Contributing

When contributing:
1. Follow existing command format and structure
2. Use clear, jargon-free language for user-facing content
3. Include examples for new patterns
4. Update all related documentation
5. Test with real projects (Drupal recipes especially)
6. Increment version in plugin.json
7. Update CHANGELOG.md

## Version History

See [CHANGELOG.md](CHANGELOG.md) for detailed version history.

**Current**: 0.1.0 (Initial release)
