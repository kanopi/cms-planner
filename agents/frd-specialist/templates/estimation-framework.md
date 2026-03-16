# Story Point Estimation Framework

This template provides detailed guidelines for estimating software development work using story points and the Fibonacci sequence.

## Story Point Scale: Fibonacci Sequence

Use the Fibonacci sequence for estimation to account for increasing uncertainty with larger tasks:

**1, 2, 3, 5, 8, 13, 21, 34+**

The gaps between numbers increase as tasks get larger, reflecting the reality that larger tasks have more uncertainty and are harder to estimate accurately.

## Story Point Definitions

### 1 Point - Trivial Change
**Time estimate:** <2 hours
**Complexity:** Minimal
**Risk:** Very low
**Uncertainty:** Almost none

**Characteristics:**
- Simple text or configuration change
- Minor styling adjustment
- Update existing content
- No testing complexity
- Clear implementation path

**Examples:**
- Update footer copyright year
- Change button color in CSS
- Update text on a page
- Add a simple link to navigation
- Fix typo in code or documentation

**When to use:**
- Task is completely straightforward
- No dependencies on other work
- No architecture decisions needed
- Can be done in one sitting

---

### 2 Points - Small Feature
**Time estimate:** 2-4 hours
**Complexity:** Low
**Risk:** Low
**Uncertainty:** Minimal

**Characteristics:**
- Small feature or component
- Basic bug fix
- Simple form field addition
- Limited testing requirements
- Well-understood implementation

**Examples:**
- Add form field validation (single field)
- Create basic UI component (button, card)
- Fix simple bug with known cause
- Add configuration option
- Write unit tests for simple function

**When to use:**
- Clear requirements
- Established patterns to follow
- Minimal integration complexity
- Straightforward testing

---

### 3 Points - Standard Feature
**Time estimate:** 4-8 hours (1 day)
**Complexity:** Moderate
**Risk:** Moderate
**Uncertainty:** Some

**Characteristics:**
- Standard feature with testing
- Moderate complexity
- Requires some design decisions
- Integration with existing systems
- Code review time included

**Examples:**
- Implement search filter with multiple criteria
- Create API endpoint with CRUD operations
- Add authentication to specific feature
- Create content type with 5-10 fields
- Write integration tests for module

**When to use:**
- Requires multiple files/components
- Some architectural decisions needed
- Testing across different scenarios required
- Standard complexity for the team

---

### 5 Points - Complex Feature
**Time estimate:** 2-3 days (12-24 hours)
**Complexity:** High
**Risk:** Moderate-High
**Uncertainty:** Moderate

**Characteristics:**
- Complex feature requiring multiple components
- Integration with external systems
- Performance considerations
- Significant testing requirements
- Multiple edge cases to handle

**Examples:**
- User authentication flow (registration + login + password reset)
- Payment gateway integration
- Complex data migration
- Multi-step form with conditional logic
- Real-time notification system (basic)

**When to use:**
- Multiple components must work together
- External dependencies involved
- Performance optimization required
- Significant edge cases to consider

---

### 8 Points - Major Feature
**Time estimate:** 3-5 days (24-40 hours)
**Complexity:** Very High
**Risk:** High
**Uncertainty:** High

**Characteristics:**
- Major feature requiring architecture decisions
- Significant research or learning
- Complex integrations
- Extensive testing requirements
- Multiple developers may need coordination

**Examples:**
- Real-time notifications system with WebSockets
- Complex reporting dashboard with multiple data sources
- Advanced search with facets and filters
- Multi-tenant architecture implementation
- Recipe-based CMS feature with shared field coordination

**When to use:**
- Requires significant architectural design
- New technology or approach for the team
- Complex state management
- Extensive test coverage needed
- High risk of unknown unknowns

---

### 13 Points - Epic
**Time estimate:** 1-2 weeks (40-80 hours)
**Complexity:** Epic-level
**Risk:** High
**Uncertainty:** Very High

**Characteristics:**
- Epic-level work that should typically be broken down
- Multiple related features
- Cross-cutting concerns
- Extensive coordination required
- Multiple phases of implementation

**Examples:**
- Complete user management system (auth + profiles + permissions + admin)
- Full e-commerce checkout flow (cart + payment + order + confirmation)
- Complete recipe-based content model (3-4 recipes with dependencies)
- Admin dashboard with analytics and reporting

**When to use:**
- Multiple user stories involved
- Should be broken into smaller stories for sprint planning
- Requires phased delivery
- Cross-team coordination needed

**Recommendation:** Break into 3-5 point stories before sprint planning

---

### 21 Points - Large Epic
**Time estimate:** 2-3 weeks (80-120 hours)
**Complexity:** Very large epic
**Risk:** Very High
**Uncertainty:** Extreme

**Characteristics:**
- Large epic requiring decomposition
- Multiple epics bundled together
- Significant unknowns
- Requires discovery and planning
- Should be split before implementation

**Examples:**
- Complete theme development from scratch
- Full content model implementation (5+ content types, 10+ recipes)
- Major platform migration
- Complete API redesign and implementation

**When to use:**
- Multiple related epics
- Requires extensive planning phase
- Unknown technical challenges
- Must be broken down into 8-13 point epics

**Requirement:** MUST be decomposed into smaller epics (8-13 points) before sprint planning

---

### 34+ Points - Too Large
**Time estimate:** 3+ weeks (120+ hours)
**Complexity:** Unestimatable
**Risk:** Extreme
**Uncertainty:** Cannot be estimated accurately

**Characteristics:**
- Too large to estimate accurately
- Requires extensive discovery
- Multiple phases of work
- Should be broken into multiple 21-point epics

**Action Required:** Decompose into smaller epics immediately

**Examples:**
- Complete platform rebuild
- Entire application rewrite
- Large-scale migration project
- Multi-phase implementation program

---

## Velocity Calculation

### Team Velocity Formula

```
Velocity (points/sprint) = (Team size × Hours per sprint × Productive %) / Avg hours per point
```

### Example Calculation

**Given:**
- Team size: 3 developers
- Sprint length: 2 weeks (10 business days)
- Hours per developer per sprint: 80 hours
- Productive percentage: 70% (accounting for meetings, email, interruptions)
- Average hours per story point: 6 hours

**Calculation:**
```
Total team hours = 3 developers × 80 hours = 240 hours
Productive hours = 240 hours × 70% = 168 hours
Velocity = 168 productive hours / 6 hours per point = 28 points per sprint
```

**Result:** This team can complete approximately 28 story points per 2-week sprint.

### Adjusting Productive Percentage

**Productive percentage varies by:**

**70-80% - Mature Team**
- Established processes
- Minimal meetings
- Few interruptions
- Dedicated project work

**60-70% - Typical Team**
- Regular meetings
- Some context switching
- Support responsibilities
- Average distractions

**50-60% - New or Interrupted Team**
- Frequent meetings
- Learning new technology
- Multiple projects
- High interrupt rate
- Onboarding time

**40-50% - Highly Interrupted Team**
- Excessive meetings
- Multiple project context switching
- Significant support load
- Training/mentoring responsibilities

### Calibration Over Time

**Sprint 1-3: Learning Phase**
- Use conservative estimates
- Track actual vs. estimated
- Adjust velocity assumptions

**Sprint 4-6: Calibration Phase**
- Calculate actual velocity from completed work
- Adjust story point scale if needed
- Refine productive percentage

**Sprint 7+: Steady State**
- Use historical velocity for planning
- Re-calibrate quarterly
- Adjust for team changes

## Estimation Best Practices

### Include Time for Complete Work

When estimating, include time for:

**Code Implementation:**
- Writing the code
- Debugging and troubleshooting
- Refactoring for quality

**Testing:**
- Unit test writing
- Integration test creation
- Manual testing
- Bug fixes from testing

**Code Review:**
- Preparing code for review
- Responding to review feedback
- Making requested changes

**Documentation:**
- Code comments
- README updates
- API documentation
- User documentation

**Deployment:**
- Deployment preparation
- Configuration changes
- Deployment verification
- Rollback planning

### Consider Dependencies

**Estimate higher when:**
- Depends on other incomplete work
- Requires coordination with external teams
- Waiting for third-party APIs or services
- Blocked by infrastructure or environment setup

**Example:**
- Simple feature (normally 3 points) + waiting for API access = 5 points

### Factor in Complexity

**Technical Complexity:**
- New technology or framework
- Complex algorithms or logic
- Performance optimization requirements
- Security considerations

**Integration Complexity:**
- Multiple systems involved
- Data transformation required
- API compatibility challenges
- Legacy system integration

**Business Logic Complexity:**
- Many edge cases
- Complex rules or workflows
- Conditional logic
- State management

### Account for Uncertainty

**Higher points = more uncertainty:**
- Add buffer for unknown unknowns
- Larger gaps in Fibonacci sequence reflect this
- 3 vs 5 points: +67% for uncertainty
- 8 vs 13 points: +62% for uncertainty

**Reduce uncertainty through:**
- Technical spikes (1-3 points)
- Proof of concepts
- Architecture review sessions
- Breaking into smaller stories

### Use Team Velocity History

**Historical velocity is the best predictor:**
- Calculate average velocity over last 3-6 sprints
- Adjust for team changes (members added/removed)
- Account for vacation periods
- Consider tech debt paydown sprints

**Example Velocity Tracking:**
```
Sprint 1: 24 points completed
Sprint 2: 28 points completed
Sprint 3: 22 points completed (1 developer on vacation)
Sprint 4: 26 points completed
Sprint 5: 30 points completed
Sprint 6: 27 points completed

Average: 26 points per sprint (excluding vacation sprint)
Planning estimate: 25-27 points for upcoming sprints
```

### Re-estimate When Requirements Change

**Re-estimate immediately if:**
- Scope increases significantly
- New technical constraints discovered
- Dependencies change
- Team composition changes
- Technology stack changes

**Example:**
- Original: "Add user profile page" = 3 points
- New requirement: "Add user profile with photo upload and cropping" = 5 points
- Re-estimate before sprint planning

### Recipe-Specific Estimation

**For recipe-based projects, estimate separately:**

**Recipe Creation Tasks:**
- Configuration entity creation: 2-3 points
- Configuration export: 1 point
- Recipe.yml creation: 1 point

**Shared Field Coordination:**
- Simple shared field (1-2 recipes): 1 point
- Moderate coordination (3-4 recipes): 2 points
- Complex coordination (5+ recipes): 3-5 points

**Testing:**
- Clean environment testing: 1 point per recipe
- Shared field testing: 1 point
- Integration testing: 1-2 points

**Documentation:**
- README with installation instructions: 1 point
- Dependency diagram: 1 point
- Demo content creation: 1-2 points

## Estimation Patterns by Task Type

### Bug Fixes

**1 point:** Simple bug, known cause, clear fix
- Typo in code
- CSS fix for minor visual issue
- Configuration correction

**2 points:** Moderate bug, investigation needed
- Logic error in existing code
- Edge case not handled
- Integration issue with known components

**3 points:** Complex bug, significant investigation
- Intermittent issue
- Multiple system interaction
- Performance bug

**5+ points:** Very complex bug or multiple bugs
- Race condition or timing issue
- Deep architectural problem
- Requires refactoring to fix properly

### New Features

**2 points:** Trivial feature
- Add simple field
- Basic styling change
- Configuration option

**3 points:** Small feature
- New component with limited functionality
- Simple API endpoint
- Basic form

**5 points:** Standard feature
- Moderate complexity
- Multiple components
- Integration required

**8 points:** Complex feature
- Significant architecture
- Multiple integrations
- Extensive testing

**13+ points:** Epic feature
- Should be broken down
- Multiple related stories
- Cross-cutting concerns

### Technical Debt and Refactoring

**1-2 points:** Small refactoring
- Rename variables
- Extract small function
- Update comments

**3 points:** Moderate refactoring
- Extract class or module
- Reorganize file structure
- Update to new API

**5 points:** Significant refactoring
- Redesign component architecture
- Replace deprecated patterns
- Improve performance

**8+ points:** Major refactoring
- System-wide changes
- Architecture redesign
- Should be broken into smaller refactorings

### Documentation

**1 point:** Minor documentation
- README update
- Code comments
- Single page documentation

**2 points:** Moderate documentation
- API documentation
- User guide (single feature)
- Installation instructions

**3 points:** Comprehensive documentation
- Complete user manual
- Developer guide
- Multiple interconnected pages

### Testing

**1 point:** Simple test addition
- Single unit test
- Basic integration test
- Happy path test

**2 points:** Moderate test coverage
- Multiple unit tests
- Integration test with setup
- Edge case coverage

**3 points:** Comprehensive test suite
- Full feature test coverage
- E2E tests
- Multiple scenarios

## Timeline Projections

### Sprint Planning

**Given velocity and story points, calculate sprints:**

```
Sprints required = Total story points / Team velocity

Example:
Total work: 150 story points
Team velocity: 28 points/sprint
Sprints: 150 / 28 = 5.36 sprints ≈ 6 sprints
Timeline: 6 sprints × 2 weeks = 12 weeks
```

### Add Buffer for Uncertainty

**Recommended buffer percentages:**
- Well-defined project: +10-15% buffer
- Moderate uncertainty: +20-30% buffer
- High uncertainty: +30-50% buffer
- New technology: +50-100% buffer

**Example with buffer:**
```
Baseline: 12 weeks (6 sprints)
Buffer: 20% for moderate uncertainty
Total: 12 weeks × 1.20 = 14.4 weeks ≈ 15 weeks
```

### Phase-Based Planning

Break large projects into phases:

**Phase 1: Foundation (MVP)**
- 30-40 points
- 2-3 sprints
- Core functionality only

**Phase 2: Core Features**
- 50-70 points
- 3-5 sprints
- Essential features

**Phase 3: Enhanced Features**
- 40-60 points
- 3-4 sprints
- Nice-to-have features

**Phase 4: Polish and Launch**
- 20-30 points
- 2-3 sprints
- Optimization, testing, launch prep

## Common Estimation Mistakes

### Mistake 1: Forgetting Testing Time
**Problem:** Estimate only implementation, forget testing
**Solution:** Always include testing in estimates (typically +30-50%)

### Mistake 2: Ignoring Code Review
**Problem:** Don't account for review feedback and changes
**Solution:** Add 10-20% for code review cycle

### Mistake 3: Underestimating Integration
**Problem:** Treat integrated features like isolated ones
**Solution:** Add integration points (+1-3 points per major integration)

### Mistake 4: Not Breaking Down Large Items
**Problem:** Estimate 21+ point items without decomposition
**Solution:** Always break down 13+ point items before sprint planning

### Mistake 5: Ignoring Team Capacity
**Problem:** Plan sprints without considering meetings, PTO, etc.
**Solution:** Use realistic productive percentage (60-70%)

### Mistake 6: Forgetting Documentation
**Problem:** Code is done but documentation not written
**Solution:** Include documentation time in every story

### Mistake 7: Optimistic Estimation
**Problem:** Estimate best-case scenario, not typical scenario
**Solution:** Estimate for realistic scenario with normal interruptions

### Mistake 8: Not Calibrating
**Problem:** Use same story point scale from project to project
**Solution:** Calibrate scale based on team's actual velocity

## Estimation Workshop Template

Use this workshop format for team estimation sessions:

### Preparation (15 minutes)
1. Review story point scale
2. Share user story or requirement
3. Clarify requirements (questions)

### Individual Estimation (5 minutes)
1. Each team member privately estimates
2. Use planning poker cards
3. Write down assumptions

### Reveal and Discussion (10-15 minutes)
1. Everyone reveals estimate simultaneously
2. Highest and lowest explain their reasoning
3. Discuss differences in assumptions
4. Re-estimate if needed

### Consensus (5 minutes)
1. Agree on final estimate
2. Document assumptions
3. Note risks or dependencies

### Repeat for Each Story

**Tips for effective estimation:**
- Use relative sizing (compare to known stories)
- Focus on effort, not time
- Include whole team perspective
- Document why, not just the number
- Re-estimate as you learn more
