---
module_id: baldlyrepo-meta-system-pattern
title: "Meta-System Pattern"

type: pattern
status: draft
tags: [architecture, meta-system-pattern, meta-systems, pattern, system, universal-system-pattern]

module_type_display: pattern
module_layer: architecture
module_cardinality: many

created: 2025-01-20
updated: 2025-01-20
version: 1.0.0

description: >
  Reusable pattern for creating meta-systems that manage specific artifact types
  or infrastructure concerns, following specialized architecture with symlink pattern.

purpose: >
  Define a reusable architectural solution for creating meta-systems within BaldlyRepo,
  ensuring clear ownership, self-maintenance, and consistent governance.

scope: >
  Covers meta-system pattern structure, symlink pattern, and activity categories.
  Does not cover specific meta-system implementations.

relationships:
  depends_on: [baldlyrepo-universal-system-pattern]
  uses: []
  informs: []
  constrains: []
  refers_to: []
  replaces: []
---

# Meta-System Pattern

## Purpose

Meta-systems are purpose-specific governance systems that manage specific artifact types or infrastructure concerns. They follow a specialized architecture pattern that enables self-maintenance, clear ownership, and consistent governance across all artifact types.

## Core Idea

Meta-systems extend the Universal System Pattern with specialized patterns:
- **Purpose-Specific**: Each meta-system owns one artifact type or infrastructure concern
- **Self-Maintaining**: Each meta-system manages its own artifacts, registry, and validation
- **Symlink Pattern**: Artifacts owned by meta-systems but symlinked to project level for discovery
- **Activity Categories**: Standard activity categories (Create, Update, Validate, Register, etc.)

## Structure

Meta-systems follow this specialized structure:

```
{meta-system}/
├── AGENTS.md                          # System navigation
├── system-manifest.yml                # System metadata + dependency manifest
├── .cursor/
│   ├── commands/                       # Activity commands
│   ├── rules/                          # Quality standards + behaviors
│   └── hooks/                           # Validation automation
├── versions/
│   └── v1/
│       ├── templates/                   # Artifact templates
│       ├── schemas/                     # Validation schemas
│       └── docs/                        # System-specific docs
└── {artifact-registry}.yml              # Discovery registry
```

### Symlink Pattern

Meta-systems own their artifacts but symlink them to project level:

**Ownership**: Artifacts live in `{meta-system}/.cursor/{type}/`  
**Discovery**: Symlinks in `.cursor/{type}/` point to meta-system artifacts  
**Registry**: Root-level registries aggregate from all meta-systems

**Example**:
```
commands-system/
├── .cursor/
│   └── commands/          # Owns all command files
│       └── commands-registry.yml
└── ...

# Symlinked to:
.cursor/
├── commands/ → commands-system/.cursor/commands/  # Fully flat symlink
└── commands-registry.yml  # Aggregated from all meta-systems
```

### Activity Categories

Each meta-system supports these core activity categories:

1. **Create**: Create new artifacts following templates/standards
2. **Update**: Modify existing artifacts
3. **Validate**: Quality assurance
4. **Register**: Registry management (discovery infrastructure)
5. **Discovery**: Find and query artifacts
6. **Lifecycle**: Version and deprecation management
7. **Dependency Management**: Interdependency tracking
8. **Maintenance**: Housekeeping loops
9. **Debug**: Troubleshooting and inspection

## How It Works

1. **Meta-System Creation**: Create meta-system following specialized structure

2. **Artifact Ownership**: Meta-system owns its artifacts in `{meta-system}/.cursor/{type}/`

3. **Symlink Creation**: Create symlinks in `.cursor/{type}/` for discovery

4. **Registry Management**: Meta-system manages its own registry, root registries aggregate

5. **Self-Maintenance**: Meta-system provides commands for creating, updating, validating its artifacts

6. **Activity Commands**: Meta-system provides activity commands for each category

## Benefits

- **Clear Ownership**: Each meta-system owns its artifacts
- **Self-Maintenance**: Meta-systems manage their own artifacts
- **Consistent Governance**: Standard activity categories across all meta-systems
- **Discovery**: Symlinks enable discovery at project level
- **Scalability**: Pattern scales to many meta-systems

## Tradeoffs

- **Specialized Structure**: Must follow specialized pattern (but enables consistency)
- **Symlink Management**: Must maintain symlinks (but enables discovery)
- **Registry Aggregation**: Root registries must aggregate (but enables discovery)

## Boundaries

Does not cover specific meta-system implementations. Pattern defines structure, not implementation details.

