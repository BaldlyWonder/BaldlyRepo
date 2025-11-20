---
module_id: baldlyrepo-architecture-framework
title: "BaldlyRepo Architecture Framework"

type: framework
status: draft
tags: [architecture, cursor-commands-pattern, cursor-rules-pattern, domain-organized-assets-pattern, framework, registry-driven-navigation-pattern, universal-system-pattern]

module_type_display: framework
module_layer: architecture
module_cardinality: many

created: 2025-01-20
updated: 2025-01-20
version: 1.0.0

description: >
  System-wide framework explaining how architectural patterns (Universal System,
  Registry-Driven Navigation, Domain-Organized Assets) integrate and work together
  to create agent-optimized repositories.

purpose: >
  Explain system-wide integration of architectural patterns and their operational
  relationships to create agent-optimized repositories.

scope: >
  Covers interactions between architectural patterns. Does not cover atomic pattern
  details (see individual pattern modules).

relationships:
  depends_on: [baldlyrepo-architecture-overview, baldlyrepo-universal-system-pattern, baldlyrepo-registry-driven-navigation-pattern]
  uses: [baldlyrepo-universal-system-pattern, baldlyrepo-registry-driven-navigation-pattern, baldlyrepo-domain-organized-assets-pattern]
  informs: [baldlyrepo-governance-framework]
  constrains: []
  refers_to: []
  replaces: []
---

# BaldlyRepo Architecture Framework

## Purpose

The BaldlyRepo Architecture Framework explains how core architectural patterns integrate to create agent-optimized repositories. The framework combines Universal System Pattern, Registry-Driven Navigation, and Domain-Organized Assets to enable scalable, maintainable, and agent-native repository structures.

## Core Principles

1. **Universal Pattern**: Every system follows identical structure, enabling agents to work across systems without learning new patterns

2. **Registry-Driven**: Agents navigate via registries, not directory scanning, scaling to large repositories

3. **Domain-Organized**: Assets grouped by semantic domain, not producer, enabling cross-system workflows

4. **Command-First**: Validation and logic start as agentic commands, not scripts

5. **Versioning in Structure**: Version information in folder structure, not filenames

## Components

### Universal System Pattern

Every system follows identical structure:
- Same directory layout
- Same file naming conventions
- Same manifest structure
- Same Cursor Commands/Cursor Rules organization

**Benefit**: Agents learn once, apply everywhere. No system-specific navigation patterns.

### Registry-Driven Navigation

Agents discover capabilities via registries:
- **system-registry.yml**: Lists all systems, types, versions, asset relationships
- **commands-registry.yml**: Lists all Cursor Commands per system, dependencies, complexity
- **asset-registry.yml**: Maps asset locations to producing/consuming systems

**Benefit**: Scales to large repositories. Agents query registries instead of scanning directories.

### Domain-Organized Assets

Assets organized by semantic domain:
```
assets/
├── execution/          # Workflow states, logs, retrospectives
├── healthcare/         # Healthcare domain content
└── legal/              # Legal domain content
```

**Benefit**: One system's output is another's input. Domain organization enables cross-system workflows.

### Command-First Validation

Validation starts as agentic Cursor Commands that reference Cursor Rules:
- Cursor Commands define the validation process
- Cursor Rules provide standards for agent reasoning
- Cursor Hooks write violation files when non-compliance detected
- Agents observe violations in next loop iteration and may reason to use Cursor Commands to fix them

**Benefit**: Observable, modifiable validation. Agents reason against Cursor Rules, not black-box scripts.

### Compositional Workflows

Cursor Commands compose into workflows via references:
- **Orchestration Cursor Commands**: Reference sub-commands
- **Sub-Commands**: Focused, reusable process templates
- **Cursor Rules**: Cross-cutting standards referenced by Cursor Commands

**Benefit**: Reusable, composable workflows. Build complex processes from simple Cursor Commands.

## Interaction Model

Systems interact through:

1. **Asset Flow**: Systems consume and produce assets organized by domain
   - Example: One system produces `assets/{domain}/`, another system consumes it

2. **Cursor Commands References**: Cursor Commands reference other Cursor Commands across systems
   - Example: `@create-system-command.md` might reference `@validate-environment-command.md` from another system

3. **Cursor Rules Application**: Cursor Rules apply across systems via references
   - Example: `reasoning-styles-rule.mdc` applies to all Cursor Commands requiring situational awareness

4. **Registry Dependencies**: `system-manifest.yml` declares system dependencies
   - Example: One system depends on another for source assets


## Benefits

- **Understandable**: Read commands like documents, not code
- **Observable**: See agents work, intervene anytime
- **Evolvable**: Refine commands based on experience
- **Composable**: Combine commands into workflows
- **Maintainable**: Update process, not implementation
- **Scalable**: Registry-driven navigation scales to large repositories
- **Agent-Native**: Built for agent execution and discovery

## Limitations and Boundaries

Does not cover atomic pattern details (see individual pattern modules). Framework describes integration, not implementation specifics.

