---
module_id: baldlyrepo-architecture-overview
title: "BaldlyRepo Architecture Overview"

type: overview
status: draft
tags: [architecture, asset, comprehensive-validation-flow, cursor-commands, cursor-commands-pattern, cursor-hooks, cursor-hooks-pattern, cursor-rules, cursor-rules-pattern, domain-organized-assets-pattern, navigation, overview, proactive-creation-flow, reactive-governance-flow, registry, registry-driven-navigation-pattern, system, universal-system-pattern]

module_type_display: overview
module_layer: overview
module_cardinality: singleton-strict

created: 2025-01-20
updated: 2025-01-20
version: 1.0.0

description: >
  High-level overview of BaldlyRepo architecture providing orientation, navigation,
  and conceptual mapping of the three-layer architecture (Repository, System, Version).

purpose: >
  Help readers understand the big picture, architecture, and navigation of BaldlyRepo
  methodology. Provides orientation for the three-layer architecture and key architectural
  principles.

scope: >
  Covers top-level orientation and conceptual mapping of BaldlyRepo architecture. Does not
  define specific patterns or processes (see pattern modules for details).

relationships:
  depends_on: []
  uses: []
  informs: [baldlyrepo-governance-overview]
  constrains: []
  refers_to: []
  replaces: []
---

# BaldlyRepo Architecture Overview

## Purpose

BaldlyRepo is an architectural pattern for building agent-optimized repositories that enable AI agents to navigate, execute workflows, and produce high-quality outputs autonomously. It applies product management discipline to agent workflows:
- Cursor Commands are process templates (like SOPs)
- Systems are functional product domains
- Assets are the outputs of systems
- Cursor agent chat is orchestration

The pattern prioritizes **understandability and control over speed and automation**. Work is defined as natural language process templates that agents execute, not traditional code. This makes repositories observable, evolvable, and maintainable by humans while remaining fully executable by agents.

## High-Level Map

BaldlyRepo follows a **three-layer architecture** that separates concerns and enables agent navigation:

1. **Repository Layer**: Root-level organization, registries, and cross-cutting concerns
2. **System Layer**: Domain-specific collections of Cursor Commands, Cursor Rules, and workflows
3. **Version Layer**: Implementation details, tools, and templates

This separation ensures that **what** (Cursor Commands, Cursor Rules) lives at the system level, while **how** (tools, templates) lives at the version level. Agents navigate via registries, not directory scanning.

## Structure of This Domain

The BaldlyRepo methodology is organized into several key areas:

### Core Architectural Patterns
- **Universal System Pattern**: Standard structure every system must follow
- **Registry-Driven Navigation Pattern**: Discovery via registries instead of directory scanning
- **Domain-Organized Assets Pattern**: Assets organized by semantic domain

### Governance Patterns
- **Cursor Commands Pattern**: Process templates that agents execute
- **Cursor Rules Pattern**: Behavioral constraints and quality standards
- **Cursor Hooks Pattern**: Event-triggered automation and validation

### Integration Frameworks
- **Architecture Framework**: How architectural patterns integrate
- **Governance Framework**: How governance components work together

### Operational Processes
- **Reactive Governance Flow**: Cursor Hooks detect violations, agents fix them
- **Proactive Creation Flow**: Agents use templates/Cursor Rules during creation
- **Comprehensive Validation Flow**: Deep validation via Cursor Commands

## Reading Paths

### For New Agents
1. Start here: **BaldlyRepo Architecture Overview** (this module)
2. Understand systems: **Universal System Pattern**
3. Learn navigation: **Registry-Driven Navigation Pattern**
4. Explore governance: **BaldlyRepo Governance Overview**

### For Pattern Implementers
1. **Architecture Overview** → **Universal System Pattern** → **Architecture Framework**
2. **Governance Overview** → **Cursor Commands Pattern** → **Cursor Rules Pattern** → **Cursor Hooks Pattern** → **Governance Framework**

### For Process Designers
1. **Governance Overview** → **Reactive Governance Flow** → **Proactive Creation Flow** → **Comprehensive Validation Flow**
2. **Governance Operational Patterns** → **Using Governance Patterns Tutorial**

### For Reference Lookup
- **Architecture Components Reference**: Quick lookup for components
- **Cursor Commands Complexity Reference**: When to use which command template
- **Cursor Rules Types Reference**: Behavioral vs Standards Rules
- **Cursor Hooks Types Reference**: Hook event types and use cases

## Glossary

**Cursor Commands**: Reusable process templates that define HOW to do something. Cursor Commands are markdown files containing step-by-step instructions that agents execute.

**Cursor Rules**: Behavioral constraints that define HOW to behave. Cursor Rules apply automatically across Cursor Commands and systems, enforcing standards and governance.

**System**: A self-contained domain following the Universal System Pattern. Systems organize related Cursor Commands, Cursor Rules, and workflows.

**Registry**: A YAML index that enables agent discovery and navigation. Registries replace directory scanning with structured metadata. Agents discover capabilities by reading YAML registry files directly using file reading tools—no special tooling required.

**Cursor Hooks**: Event-triggered shell scripts that run at specific stages of the Cursor agent loop, providing environment-level governance and fast violation detection.

**Asset**: A produced or consumed artifact organized by semantic domain, not by producer system.

