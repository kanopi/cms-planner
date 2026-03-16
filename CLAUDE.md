# Claude Context for CMS Planner Development

## Project Overview

**CMS Planner** is a Claude Code plugin that transforms project ideas into comprehensive Functional Requirements Documents (FRDs) with story point estimates, Teamwork-ready CSV backlogs, and implementation roadmaps.

**Primary Use Case**: AI-powered project planning for web development projects, especially Drupal and WordPress sites with recipe-based architectures.

## Plugin Architecture

### Agent/Skill Architecture (v0.2.0+)

CMS Planner uses the CMS Cultivator agent/skill pattern with one command, one agent, and three specialized skills:

```
cms-planner/
├── .claude-plugin/
│   └── plugin.json           # Plugin manifest
├── commands/
│   └── functional-requirements.md  # Command (delegates to agent)
├── agents/
│   └── frd-specialist/
│       ├── AGENT.md          # Core FRD orchestration agent
│       └── templates/
│           ├── drupal-requirements.md
│           ├── estimation-framework.md
│           └── csv-export-format.md
├── skills/
│   ├── frd-generator/
│   │   ├── SKILL.md          # FRD markdown generation
│   │   └── templates/
│   │       ├── frd-structure.md
│   │       └── risk-framework.md
│   ├── story-point-estimator/
│   │   ├── SKILL.md          # Fibonacci estimation
│   │   └── templates/
│   │       ├── fibonacci-scale.md
│   │       ├── hour-conversion-table.md
│   │       ├── velocity-calculation.md
│   │       └── platform-estimates.md
│   └── csv-exporter/
│       ├── SKILL.md          # Teamwork CSV export
│       └── templates/
│           ├── teamwork-format.md
│           └── hierarchy-examples.md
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

**Architecture Components**:
1. **Command** (`/functional-requirements`) - Thin delegation layer (195 lines)
2. **Agent** (`frd-specialist`) - Orchestrates complete FRD workflow (616 lines)
3. **Skills** (3 specialized skills) - Modular, reusable components
   - `frd-generator` - FRD markdown structure (519 lines + 2 templates)
   - `story-point-estimator` - Fibonacci estimation (325 lines + 4 templates)
   - `csv-exporter` - Teamwork CSV export (347 lines + 2 templates)
4. **Templates** (16 files, 7,290 lines) - Reference patterns and documentation

## Core Command: /functional-requirements

**Location**: `/commands/functional-requirements.md` (195 lines)

**Purpose**: Delegates to `frd-specialist` agent for complete FRD generation including:
- Project discovery and requirements gathering
- Technical architecture specifications
- Story point estimation with hour calculations (Fibonacci sequence)
- Phase-based implementation plans
- Risk assessment and mitigation strategies
- Success criteria framework
- Teamwork-ready CSV backlog export with estimated hours

**Allowed Tools**:
- `Task` - Spawn frd-specialist agent
- `Bash` - Git operations if needed
- `Glob` - Find project files
- `Read` - Read project files for context

**Agent Tools** (when frd-specialist is spawned):
- `Read` - Read project files for context
- `Write` - Create FRD and CSV files
- `Glob` - Find relevant project files
- `Grep` - Search for existing requirements
- `AskUserQuestion` - Interactive discovery process
- `Task` - Delegate to skills

## Agent: frd-specialist

**Location**: `/agents/frd-specialist/AGENT.md` (616 lines)

**Purpose**: Orchestrates the complete FRD generation workflow

**Responsibilities**:
1. **Platform Detection** - Auto-detect Drupal/WordPress from codebase
2. **Discovery** - Interactive interview (5-15 questions based on depth)
3. **Requirements Analysis** - Organize into 10 FRD sections
4. **Estimation** - Delegate to story-point-estimator skill
5. **FRD Generation** - Delegate to frd-generator skill
6. **CSV Export** - Delegate to csv-exporter skill with hour calculations
7. **Quality Validation** - Verify completeness and consistency

**Skills Used**:
- `frd-generator` - Generate FRD markdown structure
- `story-point-estimator` - Apply Fibonacci estimation with hour conversions
- `csv-exporter` - Create Teamwork CSV with hierarchy and hours

**Templates** (3 files):
- `drupal-requirements.md` - Recipe-based patterns (485 lines)
- `estimation-framework.md` - Story point guidelines (674 lines)
- `csv-export-format.md` - CSV specifications (777 lines)

## Skills

### frd-generator

**Location**: `/skills/frd-generator/SKILL.md` (519 lines)

**Purpose**: Generate FRD markdown structure with all 10 sections

**Features**:
- Complete FRD framework (Executive Summary → Success Criteria)
- Requirement numbering conventions (FR-XXX, TR-XXX, US-XXX, etc.)
- Platform-specific section additions (Drupal recipes, WordPress blocks)
- Output format guidelines

**Templates** (2 files):
- `frd-structure.md` - Complete FRD template (1,039 lines)
- `risk-framework.md` - Risk assessment patterns (747 lines)

### story-point-estimator

**Location**: `/skills/story-point-estimator/SKILL.md` (325 lines)

**Purpose**: Fibonacci-based estimation with hour calculations

**Features**:
- Fibonacci scale (1, 2, 3, 5, 8, 13, 21, 34+)
- **Story points to hours conversion** (1pt=2h, 2pt=4h, 3pt=1 day, etc.)
- Team velocity calculations
- Platform-specific adjustments (Drupal recipes, WordPress blocks)
- Timeline projections with buffer

**Templates** (4 files):
- `fibonacci-scale.md` - Point value definitions (266 lines)
- `hour-conversion-table.md` - Story points to hours mapping (299 lines)
- `velocity-calculation.md` - Team velocity formulas (566 lines)
- `platform-estimates.md` - Platform-specific patterns (601 lines)

### csv-exporter

**Location**: `/skills/csv-exporter/SKILL.md` (347 lines)

**Purpose**: Create Teamwork CSV with hierarchy and estimated hours

**Features**:
- 10-column CSV format specification
- Task hierarchy conventions (-, --, ---)
- Priority mapping (must/should/nice → high/medium/low)
- **Estimated time auto-population** from story points
- Complete ticket template formatting

**Templates** (2 files):
- `teamwork-format.md` - CSV format specification (708 lines)
- `hierarchy-examples.md` - Task hierarchy examples (566 lines)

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

### When to Update Components (v0.2.0+)

**Update the Command** (`/commands/functional-requirements.md`) when:
- Changing delegation logic
- Updating argument parsing (--platform, --depth)
- Modifying user-facing documentation
- Adding examples or use cases

**Update the Agent** (`/agents/frd-specialist/AGENT.md`) when:
- Changing workflow orchestration
- Adding new phases or steps
- Modifying platform detection logic
- Updating skill delegation patterns
- Adding new platform support (WordPress, NextJS, etc.)

**Update Skills** when:
- **frd-generator** - Adding new FRD sections, changing numbering conventions
- **story-point-estimator** - Updating estimation formulas, adding platform patterns, changing hour conversions
- **csv-exporter** - Changing CSV format, updating hierarchy conventions, modifying ticket template

**Update Templates** when:
- Providing new examples or patterns
- Documenting best practices
- Adding platform-specific guidelines
- Creating reference documentation

### Testing Changes

1. Install plugin locally: `/plugin install /path/to/cms-planner`
2. Test command: `/functional-requirements`
3. Verify agent spawns correctly
4. Verify skills are invoked properly
5. Verify FRD generation with complete sections
6. Verify CSV format matches Teamwork requirements
7. Verify estimated hours populated from story points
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
