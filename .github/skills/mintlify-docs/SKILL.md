---
name: mintlify-docs
description: "Generate or update Mintlify documentation sites from source code. Use when user asks to create docs, build documentation site, generate MDX files, set up Mintlify, design doc navigation, add doc pages, or update existing docs. Triggers: 'mintlify', 'docs site', 'documentation', 'mdx', 'mint.json', 'docs.json', 'doc page', 'write docs'."
---

# Mintlify Docs Generator

Generate or update a Mintlify documentation site by analyzing source code and producing navigation config + `.mdx` files. Follows patterns from top-tier Mintlify sites (Anthropic, Resend, Coinbase, Perplexity, Pinecone).

## Workflow

1. **Analyze** codebase structure + existing docs
2. **Design** navigation architecture (docs.json or mint.json)
3. **Generate** `.mdx` files via parallel agents
4. **Verify** and serve with `mintlify dev`

## Step 1: Analyze Codebase

### New site vs existing docs

First check if docs already exist:

```
docs/mint.json or docs/docs.json exists?
  YES → Update mode: read existing nav, identify gaps, add/update pages
  NO  → New site mode: full generation from scratch
```

### Scan for doc sources

Map project structure to documentation sections dynamically — don't assume fixed paths. Look at:

- Source directories (identify services, utils, components, etc.)
- `wiki/`, `*.md`, `_tasks/`, `CLAUDE.md`, `README.md` for existing content
- Config files for reference documentation
- Package/dependency files for setup guides

## Step 2: Design Navigation

See `references/navigation.md` for complete Mintlify navigation reference (tabs, groups, pages, anchors, dropdowns, products).

Key rules:
- Navigation path = file path relative to `docs/` without `.mdx` extension
- Tab `url` matches first segment of page paths (mint.json) or tab contains its own pages (docs.json)
- Max 2 levels of group nesting
- Every navigation path must have a corresponding `.mdx` file

### Multi-entry landing page

Top-tier docs offer 3-4 entry pathways on the introduction page using `<CardGroup>`:

```mdx
---
title: "Project Name"
description: "One-line project description"
---

<CardGroup cols={3}>
  <Card title="Quickstart" icon="rocket" href="/quickstart">
    Get running in 5 minutes
  </Card>
  <Card title="Core Concepts" icon="book" href="/concepts/overview">
    Understand the architecture
  </Card>
  <Card title="API Reference" icon="square-terminal" href="/api-reference">
    Explore endpoints
  </Card>
</CardGroup>
```

Entry points can be organized by:
- **By role**: Developer / Admin / End user
- **By task**: "Build X," "Deploy Y," "Monitor Z"
- **By technology**: Language/framework quickstarts
- **By product area**: Feature-based cards

### Progressive disclosure funnel

Structure pages in a discovery funnel — each level reveals more detail:

```
Landing Hub (Cards) → Category (Grouped links) → Tutorial (Steps) → Reference (API)
```

### Navigation examples

**docs.json (recommended):**
```json
{
  "$schema": "https://mintlify.com/docs.json",
  "name": "Project",
  "colors": { "primary": "#0ea5e9" },
  "navigation": {
    "tabs": [{
      "tab": "Guides",
      "icon": "book",
      "groups": [
        { "group": "Getting Started", "pages": ["quickstart", "installation"] },
        { "group": "Core Concepts", "pages": ["concepts/architecture", "concepts/auth"] }
      ]
    }, {
      "tab": "API Reference",
      "icon": "square-terminal",
      "groups": [
        { "group": "Endpoints", "pages": ["api/users", "api/products"] }
      ]
    }]
  }
}
```

**mint.json (legacy but widely used):**
```json
{
  "$schema": "https://mintlify.com/schema.json",
  "name": "Project",
  "colors": { "primary": "#0ea5e9" },
  "tabs": [{ "name": "Backend", "url": "backend" }],
  "navigation": [{
    "group": "Overview",
    "pages": ["introduction", "architecture"]
  }]
}
```

## Step 3: Generate MDX Files

Use parallel Task agents (3-4) to batch-generate `.mdx` files by section.

### Choose the right content template

Before writing each page, decide its content type. See `references/content-templates.md` for full templates.

```
User needs to DO a specific task     → How-to guide (verb title, goal-driven)
User needs to LEARN something new    → Tutorial (step-by-step, builds knowledge)
User needs to UNDERSTAND why/how     → Explanation ("About X", context-driven)
User needs to LOOK UP exact details  → Reference (params, properties, specs)
```

### Quality patterns from top-tier sites

These patterns distinguish excellent docs from mediocre ones. Every generated page should follow them:

**1. Action-verb titles** — Use "Set up authentication" not "Authentication." Use "Send your first email" not "Email API." Titles tell the reader what they'll accomplish.

**2. Code-first content** — Every concept page includes a working code example in the top third of the page, not buried at the bottom. Use `<CodeGroup>` for multi-language examples:

```mdx
<CodeGroup>
```bash cURL
curl -X POST https://api.example.com/users \
  -H "Authorization: Bearer $API_KEY" \
  -d '{"name": "Jane"}'
```

```python Python
import example
client = example.Client(api_key="...")
user = client.users.create(name="Jane")
```

```typescript TypeScript
import Example from 'example';
const client = new Example({ apiKey: '...' });
const user = await client.users.create({ name: 'Jane' });
```
</CodeGroup>
```

**3. Time estimates on tutorials** — Add reading time to quickstarts: `"5 minutes"` in the description. Sets expectations and reduces bounce.

**4. Consistent card layouts for hub pages** — Every index/overview page uses `<CardGroup cols={2}>` or `cols={3}` with icon + title + one-line description. Never a plain list of links.

**5. Reusable snippets for repeated patterns** — Extract common content (auth setup, environment config, installation steps) into `/snippets/`:

```mdx
import AuthSetup from '/snippets/auth-setup.mdx';

<AuthSetup />
```

**6. Rich frontmatter for SEO and AI** — Mintlify auto-generates `llms.txt` from page descriptions. Write descriptive `description` fields on every page — they feed directly into AI discoverability:

```yaml
---
title: "Set up webhook notifications"
description: "Configure webhook endpoints to receive real-time event notifications when users sign up, make purchases, or update their profiles."
sidebarTitle: "Webhooks"
icon: "bell"
---
```

**7. Visual hierarchy with callouts (sparingly)** — Max 2-3 callouts per page. Use the right type:
- `<Tip>` for helpful shortcuts
- `<Warning>` for "this will break if..."
- `<Note>` for context that helps understanding
- `<Info>` for general information

**8. Steps for sequential procedures** — Any procedure with 3+ steps should use `<Steps>`:

```mdx
<Steps>
  <Step title="Install the SDK">
    ```bash
    npm install @example/sdk
    ```
  </Step>
  <Step title="Initialize the client">
    ```typescript
    const client = new Example({ apiKey: process.env.API_KEY });
    ```
  </Step>
  <Step title="Make your first request">
    ```typescript
    const result = await client.query("Hello!");
    console.log(result.text);
    ```
  </Step>
</Steps>
```

**9. Document the "Why" behind decisions** — Architecture and concept pages should explain not just *what* and *how*, but *why*. Readers who understand the reasoning can make better judgments about edge cases and trade-offs.

```mdx
## 왜 이 구조인가?

[기술적 결정에 대한 설명]

- **[장점 1]**: [구체적 이유]
- **[장점 2]**: [구체적 이유]

[대안을 선택하지 않은 이유 한 줄]
```

Documentation that only shows *what* gets outdated silently — readers can't tell if the decision still applies. Documentation that explains *why* stays useful as the system evolves because readers can evaluate whether the original reasoning still holds.

Apply this to architecture pages, concept pages, DevOps pages, and any page where a non-obvious decision was made.

### MDX page structure

```mdx
---
title: "Page Title"
description: "One-line SEO description"
---

Content using Mintlify components.
```

### Content quality rules

Each agent prompt must include these guidelines:

**Read before you write:**
- Read actual source code before writing — never guess or fabricate
- Include working code examples users can copy-paste and run
- Cross-reference related pages with meaningful link text

**Accessibility (a11y):** See `references/accessibility.md` for full guide.
- One H1 per page (from frontmatter `title`), headings sequential (H2→H3→H4, no skipping)
- Descriptive alt text on all images (1-2 sentences, specific)
- Meaningful link text (no "click here" or "learn more")
- Always specify language on code blocks
- Tables must have header rows

**Parsing pitfalls:** See `references/mdx-pitfalls.md` — critical issues that cause build failures.

### Agent batching example
- Agent 1: Landing page + quickstart + architecture overview
- Agent 2: Core concepts + tutorials (with `<Steps>`)
- Agent 3: How-to guides + integration pages
- Agent 4: API reference + configuration reference

### Components reference

See `references/mdx-components.md` for available components (Card, Tabs, Steps, Accordion, callouts, code blocks, mermaid).

## Step 4: Verify & Serve

### Automated checks

Run in order:

```bash
# 1. JSON validity
python3 -m json.tool docs/mint.json

# 2. Accessibility scan
cd docs && mint a11y

# 3. Build and serve
mintlify dev --port 3030
```

### Manual verification checklist

- [ ] Landing page has multi-entry `<CardGroup>` (not just text)
- [ ] All page titles use action verbs (tutorials/guides) or "About X" (explanations)
- [ ] Every concept page has a code example in the top third
- [ ] Hub pages use `<CardGroup>` not plain link lists
- [ ] All navigation paths have matching `.mdx` files
- [ ] All `.mdx` have frontmatter with `title` + `description` (descriptive, for llms.txt)
- [ ] No `<br/>` or HTML tags inside code fences (especially mermaid)
- [ ] No markdown lists directly before `</Tab>`, `</Card>`, `</Step>` closing tags
- [ ] All JSX tags properly closed
- [ ] No bare `{` `}` in prose (escape or use backticks)
- [ ] Images have descriptive alt text
- [ ] Headings follow sequential hierarchy
- [ ] Code blocks have language specified
- [ ] Callouts used sparingly (max 2-3 per page)

### Build command

Mintlify CLI requires Node.js v18-v20. v22+ may fail.

```bash
# With nvm (node v20)
PATH="$HOME/.nvm/versions/node/v20.18.0/bin:$PATH" npx -y mintlify@latest dev --port 3030

# Without nvm
npx mintlify dev --port 3030
```

## Adding a Single Page

When adding one page to an existing docs site:

1. Decide content type (how-to / tutorial / explanation / reference)
2. Use the matching template from `references/content-templates.md`
3. Read source code relevant to the topic
4. Write the `.mdx` file following quality patterns above
5. Use action-verb title, add descriptive `description` frontmatter
6. Include code example in top third of page
7. Add the page path to navigation in mint.json / docs.json
8. Verify JSON validity and run `mint a11y`
