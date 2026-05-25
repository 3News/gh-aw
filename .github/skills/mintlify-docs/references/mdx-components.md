# Mintlify MDX Components

## Layout

### CardGroup + Card
```mdx
<CardGroup cols={2}>
  <Card title="Title" icon="icon-name">
    Description. Markdown supported inside.
  </Card>
  <Card title="Title 2" icon="gear" href="/link">
    Clickable card.
  </Card>
</CardGroup>
```
Icons: FontAwesome names (`server`, `database`, `bolt`, `gear`, `rocket`, `shield`, `plug`, `file-code`)

### Tabs + Tab
```mdx
<Tabs>
  <Tab title="Tab 1">
    Content. Code blocks work here.
  </Tab>
  <Tab title="Tab 2">
    More content.
  </Tab>
</Tabs>
```

### Steps + Step
```mdx
<Steps>
  <Step title="First step">
    Description with code.
  </Step>
  <Step title="Second step">
    Next description.
  </Step>
</Steps>
```

### Accordion
```mdx
<AccordionGroup>
  <Accordion title="Question">
    Answer.
  </Accordion>
</AccordionGroup>
```

## Callouts
```mdx
<Info>Informational note.</Info>
<Warning>Warning message.</Warning>
<Note>General note.</Note>
<Tip>Helpful tip.</Tip>
```

## Code Blocks

````mdx
```javascript title="filename.js"
const x = 1;
```
````

Languages: javascript, typescript, python, bash, sql, json, toml, yaml, mermaid, go, rust, etc.

## Mermaid Diagrams

````mdx
```mermaid
graph TB
    A[Start] --> B[End]
```
````

Types: graph, sequenceDiagram, erDiagram, stateDiagram-v2, flowchart, classDiagram.

## Frontmatter (Required)

```yaml
---
title: "Page Title"
description: "Brief SEO description"
---
```

Optional: `icon`, `mode` (wide), `sidebarTitle`.
