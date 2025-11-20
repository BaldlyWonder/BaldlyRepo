---
module_id: baldlyrepo-compositional-pattern
title: "Compositional Pattern"

type: pattern
status: draft
tags: [baldlyrepo-templates, compositional-pattern, cursor-commands, cursor-hooks, cursor-rules, governance, pattern]

module_type_display: pattern
module_layer: architecture
module_cardinality: many

created: 2025-01-20
updated: 2025-01-20
version: 1.0.0

description: >
  Reusable pattern where Cursor Commands and Cursor Hooks reference Cursor Rules and
  BaldlyRepo Templates rather than embedding behaviors, ensuring standards are defined
  once and enforced consistently.

purpose: >
  Define a reusable architectural solution for compositional governance within BaldlyRepo,
  ensuring standards are defined once and referenced consistently.

scope: >
  Covers compositional pattern structure and reference mechanisms. Does not cover
  specific implementation details.

relationships:
  depends_on: [baldlyrepo-governance-overview]
  uses: []
  informs: [baldlyrepo-multi-layer-governance-pattern]
  constrains: []
  refers_to: []
  replaces: []
---

# Compositional Pattern

## Purpose

Cursor Commands and Cursor Hooks reference Cursor Rules and BaldlyRepo Templates rather than embedding behaviors. This ensures standards are defined once and enforced consistently across all governance components.

## Core Idea

Instead of embedding standards directly in Cursor Commands or Cursor Hooks, components reference Cursor Rules and BaldlyRepo Templates. This creates a compositional system where:

- Standards are defined once in Cursor Rules and BaldlyRepo Templates
- Cursor Commands reference Cursor Rules for behavioral constraints
- Cursor Hooks reference Cursor Rules and BaldlyRepo Templates for validation
- Changes to standards propagate automatically to all referencing components

## Structure

Compositional reference pattern:

```
Cursor Rules (Source of Truth)
    ↑
    │ referenced by
    │
Cursor Commands ──→ Cursor Hooks
    │                    │
    │                    │ reference
    │                    │
    └────────────────────┘
         BaldlyRepo Templates
```

### Reference Mechanisms

- **Cursor Commands → Cursor Rules**: Commands reference rules in "Applicable Rules" section
- **Cursor Commands → BaldlyRepo Templates**: Commands reference templates for structure guidance
- **Cursor Hooks → Cursor Rules**: Hooks check Standards Cursor Rules deterministically
- **Cursor Hooks → BaldlyRepo Templates**: Hooks check template compliance

## How It Works

1. **Standards Definition**: Cursor Rules and BaldlyRepo Templates define standards once

2. **Component Creation**: Cursor Commands and Cursor Hooks reference standards rather than embed them

3. **Standards Application**: Components apply referenced standards during execution

4. **Standards Updates**: Updates to Cursor Rules/Templates propagate to all referencing components

5. **Consistency**: All components enforce same standards consistently

## Benefits

- **Single Source of Truth**: Standards defined once, referenced everywhere
- **Consistency**: All components enforce same standards
- **Maintainability**: Update standards once, propagate to all components
- **Compositional**: Components reference standards, not embed behaviors
- **Discoverable**: Standards discoverable via references

## Tradeoffs

- **Reference Overhead**: Must maintain references (but enables consistency)
- **Dependency Management**: Components depend on standards (but enables single source of truth)
- **No Embedding**: Cannot embed standards directly (but this is the point—enables consistency)

## Example

A Cursor Commands referencing Cursor Rules:

```markdown
# Create System

## Applicable Rules
- @reasoning-styles-rule.mdc requires Perception, Comprehension, Projection stages
- @naming-conventions-rule.mdc enforces file naming conventions

## Activity Tasks
1. Create system directory structure (following @naming-conventions-rule.mdc)
2. Apply @reasoning-styles-rule.mdc for situational awareness
...
```

A Cursor Hooks script referencing Cursor Rules:

```bash
#!/bin/bash
# Checks markdown standards (references @markdown-standards-rule.mdc)

# Check H1 usage (from markdown-standards-rule.mdc)
if [ $(grep -c "^# " "$FILE") -gt 1 ]; then
  echo "{\"violation\": \"Multiple H1 headers\", \"rule\": \"markdown-standards-rule\"}" > violation.json
fi
```

