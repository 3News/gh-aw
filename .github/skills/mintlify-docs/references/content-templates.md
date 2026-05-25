# Mintlify Content Templates

Source: https://www.mintlify.com/docs/guides/templates

Choose the right template based on content type:

| Template | Purpose | When to use |
|----------|---------|-------------|
| How-to guide | Task completion | User needs to accomplish a specific goal |
| Tutorial | Learning by doing | New user needs step-by-step learning |
| Explanation | Understanding concepts | User needs context and "why" |
| Reference | Looking up details | User needs exact specs/params |

## How-to Guide

Goal-driven, for users with some familiarity.

```mdx
---
title: "[Verb] [specific task]"
description: "[Do specific task] to [achieve outcome]."
---

Brief statement of what this guide helps accomplish.

## Prerequisites (optional)

- Required setup or configuration
- Permissions needed

## [Action-oriented heading]

1. Open [location] and navigate to [specific place]
2. Click [button or option]
3. Enter [required information]

\```language
// Code example users can copy
\```

<Tip>Practical tips to avoid common mistakes.</Tip>

## Verify the result (optional)

How to confirm task completion.

## Troubleshooting (optional)

- **Problem**: Solution or workaround
```

## Tutorial

Step-by-step learning experience for new users.

```mdx
---
title: "[Action verb] [specific outcome]"
description: "Learn how to [outcome] by [method]."
---

What users will learn and what they can do after completing this.

## Prerequisites

- Required knowledge
- Tools, accounts, or permissions

## Step 1: [First action]

Clear instructions. Explain what this accomplishes and why.

## Step 2: [Second action]

Build on previous steps. Point out progress markers.

## Step 3: [Third action]

Keep steps focused on concrete actions.

## Next steps

Summary of what was learned + logical next steps.
```

## Explanation

Context and understanding, not step-by-step instructions.

```mdx
---
title: "About [concept or feature]"
description: "Understand [concept] and how it works within [context]."
---

What this covers and why understanding it matters.

## How [concept] works

Underlying mechanics, architecture, or process.
Include diagrams where helpful.

## Why [design decision]

Context about trade-offs and alternatives considered.

## When to use [concept]

- **Use case 1**: When this makes sense
- **Not recommended for**: Better alternatives

## Relationship to other features

How this fits into the broader system.

## Common misconceptions

Address misunderstandings.
```

## Reference

Accuracy, consistency, scannability for lookups.

```mdx
---
title: "[Feature/API] reference"
description: "Complete reference for [feature] properties and options."
---

One-sentence description.

## Properties

<ParamField body="property1" type="string" required>
  Brief description.
</ParamField>

<ParamField body="property2" type="number" default="10">
  Brief description.
</ParamField>

## Examples

### Basic example

\```language title="Basic usage"
// Minimal common use case
\```

### Advanced example

\```language title="Advanced configuration"
// Multiple options configured
\```

## Response (for APIs)

<ResponseField name="field1" type="string" required>
  Description.
</ResponseField>
```

## Choosing a Template

```
User wants to DO something specific → How-to guide
User wants to LEARN something new  → Tutorial
User wants to UNDERSTAND why/how   → Explanation
User wants to LOOK UP exact details → Reference
```
