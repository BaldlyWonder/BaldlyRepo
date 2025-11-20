---
module_id: baldlyrepo-rules-pattern
title: "Cursor Rules Pattern"

type: pattern
status: draft
tags: [behavioral-cursor-rules, compositional-pattern, cursor-commands, cursor-commands-pattern, cursor-hooks, cursor-hooks-pattern, cursor-rules, cursor-rules-pattern, governance, pattern, rules-application-mechanisms, rules-discovery, rule, standards-cursor-rules]

module_type_display: pattern
module_layer: architecture
module_cardinality: many

created: 2025-01-20
updated: 2025-01-20
version: 1.0.0

description: >
  Reusable pattern for creating Cursor Rules that define behavioral constraints
  and quality standards, distinguishing between Behavioral Rules and Standards Rules.

purpose: >
  Define a reusable architectural solution for creating rules within BaldlyRepo,
  ensuring consistent behavioral constraints and quality standards.

scope: >
  Covers rule pattern structure, types (Behavioral vs Standards), frontmatter,
  and quality standards. Does not cover specific rule implementations.

relationships:
  depends_on: [baldlyrepo-governance-overview]
  uses: []
  informs: [baldlyrepo-command-pattern, baldlyrepo-hooks-pattern]
  constrains: []
  refers_to: []
  replaces: []
---

# Cursor Rules Pattern

## Purpose

Cursor Rules are markdown files that define behavioral constraints and quality standards, serving as the source of truth for "what is correct" and "how to reason." Cursor Rules apply automatically across Cursor Commands and systems, enforcing standards and governance.

**Key Distinction**: Cursor Rules define "how to behave" (constraints), Cursor Commands define "what to do" (procedures). Cursor Rules are referenced by Cursor Commands, not executed directly.

## Core Idea

Cursor Rules come in two distinct types that serve different purposes:

1. **Behavioral Cursor Rules**: Define HOW agents reason and think (cannot be checked deterministically)
2. **Standards Cursor Rules**: Define WHAT content must comply with (can be checked deterministically)

Cursor Rules follow a compositional pattern:
- Cursor Rules are referenced by Cursor Commands and Templates rather than embedded
- Standards are defined once and enforced consistently
- Cursor Rules provide source of truth for "what is correct"

## Structure

Cursor Rules follow this structure:

```yaml
---
rule-id: {rule-name}-rule
title: "{Rule Title}"
priority: P1-Critical | P2-High | P3-Standard | P4-Low | P5-Optional
version: 1.0.0
alwaysApply: true | false
relationships:
  prerequisite: [rule-ids]
  implements: [rule-ids]
  complements: [rule-ids]
tags: [domain, workflow-stage]
---

# Rule Title

## Purpose & Scope
What the rule governs and when it applies

## Behavioral Constraints
- Must Requirements (Critical)
- Should Standards (Strong Guidance)
- Avoid Anti-Patterns

## Quality Standards
- What to measure
- Criteria (✅ Compliant / ❌ Non-compliant)
- Validation Criteria (for Standards Rules)
```

### Cursor Rules Types

**Behavioral Cursor Rules**:
- Define HOW agents reason and think
- Cannot be checked deterministically (require agent reasoning)
- Used by Cursor Commands for reasoning guidance
- Examples: `reasoning-styles-rule.mdc`, `root-cause-analysis-rule.mdc`

**Standards Cursor Rules**:
- Define WHAT content must comply with
- Provide checkable criteria in Quality Standards sections
- Can be checked deterministically by Cursor Hooks
- Used by Cursor Hooks for detection and Cursor Commands for fix guidance
- Examples: `markdown-standards-rule.mdc`, `naming-conventions-rule.mdc`

## Dynamics / How It Works

Cursor Rules apply through four mechanisms: always-apply (automatic inclusion), pattern-matching (file-based triggers), intelligent application (context-dependent discovery), and manual application (command references). Agents discover rules via registries, command references, and pattern matching. Rules are referenced by Cursor Commands and checked by Cursor Hooks, creating a compositional governance system.


## Benefits

- **Source of Truth**: Cursor Rules define "what is correct" once
- **Consistency**: Standards enforced consistently across all Cursor Commands
- **Compositional**: Cursor Rules referenced, not embedded, enabling reuse
- **Checkable**: Standards Cursor Rules provide deterministic validation criteria
- **Discoverable**: Cursor Rules organized by priority, relationships, tags

## Tradeoffs

- **Two Types**: Must distinguish Behavioral vs Standards (but this enables appropriate enforcement)
- **Not Executable**: Cursor Rules are constraints, not procedures (but this enables composition)
- **Agent-Dependent**: Behavioral Cursor Rules require agent reasoning (but this enables flexibility)

## Boundaries

Does not cover specific rule implementations, rule creation procedures, or detailed application mechanisms. See rule reference modules for implementation details.

