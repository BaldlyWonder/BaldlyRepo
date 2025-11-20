---
module_id: baldlyrepo-domain-organized-assets-pattern
title: "Domain-Organized Assets Pattern"

type: pattern
status: draft
tags: [architecture, asset, assets, domain-organized-assets-pattern, pattern]

module_type_display: pattern
module_layer: architecture
module_cardinality: many

created: 2025-01-20
updated: 2025-01-20
version: 1.0.0

description: >
  Reusable pattern for organizing assets by semantic domain rather than producer
  system, enabling cross-system workflows where one system's output is another's input.

purpose: >
  Define a reusable architectural solution for asset organization within BaldlyRepo,
  enabling cross-system workflows and domain-based discovery.

scope: >
  Covers domain-organized asset pattern, asset types, and cross-system workflows.
  Does not cover asset processing details.

relationships:
  depends_on: [baldlyrepo-architecture-overview]
  uses: []
  informs: [baldlyrepo-universal-system-pattern]
  constrains: []
  refers_to: []
  replaces: []
---

# Domain-Organized Assets Pattern

## Purpose

Assets are organized by semantic domain, not by producer system. This enables cross-system workflows where one system's output is another's input, and domain-based discovery and organization.

## Core Idea

Instead of organizing assets by which system produced them, organize by semantic domain (healthcare, legal, execution, etc.). This enables:
- Cross-system workflows (one system's output is another's input)
- Domain-based discovery and organization
- Clear separation between producer systems and domain content

## Structure

Assets organized by domain:

```
assets/
├── execution/          # Workflow states, logs, retrospectives
├── healthcare/         # Healthcare domain content
└── legal/              # Legal domain content
```

### Asset Types

- **Source Documents**: Input content for processing systems
- **Knowledge Chunks**: Processed, validated knowledge assets
- **Execution Artifacts**: Workflow states, activity logs, retrospectives, meta-learnings

### Asset Registry

Assets tracked in `assets/asset-registry.yml`:
- Asset locations
- Producing/consuming systems
- Domain organization
- Asset metadata

## How It Works

1. **Domain Organization**: Assets grouped by semantic domain in `assets/{domain}/`

2. **System Declaration**: Systems declare asset consumption/production in `system-manifest.yml`

3. **Cross-System Flow**: One system produces assets to `assets/{domain}/`, another system consumes them

4. **Registry Tracking**: Asset registry tracks producing/consuming systems and locations

5. **Discovery**: Agents discover assets via domain organization and registry

## Benefits

- **Cross-System Workflows**: One system's output is another's input
- **Domain Organization**: Clear domain-based organization
- **Scalability**: Scales to many systems and domains
- **Discovery**: Easy domain-based discovery
- **Separation**: Clear separation between producer systems and domain content

## Tradeoffs

- **Not Producer-Organized**: Cannot easily see which system produced assets (but enables cross-system workflows)
- **Registry Required**: Must maintain asset registry (but enables tracking)
- **Domain Definition**: Must define domains clearly (but enables organization)

## Example

Knowledge chunking workflow:

1. **Web Scraping System**: Produces source documents to `assets/healthcare/source-documents/`
2. **Knowledge Chunking System**: Consumes source documents, produces chunks to `assets/healthcare/knowledge-chunks/`
3. **RAG System**: Consumes knowledge chunks from `assets/healthcare/knowledge-chunks/`

