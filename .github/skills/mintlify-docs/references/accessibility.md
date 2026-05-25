# Mintlify Accessibility (a11y) Guide

Source: https://www.mintlify.com/docs/accessibility

## Core Principles (WCAG)

Documentation must be: **Perceivable, Operable, Understandable, Robust**

## MDX Writing Rules

### Heading Hierarchy
- One H1 per page (from frontmatter `title`)
- Sequential order: H2 → H3 → H4 (no skipping)
- Same-level headings should have unique names

### Images
```mdx
<!-- GOOD: descriptive alt text -->
![Screenshot of the dashboard showing three active projects](/images/dashboard.png)

<!-- BAD: vague -->
![Dashboard screenshot](/images/dashboard.png)
```
- Don't start with "Image of" (screen readers already know)
- Use "Screenshot of", "Diagram of" when context matters
- 1-2 sentences, specific and concise

### Links
```mdx
<!-- GOOD -->
Learn how to [configure your navigation](/organize/navigation).

<!-- BAD -->
[Learn more](/organize/navigation).
[Click here](/organize/navigation).
```

### Code Blocks
- Always specify language for syntax highlighting
- Provide text context before/after code blocks
- Break long examples into smaller chunks
- Comment complex logic

### Tables
- Use only for tabular data (not layout)
- Always include header row
- Keep content concise

### Color
- Don't rely on color alone to convey meaning
- Body text: minimum 4.5:1 contrast ratio
- Large text: minimum 3:1 contrast ratio

## Verification with `mint a11y`

```bash
# Full a11y scan
mint a11y

# Alt text only
mint a11y --skip-contrast

# Color contrast only
mint a11y --skip-alt-text
```

Checks: missing alt text, insufficient color contrast.

## Checklist for MDX Generation

- [ ] One H1 (title), headings sequential
- [ ] All images have descriptive alt text
- [ ] Link text is meaningful (no "click here")
- [ ] Code blocks have language specified
- [ ] Tables have header rows
- [ ] No color-only information
