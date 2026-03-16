# theme.json Specification Template

Complete guide to theme.json v3 configuration for WordPress 6.8+ block themes.

## theme.json Structure Overview

```json
{
  "version": 3,
  "settings": { /* Global settings for colors, typography, spacing, layout */ },
  "styles": { /* Global and block-specific styles */ },
  "templateParts": { /* Header, footer, sidebar references */ },
  "customTemplates": { /* Custom page templates */ },
  "patterns": { /* Pattern categories */ }
}
```

## Version

Always use version 3 for WordPress 6.8+ (latest as of 2026):

```json
{
  "version": 3
}
```

**Version History:**
- **v1**: WordPress 5.8+ (basic support)
- **v2**: WordPress 5.9+ (expanded settings)
- **v3**: WordPress 6.8+ (advanced features, better performance)

## Settings

### Color Palette

Define 6-8 brand colors for consistent theming:

```json
{
  "settings": {
    "color": {
      "palette": [
        {
          "slug": "primary",
          "color": "#007bff",
          "name": "Primary"
        },
        {
          "slug": "secondary",
          "color": "#6c757d",
          "name": "Secondary"
        },
        {
          "slug": "accent",
          "color": "#17a2b8",
          "name": "Accent"
        },
        {
          "slug": "dark",
          "color": "#343a40",
          "name": "Dark"
        },
        {
          "slug": "light",
          "color": "#f8f9fa",
          "name": "Light"
        },
        {
          "slug": "white",
          "color": "#ffffff",
          "name": "White"
        }
      ],
      "gradients": [],
      "duotone": [],
      "custom": true,
      "customGradient": false
    }
  }
}
```

**Best Practices:**
- Limit to 6-8 colors (avoid overwhelming editors)
- Use semantic names (primary, secondary, not color1, color2)
- Include light/dark for backgrounds
- Test WCAG AA contrast (4.5:1 for text, 3:1 for large text)

### Typography

Define 2-3 font families and 5-7 font sizes:

```json
{
  "settings": {
    "typography": {
      "fontFamilies": [
        {
          "fontFamily": "-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif",
          "slug": "body",
          "name": "Body (System)"
        },
        {
          "fontFamily": "Georgia, serif",
          "slug": "heading",
          "name": "Heading (Serif)"
        }
      ],
      "fontSizes": [
        {
          "slug": "small",
          "size": "0.875rem",
          "name": "Small"
        },
        {
          "slug": "normal",
          "size": "1rem",
          "name": "Normal"
        },
        {
          "slug": "medium",
          "size": "1.25rem",
          "name": "Medium"
        },
        {
          "slug": "large",
          "size": "1.75rem",
          "name": "Large"
        },
        {
          "slug": "xlarge",
          "size": "2.5rem",
          "name": "Extra Large"
        }
      ],
      "lineHeight": true,
      "letterSpacing": true,
      "textDecoration": true,
      "textTransform": true,
      "fontWeight": true,
      "fontStyle": true
    }
  }
}
```

**Best Practices:**
- Use system fonts for performance (load instantly)
- Or use 2 Google Fonts max (subset, preload, font-display: swap)
- Font sizes in rem for accessibility (respects user browser settings)
- 5-7 sizes sufficient (small, normal, medium, large, xlarge)

### Spacing Scale

Define 8-10 spacing presets for consistent layouts:

```json
{
  "settings": {
    "spacing": {
      "padding": true,
      "margin": true,
      "blockGap": true,
      "spacingScale": {
        "steps": 0
      },
      "units": ["px", "em", "rem", "vh", "vw", "%"],
      "spacingSizes": [
        {
          "slug": "20",
          "size": "0.25rem",
          "name": "1"
        },
        {
          "slug": "30",
          "size": "0.5rem",
          "name": "2"
        },
        {
          "slug": "40",
          "size": "1rem",
          "name": "3"
        },
        {
          "slug": "50",
          "size": "1.5rem",
          "name": "4"
        },
        {
          "slug": "60",
          "size": "2rem",
          "name": "5"
        },
        {
          "slug": "70",
          "size": "3rem",
          "name": "6"
        },
        {
          "slug": "80",
          "size": "4rem",
          "name": "7"
        }
      ]
    }
  }
}
```

**Best Practices:**
- Use a consistent scale (0.25rem, 0.5rem, 1rem, 1.5rem, 2rem, 3rem, 4rem)
- Provide 8-10 options (not too many, not too few)
- Name numerically (1-8) or semantically (xs, sm, md, lg, xl)

### Layout Settings

Define content width constraints:

```json
{
  "settings": {
    "layout": {
      "contentSize": "720px",
      "wideSize": "1200px"
    }
  }
}
```

**Best Practices:**
- **contentSize**: 600-800px (optimal reading width for body text)
- **wideSize**: 1200-1400px (wider content like images, galleries)
- Use px for predictable layouts, or % for fluid layouts

### Custom Settings

Additional customizations:

```json
{
  "settings": {
    "border": {
      "color": true,
      "radius": true,
      "style": true,
      "width": true
    },
    "shadow": {
      "defaultPresets": true,
      "presets": [
        {
          "slug": "sm",
          "shadow": "0 1px 2px 0 rgba(0, 0, 0, 0.05)",
          "name": "Small"
        },
        {
          "slug": "md",
          "shadow": "0 4px 6px -1px rgba(0, 0, 0, 0.1)",
          "name": "Medium"
        }
      ]
    }
  }
}
```

## Styles

### Global Styles

Set default theme-wide styles:

```json
{
  "styles": {
    "color": {
      "background": "#ffffff",
      "text": "#343a40"
    },
    "typography": {
      "fontFamily": "var(--wp--preset--font-family--body)",
      "fontSize": "var(--wp--preset--font-size--normal)",
      "lineHeight": "1.6"
    },
    "spacing": {
      "padding": {
        "top": "0",
        "right": "1rem",
        "bottom": "0",
        "left": "1rem"
      }
    }
  }
}
```

### Element Styles

Style HTML elements globally:

```json
{
  "styles": {
    "elements": {
      "link": {
        "color": {
          "text": "var(--wp--preset--color--primary)"
        },
        ":hover": {
          "color": {
            "text": "var(--wp--preset--color--secondary)"
          }
        }
      },
      "h1": {
        "typography": {
          "fontFamily": "var(--wp--preset--font-family--heading)",
          "fontSize": "var(--wp--preset--font-size--xlarge)",
          "lineHeight": "1.2"
        }
      },
      "button": {
        "color": {
          "background": "var(--wp--preset--color--primary)",
          "text": "var(--wp--preset--color--white)"
        },
        "border": {
          "radius": "4px"
        },
        ":hover": {
          "color": {
            "background": "var(--wp--preset--color--secondary)"
          }
        }
      }
    }
  }
}
```

### Block-Specific Styles

Override styles for specific blocks:

```json
{
  "styles": {
    "blocks": {
      "core/heading": {
        "color": {
          "text": "var(--wp--preset--color--dark)"
        }
      },
      "core/button": {
        "border": {
          "radius": "4px"
        }
      },
      "core/group": {
        "spacing": {
          "padding": {
            "top": "2rem",
            "bottom": "2rem"
          }
        }
      }
    }
  }
}
```

## Template Parts

Reference template parts (header, footer):

```json
{
  "templateParts": [
    {
      "name": "header",
      "title": "Header",
      "area": "header"
    },
    {
      "name": "footer",
      "title": "Footer",
      "area": "footer"
    }
  ]
}
```

## Custom Templates

Define custom page templates:

```json
{
  "customTemplates": [
    {
      "name": "blank",
      "title": "Blank",
      "postTypes": ["page"]
    },
    {
      "name": "full-width",
      "title": "Full Width",
      "postTypes": ["page", "post"]
    }
  ]
}
```

## Complete Example: Marketing Site theme.json

```json
{
  "version": 3,
  "settings": {
    "color": {
      "palette": [
        { "slug": "primary", "color": "#0066cc", "name": "Primary Blue" },
        { "slug": "secondary", "color": "#ff6600", "name": "Secondary Orange" },
        { "slug": "dark", "color": "#1a1a1a", "name": "Dark Gray" },
        { "slug": "light", "color": "#f5f5f5", "name": "Light Gray" },
        { "slug": "white", "color": "#ffffff", "name": "White" }
      ],
      "custom": false
    },
    "typography": {
      "fontFamilies": [
        {
          "fontFamily": "-apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif",
          "slug": "sans",
          "name": "Sans Serif"
        }
      ],
      "fontSizes": [
        { "slug": "small", "size": "0.875rem", "name": "Small" },
        { "slug": "normal", "size": "1rem", "name": "Normal" },
        { "slug": "large", "size": "1.5rem", "name": "Large" },
        { "slug": "xlarge", "size": "2.5rem", "name": "Extra Large" }
      ]
    },
    "spacing": {
      "spacingSizes": [
        { "slug": "30", "size": "0.5rem", "name": "Small" },
        { "slug": "40", "size": "1rem", "name": "Medium" },
        { "slug": "50", "size": "2rem", "name": "Large" }
      ]
    },
    "layout": {
      "contentSize": "720px",
      "wideSize": "1200px"
    }
  },
  "styles": {
    "color": {
      "background": "#ffffff",
      "text": "#1a1a1a"
    },
    "typography": {
      "fontFamily": "var(--wp--preset--font-family--sans)",
      "fontSize": "var(--wp--preset--font-size--normal)",
      "lineHeight": "1.6"
    },
    "elements": {
      "link": {
        "color": { "text": "var(--wp--preset--color--primary)" }
      },
      "button": {
        "color": {
          "background": "var(--wp--preset--color--primary)",
          "text": "var(--wp--preset--color--white)"
        }
      }
    }
  }
}
```

## Story Point Estimation

**theme.json Complexity Levels:**

- **Basic** (3 points, 6-8 hours): Colors, typography, spacing
- **Standard** (5 points, 12-16 hours): + layout, custom settings, element styles
- **Advanced** (8 points, 24-32 hours): + block-specific styles, style variations, complex presets

---

**Template Version**: 1.0.0
**Last Updated**: 2026-03-16
**For**: WordPress 6.8+, theme.json v3
