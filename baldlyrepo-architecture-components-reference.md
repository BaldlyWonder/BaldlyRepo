---
module_id: baldlyrepo-architecture-components-reference
title: "Architecture Components Reference"

type: reference
status: draft
tags: [afterfileedit, architecture, asset, asset-registry, beforeshellexecution, beforesubmitprompt, commands-registry, cursor-commands, cursor-hooks, cursor-rules, meta-systems, orchestration-cursor-commands, production-systems, reference, registry, system, system-registry, task-cursor-commands, violations-system]

module_type_display: reference
module_layer: navigation
module_cardinality: many

created: 2025-01-20
updated: 2025-01-20
version: 1.0.0

description: >
  Quick reference lookup for architecture components (Cursor Commands, Cursor Rules, System, Registry, Cursor Hooks, Asset) with definitions, characteristics, and relationships.

purpose: >
  Provide fast-navigation lookup tables for architecture components to support reasoning.

scope: >
  Provides reference information only. Does not define concepts or processes.

relationships:
  depends_on: [baldlyrepo-architecture-overview]
  uses: []
  informs: []
  constrains: []
  refers_to: []
  replaces: []
---

# Architecture Components Reference

## Purpose

Quick reference lookup for BaldlyRepo architecture components with definitions, characteristics, and relationships.

## Component Definitions

### Cursor Commands

**Definition**: Reusable process templates that define HOW to do something. Cursor Commands are markdown files containing step-by-step instructions that agents execute.

**Location**: `{system}/.cursor/commands/{command-name}-command.md`

**Format**: Markdown with structured sections (Purpose, Resource Profile, Applicable Rules, Activity Tasks, etc.)

**Naming**: `{action}-{slug-description}-command.md`. Types: Task (single-purpose) or Orchestration (composes sub-commands). Key Principle: First-class artifacts, not wrappers around scripts.

### Cursor Rules

**Definition**: Behavioral constraints that define HOW to behave. Cursor Rules apply automatically across Cursor Commands and systems, enforcing standards and governance.

**Location**: `{system}/.cursor/rules/` or `.cursor/rules/` (root-level). Format: Markdown with frontmatter. Naming: `{system/domain}-{behaviour/reasoning-method}-rule.mdc`. Types: Behavioral (reasoning) or Standards (checkable). Key Distinction: Rules define "how to behave", Commands define "what to do".

### System

**Definition**: A self-contained domain following the Universal System Pattern. Systems organize related Cursor Commands, Cursor Rules, and workflows.

**Location**: Root-level `{system-name}/`. Structure: Universal pattern (AGENTS.md, system-manifest.yml, .cursor/, fixtures/, versions/). Naming: Kebab-case `{domain}-{action}`. Types: Meta-Systems (governance/infrastructure) or Production-Systems (domain workflows). Key Principle: Universal pattern—identical structure.

### Registry

**Definition**: A YAML index that enables agent discovery and navigation. Registries replace directory scanning with structured metadata. Agents discover capabilities by reading YAML registry files directly using file reading tools—no special tooling required.

**Format**: YAML with structured metadata. Types: System Registry (systems index), Commands Registry (commands index), Asset Registry (asset mapping). Key Principle: Registry-driven navigation—agents read YAML files directly, query instead of scanning.

### Cursor Hooks

**Definition**: Event-triggered shell scripts that run at specific stages of the Cursor agent loop, providing environment-level governance and fast violation detection.

**Location**: `.cursor/hooks/{hook-name}.sh`. Format: Shell scripts communicating via JSON over stdio. Event Types: afterFileEdit (void stdout, writes violations), beforeShellExecution (stdout JSON required), beforeSubmitPrompt (stdout JSON required). Key Principle: Fast detection via hooks, comprehensive fixes via commands.

### Asset

**Definition**: A produced or consumed artifact organized by semantic domain, not by producer system.

**Location**: `assets/{domain}/`. Organization: Domain-organized (not producer-organized). Types: Source Documents, Knowledge Chunks, Execution Artifacts. Key Principle: Domain organization enables cross-system workflows.

### Violations System (Custom BaldlyRepo Pattern)

**Definition**: Files written by hooks to `{assets}/execution/violations/` that communicate detected issues to agents. Custom BaldlyRepo pattern—agents must actively read violation files. Format: Markdown following violation template pattern.

## Tables or Indexes

### Component Quick Reference Table

| Component | Definition | Location | Format | Key Principle |
|-----------|------------|----------|--------|---------------|
| **Cursor Commands** | Reusable process templates | `{system}/.cursor/commands/` | Markdown | First-class artifacts, not wrappers |
| **Cursor Rules** | Behavioral constraints | `{system}/.cursor/rules/` | Markdown (.mdc) | Define "how to behave" |
| **System** | Self-contained domain | Root-level `{system-name}/` | Directory structure | Universal pattern |
| **Registry** | YAML index | Root-level or system-level | YAML | Registry-driven navigation (agents read YAML files directly) |
| **Cursor Hooks** | Event-triggered scripts | `.cursor/hooks/` | Shell scripts | Fast detection (afterFileEdit: void stdout, writes files) |
| **Asset** | Domain-organized artifacts | `assets/{domain}/` | Various | Domain organization |

## Organisation and Sorting

Components listed alphabetically. Each entry includes definition, location, format, and key principle.

## Usage Notes

Use this reference for quick lookup of component definitions, locations, and relationships. See pattern modules for implementation details.

