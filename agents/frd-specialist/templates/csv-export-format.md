# CSV Export Format for Teamwork

This template provides complete specifications for generating Teamwork-ready CSV backlogs from Functional Requirements Documents.

## CSV Column Structure

Teamwork CSV imports require these exact column names in this order:

| Column | Data Type | Required | Purpose |
|--------|-----------|----------|---------|
| **Tasklist** | String | Yes | Phase or feature area grouping |
| **Task** | String | Yes | Task name with hierarchy prefixes |
| **Description** | Text (Markdown) | Yes | Complete ticket template with user story |
| **Assign to** | Email | No | Assignee email address |
| **Start date** | Date | No | Task start date (localized format) |
| **Due date** | Date | No | Task due date (localized format) |
| **Priority** | String | Yes | low, medium, or high |
| **Estimated time** | String | No | Time estimate (various formats supported) |
| **Tags** | String | No | Comma-separated tags |
| **Status** | String | Yes | Active, completed, or other status |

## Column Details and Requirements

### 1. Tasklist Column

**Purpose:** Groups tasks by phase, feature area, or epic

**Format:**
- Use descriptive phase names
- Match Implementation Plan phases from FRD
- Keep consistent across related tasks

**Examples:**
```
"Phase 1: Setup and Foundation"
"Phase 2: Core Features"
"Phase 3: User Management"
"Phase 4: Content Management"
"Phase 5: Polish and Launch"
```

**Best Practices:**
- Use consistent naming across project
- Include phase number for sorting
- Be descriptive but concise
- Group related work together

---

### 2. Task Column

**Purpose:** Task name with hierarchical structure

**Hierarchy Prefixes:**
- No prefix: Epic level
- `-` (single dash): Story level (first level subtask)
- `--` (double dash): Task level (second level subtask)
- `---` (triple dash): Sub-task level (third level subtask)

**Hierarchy Example:**
```csv
[EPIC] User Authentication System [13 points]
- [STORY] User Registration Flow [5 points]
-- [TASK] Create registration form component [3 points]
-- [TASK] Implement email verification [2 points]
- [STORY] User Login Flow [5 points]
-- [TASK] Create login form component [2 points]
-- [TASK] Implement JWT authentication [3 points]
- [STORY] Password Reset Flow [3 points]
-- [TASK] Create password reset request form [1 point]
-- [TASK] Implement reset token generation [1 point]
-- [TASK] Create new password form [1 point]
```

**Task Type Labels:**
- `[EPIC]` - High-level feature grouping (13+ points)
- `[STORY]` - User story or feature (3-8 points)
- `[TASK]` - Specific implementation task (1-3 points)
- `[SPIKE]` - Research or investigation task
- `[BUG]` - Bug fix task

**Story Points in Task Name:**
Include story points at end of task name: `[X points]`

**Examples:**
```
[EPIC] Provider Directory [21 points]
[STORY] Provider Search and Filtering [8 points]
[TASK] Implement search autocomplete [3 points]
[SPIKE] Research real-time notification solutions [2 points]
```

---

### 3. Description Column

**Purpose:** Complete ticket specification using standardized template

**Format:** Use the complete ticket template (markdown supported):

```markdown
## Description

> As a [user type], I need to [action] so that [benefit].

_A few sentences describing the overall goals of this work.
What is the current behavior? What is the updated/expected behavior?_

## Story Points
**X points** - Justification for the estimate

## Working With this Epic

- This Epic task will have a single integration branch/pull-request/multidev
- All internal QA will happen on Epic multidev
- Client UAT happens once entire epic is delivered and internally validated
- Epic branch merged to main once QA and UAT complete
- Multiple developers may work on this Epic simultaneously

## Acceptance Criteria
* Specific testable criteria
* e.g. Clicking outside modal closes it
* e.g. Form validation shows inline errors

## Assumptions
* Known issues or constraints
* e.g. Known Javascript error in console
* e.g. Plugin breaks on specific multidev

## Steps to Validate
1. Explicit validation steps
1. Include direct links to test sites
1. Be specific about what to test

## Affected URL
[link_to_test_site](insert_link_here)

## Designs
- Desktop: [link_to_desktop_design]
- Mobile: [link_to_mobile_design]

## Helpful Resources
List relevant documentation, references, or examples.

## Technical Details
Implementation specifics, architectural decisions, patterns to follow.

## Deployment Notes
_Notes regarding deployment. New dependencies, scripts, post-launch work._
```

**Template Sections:**

**Description** (Required)
- User story in format: "As a [user], I need to [action] so that [benefit]"
- Current vs. expected behavior
- Context and background

**Story Points** (Required)
- Points estimate
- Brief justification (complexity factors, dependencies, etc.)

**Working With this Epic** (For Epics)
- Integration branch strategy
- QA process
- UAT timing
- Merge workflow

**Acceptance Criteria** (Required)
- Specific, testable criteria
- Bullet points starting with "e.g." or "*"
- Clear success conditions

**Assumptions** (As Needed)
- Known issues
- Constraints
- Dependencies on other work

**Steps to Validate** (Required)
- Numbered list
- Explicit testing steps
- Include URLs and specific scenarios

**Affected URL** (As Needed)
- Link to test environment
- Link to staging site
- Placeholder if not yet available

**Designs** (For UI Work)
- Desktop design link
- Mobile design link
- Responsive behavior notes

**Helpful Resources** (As Needed)
- Documentation links
- API references
- Similar implementations

**Technical Details** (As Needed)
- Implementation approach
- Architecture decisions
- Code patterns to follow
- Technology choices

**Deployment Notes** (As Needed)
- New dependencies
- Configuration changes
- Database updates
- Cache clearing requirements
- Post-launch tasks

**Markdown Support:**
- Bold: `**text**`
- Italic: `_text_`
- Links: `[text](url)`
- Code: `` `code` ``
- Lists: `*` or `-` for bullets, `1.` for numbers
- Headers: `##` (avoid `#` which is used for main title)

---

### 4. Assign to Column

**Purpose:** Pre-assign tasks to team members

**Format:** Email addresses (comma-separated for multiple assignees)

**Examples:**
```csv
"developer@example.com"
"dev1@example.com,dev2@example.com"
""  (leave blank for assignment during sprint planning)
```

**Best Practices:**
- Leave blank initially unless specific expertise required
- Assign during sprint planning for better team buy-in
- Use valid Teamwork user email addresses
- Multiple assignees supported with comma separation

---

### 5. Start date Column

**Purpose:** Planned start date for task

**Format:** Follows Teamwork site localization settings

**Common Formats:**
- US: `MM/DD/YYYY` (e.g., `03/15/2026`)
- European: `DD/MM/YYYY` (e.g., `15/03/2026`)
- ISO: `YYYY-MM-DD` (e.g., `2026-03-15`)

**Best Practices:**
- Leave blank initially (assign during sprint planning)
- Set during sprint planning once work is scheduled
- Ensure format matches Teamwork site settings

---

### 6. Due date Column

**Purpose:** Target completion date for task

**Format:** Same as Start date format (site localization)

**Best Practices:**
- Leave blank initially for backlog items
- Set during sprint planning with sprint end date
- Buffer epic due dates for testing and review
- Critical path items may have fixed due dates

---

### 7. Priority Column

**Purpose:** Task priority level

**Allowed Values:**
- `high` - Must-have features, critical path, blockers
- `medium` - Should-have features, important but not blocking
- `low` - Nice-to-have features, enhancements, documentation

**Mapping from FRD Priority:**
- **MUST HAVE** → `high`
- **SHOULD HAVE** → `medium`
- **NICE TO HAVE** → `low`

**Priority Assignment Guidelines:**

**High Priority:**
- Foundation and setup work
- Blocking other features
- Critical path items
- Must-have for MVP
- Security or compliance requirements

**Medium Priority:**
- Core features for full release
- Important but not MVP-blocking
- Dependent on high-priority work
- Should-have features

**Low Priority:**
- Enhancements and polish
- Nice-to-have features
- Post-MVP features
- Documentation and training materials

---

### 8. Estimated time Column

**Purpose:** Time estimate for task completion

**Supported Formats:**
- Hours only: `25` (assumes hours)
- HH:MM format: `01:30` (1.5 hours)
- Hours with unit: `1h 15m`, `2h`, `3 hours`

**Best Practices:**
- Leave blank initially (populate during sprint planning)
- Use story points as guide (see conversion below)
- Include testing and review time
- Round to nearest 0.5 hour

**Story Points to Hours Conversion:**

For planning purposes, use these rough conversions:
- 1 point ≈ 2 hours
- 2 points ≈ 4 hours
- 3 points ≈ 6-8 hours (1 day)
- 5 points ≈ 12-16 hours (2 days)
- 8 points ≈ 24-32 hours (3-4 days)
- 13 points ≈ 40-80 hours (1-2 weeks)
- 21 points ≈ 80-120 hours (2-3 weeks)

**Note:** Actual hours vary by team velocity and complexity. Use team's historical data for accurate conversion.

---

### 9. Tags Column

**Purpose:** Categorize and filter tasks

**Format:** Comma-separated tag list (no spaces after commas)

**Required Tags:**
- `SP-X` - Story points (e.g., `SP-3`, `SP-8`, `SP-13`)
- `Phase-X` - Phase number (e.g., `Phase-1`, `Phase-2`)

**Optional Tags:**
- `MVP` - Must-have for minimum viable product
- `Frontend` - Frontend development work
- `Backend` - Backend development work
- `Design` - Design work required
- `Content` - Content creation/migration
- `Testing` - QA testing task
- `DevOps` - Infrastructure/deployment work
- `Recipe` - Drupal recipe development
- `Block` - WordPress block development

**Examples:**
```csv
"SP-8,Phase-1,MVP,Backend"
"SP-3,Phase-2,Frontend,Design"
"SP-5,Phase-1,Recipe,Content"
```

**Best Practices:**
- Always include SP-X and Phase-X tags
- Use consistent tag naming across project
- Tags are case-sensitive in Teamwork
- New tags will be created automatically if they don't exist

---

### 10. Status Column

**Purpose:** Current task status

**Allowed Values:**
- `Active` - Ready to work (default for new tasks)
- `new` - Not yet reviewed
- `completed` - Work finished

**Best Practices:**
- Set all backlog items to `Active`
- Teamwork will manage status changes during sprint
- Don't pre-mark items as completed

---

## Complete CSV Row Examples

### Example 1: Epic Task

```csv
"Phase 1: Setup","[EPIC] Provider Directory [21 points]","## Description

> As a site visitor, I need to search and browse healthcare providers so that I can find the right provider for my needs.

_This epic encompasses the complete provider directory feature including search, filtering, provider profiles, and appointment scheduling integration._

## Story Points
**21 points** - Large epic including multiple content types (Person, Service, Location), complex views with filtering, and integration with appointment system

## Working With this Epic

- This Epic task will have a single integration branch/pull-request/multidev
- All internal QA will happen on Epic multidev
- Client UAT happens once entire epic is delivered and internally validated
- Epic branch merged to main once QA and UAT complete

## Acceptance Criteria
* Provider search works with autocomplete
* Filters work: specialty, location, insurance, language
* Provider profiles display all required information
* Appointment scheduling integration functional

## Technical Details
Drupal recipe-based implementation:
- saplings_person recipe (Person content type)
- saplings_service recipe (Service taxonomy)
- saplings_location recipe (Location content type)
- Shared field coordination (field_phone, field_services, field_locations)","","","",high,"","SP-21,Phase-1,MVP,Backend,Recipe",Active
```

### Example 2: Story Task

```csv
"Phase 1: Setup","- [STORY] Provider Search and Filtering [8 points]","## Description

> As a site visitor, I need to search for providers by name and filter by specialty, location, and insurance so that I can quickly find providers that meet my needs.

_Current behavior: No provider directory exists. Expected behavior: Searchable directory with multiple filter options._

## Story Points
**8 points** - Complex view configuration with exposed filters, autocomplete search, and multiple entity relationships

## Acceptance Criteria
* Search box with autocomplete shows provider names as user types
* Specialty filter shows all available specialties
* Location filter shows all practice locations
* Insurance filter shows accepted insurance plans
* Multiple filters can be applied simultaneously
* Results update without page reload (AJAX)

## Steps to Validate
1. Navigate to /providers
1. Test search autocomplete by typing provider name
1. Apply specialty filter, verify results update
1. Apply location filter, verify results update
1. Apply multiple filters together, verify all filters work together
1. Clear filters, verify all providers shown

## Technical Details
- Views with exposed filters
- Views AJAX enabled for filter updates
- Autocomplete using Views Autocomplete Filters module
- Entity reference filters for specialty, location, insurance taxonomies","","","",high,"","SP-8,Phase-1,MVP,Frontend,Backend",Active
```

### Example 3: Task Item

```csv
"Phase 1: Setup","-- [TASK] Implement provider search autocomplete [3 points]","## Description

> As a developer, I need to implement search autocomplete for the provider directory so that users can quickly find providers by name.

_Add autocomplete functionality to the provider search field using Views Autocomplete Filters module._

## Story Points
**3 points** - Standard implementation with established module, includes testing

## Acceptance Criteria
* Search field shows autocomplete suggestions after 2 characters typed
* Suggestions include provider name and specialty
* Clicking suggestion filters to that provider
* Autocomplete works with keyboard navigation (arrows, enter)

## Steps to Validate
1. Navigate to /providers
1. Type 2 characters in search box, verify suggestions appear
1. Use arrow keys to navigate suggestions
1. Press enter to select suggestion
1. Verify results filtered to selected provider

## Technical Details
- Install Views Autocomplete Filters module
- Configure in Views exposed filter settings
- Set minimum characters to 2
- Include provider name and specialty in autocomplete results
- Enable keyboard navigation

## Deployment Notes
- New module: views_autocomplete_filters (add to composer.json)","","","",high,"","SP-3,Phase-1,MVP,Frontend",Active
```

## CSV File Structure

### File Header

The first row must contain exact column names:

```csv
Tasklist,Task,Description,Assign to,Start date,Due date,Priority,Estimated time,Tags,Status
```

### CSV Format Requirements

**Encoding:** UTF-8

**Line Endings:** Unix-style (`\n`) or Windows-style (`\r\n`)

**Field Delimiter:** Comma (`,`)

**Text Qualifier:** Double quotes (`"`)

**Escaping Quotes:** Double the quote character (`""`)

**Example with Quotes in Description:**
```csv
"Phase 1","[TASK] Update ""About Us"" page","Description here...","","","",medium,"","SP-1,Phase-1",Active
```

### Multi-line Descriptions

Descriptions can include line breaks within quoted fields:

```csv
"Phase 1","[TASK] Task name","## Description

This is a multi-line
description with line breaks.

## Acceptance Criteria
* Criterion 1
* Criterion 2","","","",high,"","SP-3,Phase-1",Active
```

## CSV Generation Best Practices

### Organization Strategy

**Organize by Phase:**
```
Phase 1: Setup and Foundation
  [EPIC] Development Environment [8 points]
  [EPIC] Content Model [13 points]

Phase 2: Core Features
  [EPIC] Provider Directory [21 points]
  [EPIC] Appointment Scheduling [13 points]

Phase 3: Enhanced Features
  [EPIC] Patient Portal [21 points]
```

**Within Each Epic:**
```
[EPIC] Provider Directory [21 points]
- [STORY] Provider Listing [8 points]
-- [TASK] Create Person content type [3 points]
-- [TASK] Create Provider Directory view [3 points]
-- [TASK] Style provider listing [2 points]
- [STORY] Provider Detail Pages [8 points]
-- [TASK] Create provider detail template [3 points]
-- [TASK] Add biography and credentials [2 points]
-- [TASK] Add contact information [2 points]
-- [TASK] Add appointment scheduling CTA [1 point]
- [STORY] Provider Search [5 points]
```

### Story Point Distribution

**Verify totals match FRD:**
- Sum of CSV story points should equal FRD total
- Epic points should equal sum of its stories
- Story points should equal sum of its tasks

**Example Validation:**
```
[EPIC] Provider Directory [21 points]
  - [STORY] Provider Listing [8 points]
    -- [TASK] Content type [3 points]
    -- [TASK] View [3 points]
    -- [TASK] Styling [2 points]
  - [STORY] Provider Detail [8 points]
    -- [TASK] Template [3 points]
    -- [TASK] Biography [2 points]
    -- [TASK] Contact [2 points]
    -- [TASK] CTA [1 point]
  - [STORY] Search [5 points]
    -- [TASK] Autocomplete [3 points]
    -- [TASK] Filters [2 points]

Validation:
Story totals: 8 + 8 + 5 = 21 ✓
Task totals: (3+3+2) + (3+2+2+1) + (3+2) = 21 ✓
Epic total: 21 ✓
```

### Priority Distribution

**Recommended distribution:**
- 40-50% High priority (must-haves, MVP)
- 30-40% Medium priority (should-haves)
- 10-20% Low priority (nice-to-haves)

**Example:**
```
Total tasks: 50
High priority: 22 tasks (44%)
Medium priority: 18 tasks (36%)
Low priority: 10 tasks (20%)
```

### Description Consistency

**Ensure all descriptions include:**
- User story (As a..., I need..., so that...)
- Story points with justification
- Acceptance criteria (specific, testable)
- Steps to validate (explicit testing steps)

**Missing sections:**
- Mark with placeholder: `[TO BE ADDED]`
- Or provide minimal content

**Example minimal description:**
```markdown
## Description
> As a developer, I need to [task] so that [benefit].

## Story Points
**2 points** - Small task with clear implementation path

## Acceptance Criteria
* Task completes successfully
* No errors in console
* Code passes review

## Steps to Validate
1. Complete task
1. Verify functionality works as expected
```

## Import Instructions for Users

Include these instructions with the CSV file:

### Before Import

1. **Verify Project Setup**
   - Project exists in Teamwork
   - You have admin permissions
   - Team members are added to project

2. **Check Email Addresses**
   - All email addresses in "Assign to" column match Teamwork users
   - Remove invalid email addresses or leave blank

3. **Review Tasklists**
   - Tasklist names will create new lists if they don't exist
   - Or map to existing lists during import

### Import Process

1. **Navigate to Import**
   - Go to project in Teamwork
   - Click Settings → Import/Export
   - Select "Import Tasks from CSV"

2. **Upload CSV**
   - Choose the generated CSV file
   - Map columns (should auto-detect)
   - Verify mapping is correct

3. **Review Options**
   - Choose tasklist mapping (create new or use existing)
   - Set default assignee if desired
   - Choose date format if applicable

4. **Import**
   - Click Import
   - Wait for confirmation
   - Review imported tasks

### After Import

1. **Verify Structure**
   - Check task hierarchy (epics → stories → tasks)
   - Verify story point tags created
   - Check priorities assigned correctly

2. **Review Tasks**
   - Scan descriptions for formatting issues
   - Verify links work
   - Check acceptance criteria clear

3. **Assign Team Members**
   - Assign unassigned tasks
   - Balance workload across team
   - Set start/due dates during sprint planning

4. **Set Up Filters**
   - Create saved filter for current sprint
   - Filter by Phase-X tags
   - Filter by SP-X tags for reporting

## Troubleshooting

### Issue: Tasks Not Hierarchical

**Cause:** Hierarchy prefixes (-, --, ---) not recognized

**Solution:**
- Verify exact prefix characters used (dash, not hyphen or other character)
- Ensure no extra spaces before prefix
- Check CSV formatting (quotes around task names)

### Issue: Descriptions Cut Off

**Cause:** Special characters or quotes not escaped properly

**Solution:**
- Ensure descriptions wrapped in double quotes
- Double any quote characters in description (`""`)
- Verify CSV encoding is UTF-8

### Issue: Tags Not Created

**Cause:** Tag format incorrect or special characters

**Solution:**
- Use simple alphanumeric tags
- No spaces in tag names (use hyphens: `Phase-1` not `Phase 1`)
- Comma separation, no spaces: `SP-3,Phase-1` not `SP-3, Phase-1`

### Issue: Story Points Don't Match FRD

**Cause:** Manual entry errors or missing tasks

**Solution:**
- Verify epic points = sum of story points
- Verify story points = sum of task points
- Check for missing tasks in CSV

### Issue: Priorities Seem Wrong

**Cause:** Inconsistent priority assignment

**Solution:**
- Review must/should/nice-to-have from FRD
- Ensure foundation work marked high priority
- Balance priority distribution (see recommendations above)

## CSV Validation Checklist

Before delivering CSV to client, verify:

- [ ] Header row present with correct column names
- [ ] All required columns populated (Tasklist, Task, Description, Priority, Status)
- [ ] Hierarchy prefixes correct (-, --, ---)
- [ ] Story points in task names match Description section
- [ ] All descriptions follow ticket template
- [ ] User stories present in all descriptions
- [ ] Acceptance criteria specific and testable
- [ ] Tags include SP-X and Phase-X for all tasks
- [ ] Priorities align with FRD (must/should/nice)
- [ ] Status set to "Active" for all tasks
- [ ] Epic story points = sum of child story points
- [ ] Total story points match FRD total
- [ ] No special characters causing CSV format issues
- [ ] UTF-8 encoding
- [ ] File named appropriately: `backlog-[project-name].csv`
