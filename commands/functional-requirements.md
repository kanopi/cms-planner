---
description: Generate comprehensive Functional Requirements Documents (FRDs) with story point estimates and Teamwork-ready CSV backlogs
argument-hint: "[--platform=drupal|wordpress] [--depth=quick|standard|comprehensive] [project details]"
allowed-tools: Task, Bash, Glob, Read
---

## Your Task

Generate a comprehensive Functional Requirements Document (FRD) with story point estimates and a Teamwork-ready CSV backlog by spawning the **frd-specialist** agent, which will:

1. **Detect Platform** - Auto-detect Drupal/WordPress or use --platform flag
2. **Conduct Discovery** - Interactive interview to gather requirements
3. **Analyze Requirements** - Organize into structured FRD sections
4. **Estimate Work** - Apply Fibonacci story points with velocity calculations
5. **Generate Backlog** - Create Teamwork CSV with hierarchical tasks
6. **Assess Risks** - Identify technical and project risks with mitigation
7. **Define Success** - Establish functional, technical, and business criteria

## Tool Usage

**Allowed operations:**
- ✅ Spawn frd-specialist agent with project requirements
- ✅ Agent will use Read/Write/Glob/Grep for codebase analysis
- ✅ Agent will use AskUserQuestion for discovery
- ✅ Agent will delegate to specialized skills (frd-generator, story-point-estimator, csv-exporter)

**Not allowed:**
- ❌ Do not modify existing project files
- ❌ Do not commit changes (user will review first)

## FRD Specialist Agent

Spawn the **frd-specialist** agent using:

```
Task(cms-planner:frd-specialist:frd-specialist,
     prompt="Generate a comprehensive Functional Requirements Document (FRD) with story point estimates and Teamwork-ready CSV backlog. [Include user's project description and any arguments provided]. The user wants [platform if specified, or 'platform detection'] at [depth mode if specified, or 'standard depth']. Follow the complete FRD workflow: 1) Platform detection and discovery, 2) Requirements analysis, 3) Estimation and backlog generation, 4) Risk assessment, 5) Success criteria definition, 6) Deliverable creation (FRD markdown + CSV file).")
```

## Argument Support

**Arguments** (optional, for future use - v0.4.0):
- `--platform=drupal|wordpress` - Skip platform detection, use specified platform
- `--depth=quick|standard|comprehensive` - Adjust discovery thoroughness
  - **quick**: 5 questions, streamlined FRD
  - **standard**: 10 questions, complete FRD (default)
  - **comprehensive**: 15+ questions, deep dive with detailed risk analysis
- Inline project details: Pre-fill discovery answers

**Examples:**
```
/functional-requirements
/functional-requirements --platform=drupal
/functional-requirements --depth=quick "Provider directory for healthcare"
/functional-requirements --platform=wordpress --depth=comprehensive "Marketing site"
```

**Note:** In v0.2.0, arguments are parsed but default behavior (standard depth, auto-detect platform) is used. Full argument support coming in v0.4.0.

## What the Agent Will Do

The **frd-specialist** agent orchestrates the complete FRD workflow by:

### Phase 1: Platform Detection & Discovery
- Auto-detect Drupal (composer.json, *.info.yml) or WordPress (wp-config.php, style.css)
- Identify architecture patterns (recipe-based, block theme, classic)
- Conduct interactive discovery interview (5-15 questions based on depth)
- Ask platform-specific questions (Drupal recipes, WordPress blocks)

### Phase 2: Requirements Analysis
- Organize requirements into 10 FRD sections
- Apply platform-specific patterns (Drupal recipes, WordPress blocks)
- Number all requirements for traceability (FR-001, TR-001, etc.)
- Cross-reference dependencies

### Phase 3: Estimation & Backlog
- Invoke **story-point-estimator** skill for Fibonacci-based estimation
- Calculate team velocity and timeline projections
- Invoke **frd-generator** skill for complete FRD markdown
- Invoke **csv-exporter** skill for Teamwork CSV with hierarchy and hours

### Phase 4: Quality Validation
- Verify FRD completeness (all sections, numbered requirements)
- Verify CSV format (hierarchy, complete descriptions, story point tags)
- Verify platform-specific elements (Drupal recipes, WordPress blocks)

### Phase 5: Deliverables
- Write FRD file: `docs/functional-requirements.md` or `docs/frd-[project-name].md`
- Write CSV file: `docs/backlog-[project-name].csv`
- Provide import instructions for Teamwork

## Skills Used by Agent

The frd-specialist delegates to three specialized skills:

**[frd-generator](../skills/frd-generator/SKILL.md)**
- Generates FRD markdown structure with all 10 sections
- Applies numbering conventions (FR-XXX, TR-XXX, US-XXX, etc.)
- Includes platform-specific section additions

**[story-point-estimator](../skills/story-point-estimator/SKILL.md)**
- Applies Fibonacci scale (1, 2, 3, 5, 8, 13, 21, 34+)
- Converts story points to hours (1pt=2h, 2pt=4h, 3pt=1 day, etc.)
- Calculates team velocity and timeline projections
- Provides platform-specific estimation adjustments

**[csv-exporter](../skills/csv-exporter/SKILL.md)**
- Creates Teamwork CSV with 10 required columns
- Generates hierarchical structure (-, --, --- prefixes)
- Populates complete ticket descriptions using standardized template
- Includes story point tags (SP-X) and phase tags (Phase-X)
- Calculates and populates estimated hours from story points

## Backward Compatibility

This command maintains 100% backward compatibility with v0.1.0:

**What Stays the Same:**
- ✅ `/functional-requirements` (no arguments) works identically
- ✅ Drupal recipe patterns and examples unchanged
- ✅ CSV format and hierarchy unchanged
- ✅ Story point scale (Fibonacci) unchanged
- ✅ Ticket template format unchanged
- ✅ Discovery questions similar depth and coverage

**What's New (Enhanced, Not Breaking):**
- ✨ Agent/skill architecture (under the hood, invisible to users)
- ✨ Argument support prepared for future (--platform, --depth)
- ✨ Modular skills for estimation, CSV, and FRD generation
- ✨ Improved platform detection (Drupal vs WordPress)

## When to Use

**Use this command (`/functional-requirements`)** when:
- ✅ Starting a new web development project
- ✅ Need comprehensive requirements documentation
- ✅ Planning sprints and estimating timelines
- ✅ Creating development-ready backlog for Teamwork
- ✅ Working with Drupal recipe-based projects
- ✅ Working with WordPress block theme projects

**Example scenarios:**
- "I need an FRD for a healthcare provider directory using Drupal recipes"
- "Create requirements for a marketing site with blog and contact forms"
- "Generate a backlog for a membership site with user authentication"

## What You'll Get

**1. Functional Requirements Document (Markdown)**
- Executive Summary (vision, objectives, scope, business value)
- Technical Requirements (platform, architecture, stack, dependencies)
- Functional Requirements (user stories, features, priorities)
- User Interface Requirements (flows, accessibility, responsive design)
- Data Requirements (models, relationships, validation, migration)
- Non-Functional Requirements (performance, scalability, security, SEO)
- Implementation Plan (phases, epics, stories, dependencies, risks)
- Testing Requirements (scenarios, benchmarks, UAT process)
- Risk Assessment (technical and project risks with mitigation)
- Success Criteria (functional, technical, business metrics)
- Appendices (glossary, sprint planning, next steps)

**2. Teamwork CSV Backlog**
- Hierarchical structure (Epic → Story → Task)
- Complete ticket descriptions using standardized template
- Story point estimates for all work (SP-X tags)
- Priority assignments (high/medium/low)
- Phase tags (Phase-1, Phase-2, etc.)
- Estimated hours calculated from story points
- Ready to import into Teamwork project management

**3. Import Instructions**
- Step-by-step Teamwork import guide
- Tag creation notes
- Assignee email requirements

## Related Documentation

**Agent Documentation:**
- [`agents/frd-specialist/AGENT.md`](../agents/frd-specialist/AGENT.md) - Complete agent specification

**Skill Documentation:**
- [`skills/frd-generator/SKILL.md`](../skills/frd-generator/SKILL.md) - FRD structure generation
- [`skills/story-point-estimator/SKILL.md`](../skills/story-point-estimator/SKILL.md) - Story point estimation
- [`skills/csv-exporter/SKILL.md`](../skills/csv-exporter/SKILL.md) - Teamwork CSV export

**Template Files:**
- `agents/frd-specialist/templates/drupal-requirements.md` - Drupal recipe patterns
- `agents/frd-specialist/templates/estimation-framework.md` - Detailed story point guidelines
- `agents/frd-specialist/templates/csv-export-format.md` - Complete CSV specifications

**Project Documentation:**
- [Quick Start Guide](../docs/quick-start.md) - Getting started with FRD generation
- [Recipe Projects Guide](../docs/recipe-projects.md) - Drupal recipe-based architecture
- [WordPress Block Themes](../docs/wordpress-block-themes.md) - Coming in v0.3.0
