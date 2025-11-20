---
module_id: baldlyrepo-universal-system-pattern
title: "Universal System Pattern"

type: pattern
status: draft
tags: [architecture, pattern, system, universal-system-pattern]

module_type_display: pattern
module_layer: architecture
module_cardinality: many

created: 2025-01-20
updated: 2025-01-20
version: 1.0.0

description: >
  Reusable architectural pattern defining the standard structure that every system
  in a BaldlyRepo repository must follow, enabling agents to work across systems
  without learning system-specific patterns.

purpose: >
  Define a reusable architectural solution for system organization within BaldlyRepo,
  ensuring consistency and enabling agent navigation across all systems.

scope: >
  Covers the Universal System Pattern structure, directory layout, required files,
  and system types. Does not cover meta-system specialized patterns (see Meta-System Pattern).

relationships:
  depends_on: [baldlyrepo-architecture-overview]
  uses: []
  informs: [baldlyrepo-registry-driven-navigation-pattern]
  constrains: []
  refers_to: []
  replaces: []
---

# Universal System Pattern

## Purpose

Every system in a BaldlyRepo repository follows an identical structure. This universal pattern enables agents to navigate and work across systems without learning system-specific patterns. The pattern ensures that **what** (commands, rules) lives at the system level, while **how** (tools, templates) lives at the version level.

## Core Idea

The Universal System Pattern provides a standard directory structure and organization that every system must follow. This consistency enables:
- Agents to learn once and apply everywhere
- Predictable navigation and discovery
- Clear separation between system-level artifacts (commands, rules) and version-level implementation (tools, templates)
- Registry-driven navigation instead of directory scanning

## Structure

Every system follows this structure:

```
{system-name}/
├── AGENTS.md                    # System navigation and purpose
├── system-manifest.yml          # Dependencies, assets, metadata
├── environment.yml              # Runtime environment specification
├── requirements.txt             # External dependencies
├── .cursor/
│   ├── commands/                # Process templates (SOPs)
│   │   └── commands-registry.yml
│   ├── rules/                   # Behavioral constraints
│   └── hooks/                   # Automation triggers
├── fixtures/                    # Test data and examples
│   ├── inputs/
│   ├── expected-outputs/
│   └── edge-cases/
└── versions/
    ├── active -> v{x}           # Symlink to current version
    └── v{x}/                    # Version-specific implementation
        ├── tools/               # External integrations (MCP servers, services)
        ├── configs/             # Configuration files and settings
        ├── schemas/             # Data structure definitions (JSON Schema)
        └── templates/           # Output format templates
```

### Required Files

**System Root**:
- **AGENTS.md**: System navigation, purpose, quick start, and integration points
- **system-manifest.yml**: Complete system metadata, dependencies, and asset relationships
- **environment.yml**: Runtime environment specification
- **requirements.txt**: External dependencies (Python packages, etc.)

**Version Directory**:
- **AGENTS.md**: Version-specific guidance and instructions
- **version-manifest.yml**: Version metadata and capabilities

### System Types

Systems are categorized into two types:

#### Meta-Systems

**Purpose**: Infrastructure and cross-cutting governance patterns

**Characteristics**:
- Purpose-specific governance systems (one artifact type per meta-system)
- Self-maintaining (each meta-system manages its own artifacts)
- Inherited by all Baldly... family repositories via Git submodules
- Follow universal meta-system architecture pattern

**Examples**: `commands-system`, `rules-system`, `hooks-system`, `registry-system`, `repo-maintenance-system`

#### Production-Systems

**Purpose**: Domain-specific workflows and content processing

**Characteristics**:
- Content processing and transformation
- Data extraction and ingestion
- Domain-specific operations
- Business logic workflows
- Typically more complex than meta-systems (end-to-end service delivery)

## How It Works

1. **System Creation**: Systems are created at the repository root level (flat structure, no `systems/` wrapper)

2. **Navigation**: Agents discover systems via `system-registry.yml`, not directory scanning

3. **Structure Consistency**: Every system follows identical structure, enabling predictable navigation

4. **Version Management**: Version-specific implementation lives in `versions/{version}/`, with `versions/active` symlink pointing to current version

5. **Separation of Concerns**: System-level artifacts (commands, rules) define **what** to do, version-level artifacts (tools, templates) define **how** to do it

## Benefits

- **Predictable Navigation**: Agents know where to find artifacts in any system
- **Cross-System Work**: Agents can work across systems without learning new patterns
- **Scalability**: Registry-driven navigation scales to large repositories
- **Maintainability**: Consistent structure makes maintenance easier
- **Version Management**: Clear separation between system-level and version-level concerns

## Tradeoffs

- **Rigidity**: All systems must follow the same structure (but this enables consistency)
- **Initial Overhead**: Setting up a system requires creating the full structure (but this pays off in navigation)
- **No Flexibility**: Cannot customize structure per system (but this is the point—consistency enables agent work)

## Boundaries

Does not cover meta-system specialized patterns (see Meta-System Pattern). Pattern defines structure, not implementation details.

