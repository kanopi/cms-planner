# Drupal Recipe-Based Requirements Patterns

This template provides patterns and examples for documenting Drupal recipe-based projects in Functional Requirements Documents.

## Recipe Structure Guidelines

### Self-Contained Recipes

Recipes must group ALL related configuration entities together:

**Include in recipes:**
- Content types (node types)
- Fields (field storage + field instances)
- Taxonomies (vocabulary + terms)
- Views (displays, filters, sorts)
- Pathauto patterns (URL aliases)
- Metatag defaults (SEO configuration)
- Image styles (derivative configurations)
- Display modes (view modes, form modes)
- Text formats and filters

**Do NOT include in recipes:**
- Simple config files (core.extension.yml, system.site.yml)
- Environment-specific configuration
- API keys or secrets
- Theme configuration (themes are NOT recipes)

### Recipe Naming Convention

Use flat naming with project prefix:

**Format:** `[project]_[feature]`

**Examples:**
- `saplings_person` - Person content type for provider directories
- `saplings_service` - Service taxonomy and content type
- `saplings_event` - Event content type with calendar integration
- `saplings_location` - Location content type with mapping

**Rationale:**
- Flat structure avoids nested recipe complexity
- Project prefix prevents naming conflicts
- Feature name clearly indicates purpose

### Master Recipe Pattern

Every project should have a master recipe that:

1. **Installs all dependencies** - Platform recipes, reusable recipes, custom recipes
2. **Provides demo content** - Sample data for testing and demonstration
3. **Documents installation order** - Clear sequence for dependency resolution
4. **Separates theme** - Theme is installed separately, not as part of recipe

**Example Master Recipe Structure:**
```yaml
name: Project Site Template
description: Complete site installation with all recipes and demo content
type: Site
recipes:
  # Base platform recipes
  - drupal/cms-starter
  # Reusable recipe collection
  - kanopi/saplings-person
  - kanopi/saplings-service
  - kanopi/saplings-location
  # Custom project recipes
  - project/custom-workflow
install:
  # Additional contrib modules not in recipes
  - webform
  - simple_sitemap
```

## Shared Field Storage

### What is Shared Field Storage?

Field storage is created once and reused across multiple content types. This enables:
- Consistent data structure across entities
- Shared vocabularies and references
- Unified search and filtering
- Reduced configuration complexity

### Common Shared Fields

**Contact Information:**
- `field_phone` (Telephone) - Person, Location, Organization
- `field_email` (Email) - Person, Organization, Contact Form
- `field_address` (Address) - Person, Location, Organization

**Content Relationships:**
- `field_services` (Entity Reference → Service taxonomy) - Person, Location
- `field_locations` (Entity Reference → Location nodes) - Person, Service
- `field_department` (Entity Reference → Department taxonomy) - Person, Service

**Media Fields:**
- `field_media_image` (Entity Reference → Media Image) - Multiple content types
- `field_media_document` (Entity Reference → Media Document) - Multiple content types

### Shared Field Documentation Pattern

**Format:**
```markdown
## Shared Field Storage

| Field Name | Field Type | Recipes Using | Created By | Dependencies |
|------------|------------|---------------|------------|--------------|
| field_phone | Telephone | person, location, organization | saplings_person | - |
| field_services | Entity Reference (Taxonomy) | person, location | saplings_service | saplings_service must install first |
| field_department | Entity Reference (Taxonomy) | person, service | saplings_person | - |
```

**Installation Order Based on Shared Fields:**
1. `saplings_service` (creates field_services taxonomy)
2. `saplings_person` (uses field_services, creates field_phone)
3. `saplings_location` (uses field_services, field_phone)

### Shared Field Conflict Resolution

**Problem:** Multiple recipes try to create the same field storage

**Solution:**
1. **Primary Recipe** - One recipe creates the field storage
2. **Dependent Recipes** - Other recipes only create field instances
3. **Installation Order** - Document and enforce via master recipe
4. **Testing** - Verify installation in clean environment

**Example:**
```markdown
### FR-002: field_services Shared Field

**Primary Recipe:** saplings_service
**Creates:** field_services (Entity Reference to Service taxonomy)

**Dependent Recipes:**
- saplings_person (adds field_services to Person content type)
- saplings_location (adds field_services to Location content type)

**Installation Requirement:** saplings_service MUST be installed before saplings_person or saplings_location
```

## Recipe Dependency Patterns

### Types of Dependencies

**1. Base Platform Recipes**
- `drupal/cms-starter` - Basic Drupal CMS functionality
- `drupal/cms-blog` - Blog content type and configuration
- `drupal/cms-events` - Events system

**2. Reusable Recipe Collections**
- Saplings recipes (Kanopi's reusable recipe collection)
- Community recipe packages
- Organization-specific recipe libraries

**3. Project-Specific Custom Recipes**
- Custom workflows
- Specialized content types
- Integration configurations

### Dependency Documentation Pattern

**Format:**
```markdown
## Recipe Dependencies

### Base Platform Dependencies
- **drupal/cms-starter** - Required for base field storage (field_body, field_summary)
- **drupal/cms-taxonomy** - Required for taxonomy infrastructure

### Reusable Recipe Dependencies
- **kanopi/saplings-person** - Provides Person content type and field_phone
- **kanopi/saplings-service** - Provides Service taxonomy and field_services

### Installation Sequence
1. drupal/cms-starter (base platform)
2. drupal/cms-taxonomy (taxonomy system)
3. kanopi/saplings-service (creates field_services)
4. kanopi/saplings-person (creates field_phone, uses field_services)
5. kanopi/saplings-location (uses field_services, field_phone)
6. project/custom-workflow (uses all above)
```

### Dependency Diagram

Include a visual dependency diagram in the FRD appendix:

```
[drupal/cms-starter]
        ↓
[drupal/cms-taxonomy]
        ↓
[kanopi/saplings-service] → creates field_services
        ↓
[kanopi/saplings-person] → creates field_phone, uses field_services
        ↓
[kanopi/saplings-location] → uses field_services, field_phone
        ↓
[project/site-master] → installs all recipes + demo content
```

## Recipe Requirement Format

Use this format for documenting recipes in the Functional Requirements section:

### Template

```markdown
## FR-XXX: [recipe_name] Recipe [PRIORITY]

**Purpose:** [Brief description of what this recipe provides]

**Recipe Structure:**
- Content Type: [Name and description]
- Taxonomies: [List vocabularies]
- Fields:
  - field_name (Shared/Local, Type): Description
- Views: [List views and their purpose]
- Pathauto: [URL pattern]
- Image Styles: [List custom image styles]
- Metatag Defaults: [SEO configuration]

**Story Points:** X points
- Recipe creation and configuration export: X points
- Shared field coordination: X points
- Views and display configuration: X points
- Testing in clean environment: X points
- Documentation (README, demo content): X points

**Dependencies:**
- Requires: [List required recipes]
- Provides: [List fields/config provided to other recipes]

**Testing Checklist:**
- [ ] Recipe installs cleanly in fresh Drupal installation
- [ ] All configuration entities created correctly
- [ ] Shared fields coordinate properly with other recipes
- [ ] Views display data correctly
- [ ] Pathauto patterns generate proper URLs
- [ ] Demo content displays as expected
```

### Example: Provider Directory Recipe

```markdown
## FR-001: saplings_person Recipe [MUST HAVE]

**Purpose:** Provider/staff directory with biographical information, services, and locations

**Recipe Structure:**
- Content Type: Person
  - Fields for name, bio, credentials, contact info
  - Media reference for headshot photo
- Taxonomies:
  - Specialties (medical/professional specializations)
  - Languages (languages spoken)
- Fields:
  - field_name_first (Local, Text): First name
  - field_name_last (Local, Text): Last name
  - field_credentials (Local, Text): Professional credentials (MD, PhD, etc.)
  - field_bio (Local, Text Long): Biography/description
  - field_phone (SHARED, Telephone): Contact phone number
  - field_email (SHARED, Email): Contact email
  - field_services (SHARED, Entity Reference → Service taxonomy): Services provided
  - field_locations (SHARED, Entity Reference → Location nodes): Practice locations
  - field_department (SHARED, Entity Reference → Department taxonomy): Department/division
  - field_headshot (Local, Entity Reference → Media Image): Photo
- Views:
  - Provider Directory: Filterable list with search, specialty, location filters
  - Provider Detail: Full profile with contact info and appointment scheduling
- Pathauto: `/providers/[node:title]`
- Image Styles:
  - person_headshot (300×300, crop): Directory listings
  - person_headshot_large (600×600, crop): Detail pages
- Metatag Defaults: Provider-specific meta descriptions and Open Graph tags

**Story Points:** 13 points
- Recipe creation and configuration export: 5 points
- Shared field coordination (field_phone, field_services, field_locations): 3 points
- Views configuration (directory + detail): 3 points
- Testing in clean environment: 1 point
- Documentation (README, demo content with 10 sample providers): 1 point

**Dependencies:**
- Requires:
  - drupal/cms-starter (base field storage: field_body, field_summary)
  - kanopi/saplings-service (provides field_services taxonomy)
  - kanopi/saplings-location (provides field_locations references)
- Provides:
  - field_phone (Telephone field storage for other recipes)
  - field_email (Email field storage for other recipes)
  - field_department (Department taxonomy for other recipes)

**Installation Order:**
1. drupal/cms-starter
2. kanopi/saplings-service (creates field_services)
3. kanopi/saplings-location (creates field_locations)
4. kanopi/saplings-person (creates field_phone, field_email, field_department)

**Testing Checklist:**
- [ ] Recipe installs without errors in fresh Drupal 10.x installation
- [ ] Person content type created with all fields
- [ ] Specialties and Languages taxonomies created with sample terms
- [ ] Shared fields (field_services, field_locations) work correctly
- [ ] Provider Directory view displays and filters work
- [ ] Pathauto generates URLs like `/providers/john-smith`
- [ ] Image styles render headshots at correct dimensions
- [ ] Demo content (10 sample providers) displays correctly
```

## Estimation Considerations for Recipes

### Recipe Creation Complexity Factors

**Simple Recipe (5-8 points):**
- Single content type
- 5-10 fields (mostly local, 1-2 shared)
- 1-2 views
- Basic pathauto pattern
- Minimal dependencies

**Moderate Recipe (8-13 points):**
- 1-2 content types
- 10-20 fields (mix of local and shared)
- 2-4 views with filters
- Multiple taxonomies
- Shared field coordination with 2-3 other recipes
- Custom image styles

**Complex Recipe (13-21 points):**
- 2-3 content types
- 20+ fields (significant shared field coordination)
- 4+ views with complex displays
- Multiple taxonomies with hierarchies
- Integration with external systems
- Custom display modes
- Extensive metatag configuration

### Story Point Breakdown by Recipe Task

**Recipe Creation Tasks:**
- Configuration export and recipe.yml creation: 1-2 points
- Testing installation in clean environment: 1 point per test cycle
- Documentation (README): 1 point
- Demo content creation: 1-2 points (depends on complexity)

**Shared Field Coordination:**
- Simple field reuse (1-2 recipes): 1 point
- Moderate coordination (3-4 recipes): 2 points
- Complex coordination (5+ recipes, multiple dependencies): 3-5 points

**Views Configuration:**
- Simple list view: 1 point
- Filtered view with search: 2 points
- Complex view with multiple displays and exposed filters: 3-5 points

## Common Recipe Patterns

### Provider/Staff Directory Pattern

**Recipes:**
- `project_person` - Person content type
- `project_service` - Service taxonomy
- `project_location` - Location content type

**Shared Fields:**
- field_services (created by project_service, used by project_person and project_location)
- field_phone (created by project_person, used by project_location)

### Service Catalog Pattern

**Recipes:**
- `project_service_category` - Taxonomy for categorization
- `project_service` - Service content type with pricing and descriptions
- `project_service_area` - Service area/territory taxonomy

**Shared Fields:**
- field_service_category (created by project_service_category, used by project_service)
- field_service_area (created by project_service_area, used by project_service and project_location)

### Event Calendar Pattern

**Recipes:**
- `project_event_type` - Event type taxonomy
- `project_event` - Event content type with date/time fields
- `project_venue` - Venue/location content type

**Shared Fields:**
- field_event_type (created by project_event_type, used by project_event)
- field_venue (created by project_venue, used by project_event)

## Testing Recipe Installation

### Clean Environment Testing

**Process:**
1. Start with fresh Drupal installation (no existing configuration)
2. Install recipes in documented order
3. Verify all configuration entities created
4. Test shared field coordination
5. Verify views display correctly
6. Test pathauto URL generation
7. Import demo content
8. Verify complete functionality

**Testing Script Example:**
```bash
# 1. Fresh Drupal install
composer create-project drupal/recommended-project test-site
cd test-site
drush site:install minimal --yes

# 2. Install recipes in order
drush recipe saplings/service
drush recipe saplings/person
drush recipe saplings/location
drush recipe project/site-master

# 3. Verify configuration
drush config:status
drush entity:list node_type
drush entity:list taxonomy_vocabulary

# 4. Import demo content
drush default-content:import project_demo

# 5. Verify views
drush views:list
drush cache:rebuild
```

### Common Recipe Issues and Solutions

**Issue: Shared field already exists**
- **Cause:** Recipe tries to create field storage that already exists
- **Solution:** Make one recipe the primary creator, others only add instances
- **Prevention:** Document shared fields and installation order clearly

**Issue: Missing field storage**
- **Cause:** Recipe tries to add field instance before storage created
- **Solution:** Install recipes in dependency order
- **Prevention:** Test installation sequence in clean environment

**Issue: Configuration import fails**
- **Cause:** Configuration dependencies not satisfied
- **Solution:** Add missing dependencies to recipe.yml
- **Prevention:** Export configuration with all dependencies included

## Appendix: Recipe Checklist

Use this checklist when documenting recipes in the FRD:

### Recipe Documentation Checklist

- [ ] Recipe name follows `[project]_[feature]` convention
- [ ] Purpose clearly stated
- [ ] All configuration entities listed (content types, fields, taxonomies, views)
- [ ] Shared fields identified and marked as SHARED
- [ ] Field storage owner documented
- [ ] Dependencies clearly listed (requires/provides)
- [ ] Installation order specified
- [ ] Story points estimated with breakdown
- [ ] Pathauto pattern documented
- [ ] Image styles listed with dimensions
- [ ] Metatag defaults documented
- [ ] Testing checklist included
- [ ] Demo content requirements specified

### Shared Field Coordination Checklist

- [ ] Shared field storage table created
- [ ] Primary recipe identified for each shared field
- [ ] Dependent recipes listed
- [ ] Installation order enforces shared field creation sequence
- [ ] Dependency diagram included in appendix
- [ ] Testing verifies shared field coordination

### Master Recipe Checklist

- [ ] All recipe dependencies listed
- [ ] Installation order documented
- [ ] Demo content installation included
- [ ] Theme installation separated from recipe installation
- [ ] Testing script provided for clean installation
- [ ] Rollback procedure documented
