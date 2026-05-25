# Mintlify Navigation Reference

Sources: [Navigation](https://www.mintlify.com/docs/organize/navigation), [Tabs & Divisions](https://mintlify.com/docs/navigation/divisions), [Pages & Groups](https://mintlify.com/docs/navigation/pages)

## Navigation Elements

### Pages
Individual MDX files referenced as string paths (no `.mdx` extension):
```json
{ "pages": ["quickstart", "api/overview", "guides/setup"] }
```

### Groups
Organize sidebar into sections. Top-level groups always expanded; nested groups use `expanded` property:
```json
{
  "group": "Getting Started",
  "icon": "play",
  "expanded": false,
  "pages": [
    "quickstart",
    { "group": "Nested Group", "pages": ["install", "configure"] }
  ]
}
```

### Tabs
Horizontal navigation sections with separate URL paths:
```json
{
  "tab": "API Reference",
  "icon": "square-terminal",
  "pages": ["api/get", "api/post"]
}
```

Tabs can contain groups, pages, or menus (dropdowns inside tabs).

### Anchors
Persistent sidebar links (global = appear across all pages):
```json
{
  "anchors": [{
    "anchor": "Documentation",
    "icon": "book-open",
    "pages": ["quickstart"]
  }]
}
```

### Dropdowns
Expandable menus at sidebar top:
```json
{
  "dropdown": "Documentation",
  "icon": "book-open",
  "pages": ["quickstart", "development"]
}
```

### Products
Multi-product documentation divisions:
```json
{
  "product": "Core API",
  "icon": "api",
  "groups": [{ "group": "Getting Started", "pages": ["quickstart"] }]
}
```

## mint.json Format (Legacy)

Tabs and navigation are separate top-level fields. Tab `url` must match first segment of page paths.

```json
{
  "$schema": "https://mintlify.com/schema.json",
  "name": "Project Name",
  "logo": { "dark": "/logo/dark.svg", "light": "/logo/light.svg" },
  "favicon": "/favicon.svg",
  "colors": {
    "primary": "#0ea5e9",
    "light": "#38bdf8",
    "dark": "#0284c7",
    "anchors": { "from": "#hex", "to": "#hex" }
  },
  "topbarLinks": [{ "name": "Link", "url": "https://..." }],
  "topbarCtaButton": { "name": "Button", "url": "https://..." },
  "tabs": [
    { "name": "Backend", "url": "backend" },
    { "name": "Reference", "url": "reference" }
  ],
  "navigation": [
    {
      "group": "Overview",
      "pages": ["introduction", "quickstart", "architecture"]
    },
    {
      "group": "Backend",
      "pages": [
        "backend/server-setup",
        {
          "group": "Services",
          "pages": [
            "backend/services/firebase",
            "backend/services/database"
          ]
        }
      ]
    }
  ],
  "footerSocials": { "github": "https://github.com/org/repo" }
}
```

## docs.json Format (New)

Single recursive `navigation` object. Tabs no longer restricted to folder names.

```json
{
  "$schema": "https://mintlify.com/docs.json",
  "name": "Project Name",
  "colors": { "primary": "#0ea5e9" },
  "navigation": {
    "tabs": [
      {
        "tab": "Documentation",
        "groups": [
          {
            "group": "Getting Started",
            "pages": ["quickstart", "installation"]
          }
        ]
      },
      {
        "tab": "API Reference",
        "pages": ["api/overview", "api/endpoints"]
      }
    ]
  }
}
```

## Advanced Features

| Feature | Description |
|---------|-------------|
| **Versions** | Partition docs into selectable versions via dropdown |
| **Languages** | 30+ languages (ko, ja, zh, en, etc.) |
| **OpenAPI** | Auto-generate API endpoint pages |
| **Breadcrumbs** | `styling.eyebrows`: "breadcrumbs" or "section" |
| **Drilldown** | `interaction.drilldown`: auto-navigate on group expand |

## Nesting Rules

- Each navigation level supports one child element type
- Max 2 levels of group nesting
- Products > Tabs > Groups > Pages (hierarchy)
- Every page path must have a matching `.mdx` file

## Color Palettes

| Theme | Primary | Light | Dark |
|-------|---------|-------|------|
| Sky Blue | #0ea5e9 | #38bdf8 | #0284c7 |
| Violet | #8b5cf6 | #a78bfa | #7c3aed |
| Emerald | #10b981 | #34d399 | #059669 |
| Orange | #f97316 | #fb923c | #ea580c |
| Slate | #475569 | #64748b | #334155 |
