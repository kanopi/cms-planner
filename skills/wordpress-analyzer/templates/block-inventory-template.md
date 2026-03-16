# Block/Pattern Inventory Template

Use this template to analyze UI components and decide between core blocks, patterns, ACF blocks, or custom Gutenberg blocks.

## Decision Matrix

| UI Component | Core Blocks | Pattern | ACF Block | Custom Block | Justification | Story Points | Hours |
|--------------|-------------|---------|-----------|--------------|---------------|--------------|-------|
| [Component Name] | ✓/-  | ✓/-  | ✓/-  | ✓/-  | Why this approach | X points | Xh or X days |

## Example: Complete Hero Section

| UI Component | Core Blocks | Pattern | ACF Block | Custom Block | Justification | Story Points | Hours |
|--------------|-------------|---------|-----------|--------------|---------------|--------------|-------|
| Hero Section | Cover, Group, Heading, Paragraph, Buttons | ✓ | - | - | Core blocks sufficient, no backend logic needed | 2 | 4h |

**Pattern Composition:**
- Cover block (background image)
- Group block (content container)
- Heading block (h1)
- Paragraph block (subheading)
- Buttons block (CTA buttons)

**Alternatives Considered:**
- Custom block: Rejected (3-5x development time for same result)
- ACF block: Rejected (no repeating fields, pattern approach simpler)

## Example: Product Showcase Grid

| UI Component | Core Blocks | Pattern | ACF Block | Custom Block | Justification | Story Points | Hours |
|--------------|-------------|---------|-----------|--------------|---------------|--------------|-------|
| Product Grid | Query Loop, Post Template | ✓ | - | - | Core blocks + Custom Post Type adequate | 3 | 1 day |

**Pattern Composition:**
- Query Loop block (fetch products CPT)
- Post Template (define product card layout)
- Post Featured Image, Post Title, Post Excerpt blocks

**Alternatives Considered:**
- Custom block with REST API: Rejected (Query Loop handles this natively)
- ACF block: Rejected (Query Loop more flexible and performant)

## Example: Team Member Directory

| UI Component | Core Blocks | Pattern | ACF Block | Custom Block | Justification | Story Points | Hours |
|--------------|-------------|---------|-----------|--------------|---------------|--------------|-------|
| Team Directory | - | - | ✓ | - | Repeating fields (name, title, bio, photo), PHP template faster than React | 5 | 2 days |

**ACF Fields:**
- Text: Name, Title
- Textarea: Bio
- Image: Photo
- URL: LinkedIn profile
- Repeater: Multiple team members

**Alternatives Considered:**
- Core blocks: Rejected (no repeating field structure)
- Pattern: Rejected (requires manual duplication for each team member)
- Custom Gutenberg block: Rejected (ACF approach 2-3x faster for field-heavy blocks)

## Example: Interactive Pricing Calculator

| UI Component | Core Blocks | Pattern | ACF Block | Custom Block | Justification | Story Points | Hours |
|--------------|-------------|---------|-----------|--------------|---------------|--------------|-------|
| Pricing Calculator | - | - | - | ✓ | Complex interactivity, state management, real-time calculations require React | 13 | 1-2 weeks |

**Custom Block Features:**
- React state management for user inputs
- Real-time price calculations
- Conditional logic based on selections
- REST API integration for dynamic pricing rules

**Alternatives Considered:**
- Core blocks: Rejected (no interactivity or state management)
- Pattern: Rejected (requires backend logic and state)
- ACF block: Rejected (complex JavaScript/React required, ACF templating insufficient)

## Decision Framework Summary

**Pattern-First Workflow:**
1. **Try Core Blocks First** - 90+ blocks available in WordPress 6.8+
2. **Compose Patterns Second** - Combine core blocks into layouts
3. **Use ACF Blocks Third** - When repeating fields or backend logic needed
4. **Build Custom Blocks Last** - Only for truly interactive or complex features

**Cost Comparison:**
- **Core Block Pattern**: 2-8 hours (1-5 points)
- **ACF Block**: 4-20 hours (2-5 points)
- **Custom Gutenberg Block**: 12-120 hours (3-21 points)

**Time Multiplier:**
- Pattern → ACF: 2-3x
- Pattern → Custom: 3-10x
- ACF → Custom: 2-5x

## Common Patterns (Use Core Blocks)

These should ALWAYS be patterns unless truly exceptional requirements exist:

- **Hero sections**: Cover + Group + Heading + Button
- **Feature grids**: Columns + Group + Heading + Paragraph + Image
- **Testimonials**: Quote + Group + Heading + Paragraph + Image
- **CTAs**: Group + Heading + Paragraph + Buttons
- **Team bios**: Columns + Image + Heading + Paragraph
- **Stats sections**: Columns + Heading + Paragraph
- **Logo grids**: Gallery block or Columns + Image
- **FAQ accordions**: List + Details/Summary (HTML block)

## When to Use ACF Blocks

- **Repeating structured content**: Team members, locations, products
- **Complex field types**: Relationship fields, post objects, taxonomies
- **Conditional logic**: Show/hide fields based on selections
- **PHP template approach**: Faster than React for field-heavy blocks
- **Client-side editing**: ACF fields in block editor

## When to Use Custom Gutenberg Blocks

- **Interactive UI**: Tabs, accordions, sliders with state management
- **REST API integration**: Dynamic data fetching
- **Complex InnerBlocks**: Nested block patterns with validation
- **Third-party APIs**: Payment gateways, maps, booking systems
- **No suitable alternative**: Core blocks and patterns truly insufficient

## Checklist Before Custom Block Development

Before approving custom block development, verify:

- [ ] Core blocks cannot achieve this (tried all 90+ blocks)
- [ ] Patterns cannot achieve this (tried composition)
- [ ] ACF blocks cannot achieve this (tried with ACF PRO)
- [ ] Interactivity or state management truly required
- [ ] Client/stakeholder aware of 3-10x cost vs pattern approach
- [ ] Maintenance plan in place (who will update this block?)
- [ ] Documentation will be provided (README, usage examples)
- [ ] Testing plan includes editor experience and accessibility

---

**Template Version**: 1.0.0
**Last Updated**: 2026-03-16
**For**: WordPress 6.8+, Block Themes, Full Site Editing
