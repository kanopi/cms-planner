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

#### For WordPress Block Theme Projects:
Additional discovery questions include:
- Block theme or classic theme? (block theme recommended for FSE capabilities)
- Content editor skill level? (determines block vs pattern vs ACF approach)
- ACF PRO license available/needed? (cost: $49-249, consider for rapid field development)
- Core Web Vitals targets? (default: LCP < 2.5s, INP < 200ms, CLS < 0.1)
- Plugin count target? (recommend < 15 for optimal performance)
- Performance budget enforcement? (Lighthouse audits, real-world monitoring)

### Phase 2: Requirements Analysis
- Organize requirements into 10 FRD sections
- Apply platform-specific patterns (Drupal recipes, WordPress blocks)
- Number all requirements for traceability (FR-001, TR-001, etc.)
- Cross-reference dependencies

#### WordPress Block Theme Technical Requirements:
**Platform Requirements:**
- WordPress version (6.8+ recommended for latest block features, 6.4+ minimum)
- PHP version (8.1+ recommended, 8.2+ optimal for performance)
- Block editor capabilities and Full Site Editing (FSE) features
- MySQL 5.7+ or MariaDB 10.3+ (8.0+ optimal)

**Theme Architecture:**
- Block theme structure with theme.json v3 (color, typography, layout, spacing)
- template-parts/ directory for reusable sections (header, footer, sidebar)
- templates/ directory for page templates (index, single, page, archive, 404)
- patterns/ directory for block patterns (reusable block combinations)
- styles/ directory for style variations (optional, for theme style switcher)

**Plugin Ecosystem with Justifications:**
- Document WHY each plugin is needed (avoid "nice to have" plugins)
- Performance plugins justified by Core Web Vitals impact
- SEO plugins justified by specific requirements
- Form plugins justified by form complexity
- Target: < 15 plugins total for performance

**Performance Targets:**
- Core Web Vitals: LCP < 2.5s, INP < 200ms, CLS < 0.1
- Lighthouse Performance: > 90 (desktop), > 70 (mobile)
- Page load time: < 3s (3G), < 1.5s (4G)
- Asset budget: JS < 300KB, CSS < 100KB (gzipped)

#### Block & Pattern Inventory Analysis:
**Decision Framework** (apply in order):
1. **Try core blocks first** (90+ available in WordPress 6.8+)
   - Cover, Group, Columns, Heading, Paragraph, Button, Image, Gallery, Query Loop, etc.
   - Core blocks are free, maintained by WordPress core, and performant
2. **Compose patterns second** (combine core blocks into reusable patterns)
   - Patterns are reusable combinations of core blocks
   - Faster to develop than custom blocks (2-4 hours vs 8-40 hours)
   - Easier for editors to use (insert pattern, edit content)
3. **Use ACF blocks third** (simple fields + PHP template)
   - When core blocks + patterns insufficient for field complexity
   - ACF PRO required ($49-249)
   - Faster than custom Gutenberg blocks (3-8 hours vs 12-80 hours)
4. **Build custom Gutenberg blocks last** (only when above insufficient)
   - React + block editor API (steep learning curve)
   - Requires build tooling, testing, maintenance
   - Reserve for truly interactive or complex UI components

**Block Analysis Matrix Format:**

| UI Component | Core Blocks | Pattern | ACF Block | Custom Block | Justification | Story Points |
|--------------|-------------|---------|-----------|--------------|---------------|--------------|
| Hero Section | Cover, Group, Heading, Button | ✓ | - | - | Core blocks sufficient | 2 |
| Product Grid | Query Loop | ✓ | - | - | Core + CPT adequate | 3 |
| Team Directory | - | - | ✓ | - | Repeating fields, ACF faster | 5 |
| Pricing Table | - | - | - | ✓ | Complex interactivity required | 13 |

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

#### WordPress Block Theme Story Point Estimation:

**Story Points to Hours Conversion:**
- **1 point** = 2 hours (simple changes, pattern creation from core blocks)
- **2 points** = 4 hours (small features, basic block patterns)
- **3 points** = 6-8 hours / 1 day (standard features, theme.json setup, simple ACF blocks)
- **5 points** = 12-16 hours / 2 days (complex features, multi-section patterns, ACF blocks with logic)
- **8 points** = 24-32 hours / 3-4 days (major features, custom blocks with InnerBlocks)
- **13 points** = 40-80 hours / 1-2 weeks (epics, dynamic blocks with REST API integration)
- **21 points** = 80-120 hours / 2-3 weeks (large epics, complex block libraries)
- **34+ points** = Must be decomposed into smaller stories

**Block Theme Foundation** (5-8 points, 20-32 hours):
- theme.json v3 configuration: 3-5 points (12-20 hours)
- Basic templates (index, single, page, 404): 2-3 points (8-12 hours)
- Header/footer template parts: 1-2 points (4-8 hours)

**Block Pattern Creation** (1-5 points per pattern):
- Simple pattern (3-5 core blocks, single section): 1-2 points (2-4 hours)
- Moderate pattern (6-10 core blocks, multi-section): 2-3 points (4-8 hours)
- Complex pattern (10+ blocks, nested groups, advanced styling): 3-5 points (8-20 hours / 1-2 days)

**Custom Gutenberg Block Development** (3-21 points):
- Simple static block (no backend, basic UI): 3-5 points (12-20 hours / 1-2 days)
- Block with InnerBlocks (nested content, container pattern): 8-13 points (32-80 hours / 3-5 days to 1-2 weeks)
- Dynamic block with REST API (backend logic, data fetching): 13-21 points (80-120 hours / 1-3 weeks)

**ACF Block Development** (2-5 points):
- Simple ACF block (PHP template, basic fields): 2-3 points (4-8 hours)
- Complex ACF block (conditional logic, repeaters, relationship fields): 3-5 points (12-20 hours / 1-2 days)

**Performance Optimization** (5-13 points):
- Core Web Vitals optimization (image optimization, lazy loading, critical CSS): 5-8 points (20-32 hours)
- Asset optimization (minification, concatenation, tree shaking): 3 points (12 hours)
- Caching strategy (object cache, page cache, CDN): 5 points (20 hours)

**Hour Calculation for CSV Export:**
When the csv-exporter skill populates the "Estimated time" column:
- For 1-2 points: Use exact hours (e.g., "2h", "4h")
- For 3+ points: Use hour ranges (e.g., "6-8h", "12-16h") or days (e.g., "1 day", "2-3 days")
- Format examples: "4h", "1 day", "2-3 days", "12-16h", "1-2 weeks"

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
- "Create an FRD for a WordPress marketing site with Core Web Vitals optimization"
- "Plan a WordPress block theme project with custom ACF blocks for a real estate site"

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

## WordPress-Specific Deliverables

For WordPress block theme projects, the FRD will include specialized sections and analysis:

### WordPress Example FRD Requirements

**FR-001: Homepage Hero Block Pattern [MUST HAVE]**
- **Implementation**: Cover block + Group + Heading + Paragraph + Buttons
- **Story Points**: 2 points (4 hours)
- **Justification**: Core blocks sufficient, no custom block needed
- **Alternatives Considered**: Custom block - Rejected (3-5x development time for same result)

**FR-002: Interactive Product Showcase Custom Block [SHOULD HAVE]**
- **Why Custom**: Interactive filtering, WooCommerce REST API integration, complex state management
- **Story Points**: 13 points (40-80 hours / 1-2 weeks)
- **Implementation**: Dynamic block with React frontend and REST API backend
- **Alternatives Considered**:
  - Query Loop block - Rejected (cannot achieve custom filtering UX requirements)
  - ACF block - Rejected (complex interactivity requires React state management)

**FR-003: Team Member ACF Block [SHOULD HAVE]**
- **Why ACF**: Simple repeating fields (name, title, bio, photo), PHP template faster than React
- **Story Points**: 3 points (6-8 hours / 1 day)
- **ACF Fields**: Text (name, title), Textarea (bio), Image (photo), URL (LinkedIn)
- **Alternatives Considered**: Native Gutenberg block - Rejected (ACF approach 2-3x faster for field-heavy blocks)

**TR-001: theme.json Configuration [MUST HAVE]**
- **Configuration**: Color palette (6 colors), typography scale (5 sizes), spacing scale (8 sizes), layout settings (contentSize: 720px, wideSize: 1200px)
- **Story Points**: 5 points (12-16 hours / 2 days)
- **Deliverables**: Complete theme.json v3 with documented customization guide

**NFR-001: Core Web Vitals Performance Budget [MUST HAVE]**
- **Targets**: LCP < 2.5s, INP < 200ms, CLS < 0.1
- **Implementation**: Image optimization (WebP, lazy loading), critical CSS inlining, JS deferral, font optimization
- **Story Points**: 8 points (24-32 hours / 3-4 days)
- **Testing**: Lighthouse audits every sprint, real-world monitoring on staging
- **Budget Enforcement**: Performance gate before production deployment

### WordPress Risk Assessment Patterns

**1. Performance Degradation from Heavy Block Usage**
- **Likelihood**: High (56% of WordPress sites fail Core Web Vitals in 2026)
- **Impact**: High (Google SEO penalty, poor user experience, high bounce rates)
- **Mitigation**:
  - Establish performance budget at project kickoff
  - Run Lighthouse audits every sprint
  - Monitor real-world Core Web Vitals on staging
  - Use performance-focused hosting (object cache, CDN)
- **Contingency**: +5-8 points (20-32 hours) for remediation if budget exceeded
- **Prevention**: Performance gate before merging features

**2. Scope Creep: Custom Blocks Instead of Patterns**
- **Likelihood**: Medium-High (developer preference for code over composition)
- **Impact**: High (3-5x development time, missed deadlines, budget overruns)
- **Mitigation**:
  - Enforce pattern-first decision framework (core → pattern → ACF → custom)
  - Require written justification for custom blocks
  - Code review checkpoint: "Could this be a pattern instead?"
  - Client education on block vs pattern trade-offs
- **Prevention**: Include block decision matrix in technical review phase

**3. Editor Training Gap (Block Theme Complexity)**
- **Likelihood**: Medium (block themes more complex than classic themes)
- **Impact**: Medium (support burden, incorrect content entry, site breakage)
- **Mitigation**:
  - Create documented pattern library with screenshots
  - Provide video training on block editor and patterns
  - Lock critical layout blocks to prevent accidental changes
  - Create editor style guide with do's and don'ts
- **Contingency**: +2-3 points (8-12 hours) for additional training materials

### WordPress Success Criteria

**Technical Success Metrics:**
- ✅ Core Web Vitals Pass: LCP < 2.5s, INP < 200ms, CLS < 0.1 (measured on 3G and 4G)
- ✅ Lighthouse Performance: > 90 (desktop), > 70 (mobile)
- ✅ WCAG 2.1 Level AA compliance verified via automated and manual testing
- ✅ Theme passes WordPress Theme Check plugin with zero errors
- ✅ Zero high/critical security vulnerabilities (via WPScan or similar)
- ✅ Block patterns validated across latest 2 major WordPress versions

**WordPress-Specific Success Gates:**
- ✅ Block patterns documented with screenshots and usage instructions
- ✅ Custom blocks (if any) have README with usage examples and props documentation
- ✅ theme.json documented with customization guide for future developers
- ✅ Editor training materials complete (videos, documentation, pattern library)
- ✅ Performance budget enforced (no feature merged that degrades Core Web Vitals)
- ✅ Plugin count ≤ 15 (documented justifications for each plugin)

**Functional Success Gates:**
- ✅ All MUST HAVE requirements implemented and tested
- ✅ 80%+ of SHOULD HAVE requirements implemented
- ✅ Client UAT sign-off received
- ✅ Editor training completed with 90%+ satisfaction score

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
- [WordPress Block Themes Guide](../docs/wordpress-block-themes.md) - WordPress block theme best practices, Core Web Vitals, block vs pattern decisions
- [Story Points Guide](../docs/story-points.md) - Detailed estimation guidelines with hour conversions
