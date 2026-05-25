# MDX Parsing Pitfalls

Critical issues causing "A parsing error occurred" in Mintlify. MUST avoid.

## 1. HTML Tags Inside Code Blocks

MDX parser interprets `<br/>`, `<div>`, any HTML-like tag inside code fences as JSX.

```
BAD:
```mermaid
graph TB
    A[Label<br/>Line 2] --> B
```

GOOD:
```mermaid
graph TB
    A[Label - Line 2] --> B
```
```

**Fix**: Replace `<br/>` with ` - ` in mermaid labels. Never use HTML tags inside code fences.

## 2. Markdown Lists Before JSX Closing Tags

List items (`-`, `*`) before `</Tab>`, `</Card>`, `</Step>` cause parser conflict.

```
BAD:
<Tab title="Example">
  - Item 1
  - Item 2

  </Tab>

GOOD (inline):
<Tab title="Example">
Item 1 | Item 2 | Item 3

  </Tab>

GOOD (add paragraph after list):
<Tab title="Example">

- Item 1
- Item 2

Above items describe the feature.
</Tab>
```

## 3. Unclosed JSX Tags

Every opening tag needs matching close. Self-closing must use `/>`.

```
BAD: <Info>text<br>more</Info>
GOOD: <Info>Text. More text.</Info>
```

## 4. Curly Braces in Content

`{` and `}` are JSX expression delimiters. Escape with `\{` `\}` or use backticks.

## 5. Empty JSX Components

Some components require children content.

```
BAD: <Card title="X" icon="gear"></Card>
GOOD: <Card title="X" icon="gear">Description.</Card>
```

## 6. Indentation Inside JSX

Markdown in JSX components should NOT be indented >2 spaces (becomes code block).

```
BAD (code block):
<Tab title="Example">
    ## Heading
    Some text
</Tab>

GOOD:
<Tab title="Example">
## Heading
Some text
</Tab>
```

## Prevention Checklist

- [ ] No `<br/>` or HTML tags inside code fences
- [ ] No markdown lists before JSX closing tags
- [ ] All JSX tags properly closed
- [ ] No bare `{` `}` in prose
- [ ] Frontmatter has `title` and `description`
- [ ] Mermaid labels use ` - ` not `<br/>`
