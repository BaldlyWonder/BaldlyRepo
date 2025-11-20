---
module_id: baldlyrepo-registry-driven-navigation-pattern
title: "Registry-Driven Navigation Pattern"

type: pattern
status: draft
tags: [architecture, asset-registry, commands-registry, navigation, pattern, registry, registry-discovery-mechanism, registry-driven-navigation-pattern, system-registry]

module_type_display: pattern
module_layer: architecture
module_cardinality: many

created: 2025-01-20
updated: 2025-01-20
version: 1.0.0

description: >
  Reusable pattern for enabling agent discovery and navigation via registries
  (YAML indexes) instead of directory scanning, scaling to large repositories.

purpose: >
  Define a reusable architectural solution for agent discovery and navigation
  within BaldlyRepo, ensuring scalability and efficient navigation.

scope: >
  Covers registry-driven navigation pattern, registry types, and discovery
  mechanisms. Does not cover registry implementation details.

relationships:
  depends_on: [baldlyrepo-architecture-overview]
  uses: []
  informs: [baldlyrepo-universal-system-pattern]
  constrains: []
  refers_to: []
  replaces: []
---

# Registry-Driven Navigation Pattern

## Purpose

Agents discover capabilities via registries (YAML indexes), not directory scanning. This pattern enables scalable navigation that works efficiently even in large repositories with hundreds of systems and thousands of commands.

## Core Idea

Instead of scanning directories to find systems, commands, or assets, agents query structured YAML registries that provide metadata and relationships. This scales to large repositories and enables efficient discovery.

## Structure

Three main registry types:

1. **System Registry** (`system-registry.yml`): Central index of all systems
   - Lists systems, types, versions, asset relationships
   - Location: Repository root

2. **Commands Registry** (`commands-registry.yml`): Index of Cursor Commands per system
   - Lists Cursor Commands, dependencies, complexity, status
   - Location: `{system}/.cursor/commands/` (system-level) or `.cursor/commands/` (root-level)

3. **Asset Registry** (`asset-registry.yml`): Maps asset locations to systems
   - Lists assets, producing/consuming systems, domains
   - Location: `assets/asset-registry.yml`

## Registry Discovery Mechanism

Agents discover capabilities by reading YAML registry files directly using file reading tools:

1. **Read Registry File**: Agent uses file reading tool to read `{registry-path}.yml`
2. **Parse YAML**: Agent parses YAML structure to extract metadata
3. **Filter by Criteria**: Agent filters entries by metadata (complexity, dependencies, status, tags)
4. **Read Referenced Files**: Agent reads specific files referenced in registry entries

**Example Discovery Pattern**:
- Agent reads `{system}/.cursor/commands/commands-registry.yml`
- Filters commands by complexity: "Standard"
- Reads specific command file: `{command-path}`

**Key Principle**: Registries are YAML files that agents read directly. No special tooling required—standard file reading capabilities enable discovery.

## How It Works

1. **Registry Creation**: Registries are YAML files with structured metadata

2. **Agent Discovery**: Agents read YAML registry files directly using file reading tools, query registries instead of scanning directories

3. **Metadata Access**: Registries provide metadata (dependencies, relationships, complexity) without reading files

4. **Scalability**: Querying registries is O(1) vs O(n) directory scanning

5. **Relationship Tracking**: Registries maintain relationships between components

## Benefits

- **Scalability**: Scales to large repositories (hundreds of systems, thousands of Cursor Commands)
- **Efficiency**: O(1) registry queries vs O(n) directory scanning
- **Metadata Access**: Rich metadata without reading files
- **Relationship Tracking**: Dependencies and relationships maintained in registries
- **Discovery**: Enables discovery without directory scanning

## Tradeoffs

- **Registry Maintenance**: Must keep registries updated (but enables automation)
- **Initial Setup**: Requires creating registries (but pays off in navigation)
- **No Direct File Access**: Must read files after registry discovery (but registry provides metadata)

## Example

Agent discovering Cursor Commands:

1. **Read Registry**: Agent reads `commands-registry.yml` using file reading tool
2. **Parse YAML**: Agent parses YAML structure to extract command metadata
3. **Filter by Metadata**: Agent filters by complexity, dependencies, status
4. **Read Cursor Commands**: Agent reads specific Cursor Commands file based on registry entry
5. **Execute**: Agent interprets and executes Cursor Commands following registry metadata

