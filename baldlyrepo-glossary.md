---
module_id: baldlyrepo-glossary
title: "BaldlyRepo Methodology Glossary"

type: glossary
status: draft
tags: [reference, glossary]

module_type_display: glossary
module_layer: foundation
module_cardinality: singleton-strict

created: 2025-01-20
updated: 2025-01-20
version: 1.0.0

description: >
  Comprehensive glossary of terms used throughout the BaldlyRepo methodology,
  providing definitions, cross-references, and module links for all key concepts.

purpose: >
  Provide fast-navigation lookup for terminology used across BaldlyRepo methodology
  modules, enabling agents and humans to quickly understand key concepts and their
  relationships.

scope: >
  Provides reference information only. Does not define concepts or processes
  (see individual pattern and overview modules for detailed definitions).

relationships:
  depends_on: []
  uses: []
  informs: []
  constrains: []
  refers_to: [baldlyrepo-architecture-overview, baldlyrepo-governance-overview]
  replaces: []
---

# BaldlyRepo Methodology Glossary

## Purpose

This glossary provides definitions for all key terms used throughout the BaldlyRepo methodology documentation. Terms are organized alphabetically for quick reference. Each entry includes term name, definition, related terms, and module references. Terms are extracted from all methodology modules and consolidated to provide a single source of truth for terminology.

## Alphabetical Terms

### afterFileEdit

**Definition**: Cursor Hooks event type that fires after agent edits a file. This is a void hook (no stdout output required). Cursor Hooks write violation files to filesystem instead of communicating via stdout.

**Related Terms**: Cursor Hooks, beforeShellExecution, beforeSubmitPrompt, Violations System

**See Also**: `baldlyrepo-hooks-pattern.md`, `baldlyrepo-hook-types-reference.md`

---

### Asset

**Definition**: A produced or consumed artifact organized by semantic domain, not by producer system. Assets enable cross-system workflows where one system's output is another's input.

**Location**: `assets/{domain}/`

**Types**:
- **Source Documents**: Input content for processing systems
- **Knowledge Chunks**: Processed, validated knowledge assets
- **Execution Artifacts**: Workflow states, activity logs, retrospectives, meta-learnings

**Related Terms**: Domain-Organized Assets Pattern, System, Registry

**See Also**: `baldlyrepo-domain-organized-assets-pattern.md`, `baldlyrepo-architecture-components-reference.md`

---

### Asset Registry

**Definition**: YAML index that maps asset locations to systems. Lists assets, producing/consuming systems, and domains. Located at `assets/asset-registry.yml`.

**Related Terms**: Registry, System Registry, Commands Registry, Registry-Driven Navigation Pattern

**See Also**: `baldlyrepo-registry-driven-navigation-pattern.md`

---

### BaldlyRepo Templates

**Definition**: Structure and format definitions that artifacts must follow, providing checkable criteria for validation. Templates define required sections, frontmatter fields, and organization patterns.

**Related Terms**: Cursor Rules, Cursor Commands, Standards Cursor Rules, Compositional Pattern

**See Also**: `baldlyrepo-governance-overview.md`, `baldlyrepo-compositional-pattern.md`

---

### beforeShellExecution

**Definition**: Cursor Hooks event type that fires before agent executes shell command. Requires stdout JSON output with permission response (`allow`, `deny`, `ask`). Can block execution.

**Related Terms**: Cursor Hooks, afterFileEdit, beforeSubmitPrompt

**See Also**: `baldlyrepo-hooks-pattern.md`, `baldlyrepo-hook-types-reference.md`

---

### beforeSubmitPrompt

**Definition**: Cursor Hooks event type that fires before user submits prompt. Requires stdout JSON output with continue response (`true` or `false`).

**Related Terms**: Cursor Hooks, afterFileEdit, beforeShellExecution

**See Also**: `baldlyrepo-hooks-pattern.md`, `baldlyrepo-hook-types-reference.md`

---

### Behavioral Cursor Rules

**Definition**: Rules that define HOW agents reason and think. Cannot be checked deterministically (require agent reasoning). Used by Cursor Commands for reasoning guidance, not by Cursor Hooks.

**Related Terms**: Cursor Rules, Standards Cursor Rules, Rules Application Mechanisms

**See Also**: `baldlyrepo-rules-pattern.md`, `baldlyrepo-rule-types-reference.md`

---

### Command Execution Mechanism

**Definition**: The process by which Cursor Commands work. Cursor Commands are guidance documents that agents read, interpret, and act upon using their reasoning capabilities. They are not executed programmatically like shell scripts.

**Related Terms**: Cursor Commands, Token Budget Pattern

**See Also**: `baldlyrepo-command-pattern.md`

---

### Commands Registry

**Definition**: YAML index of Cursor Commands per system. Lists Cursor Commands, dependencies, complexity, and status. Located at `{system}/.cursor/commands/` (system-level) or `.cursor/commands/` (root-level).

**Related Terms**: Registry, System Registry, Asset Registry, Registry-Driven Navigation Pattern

**See Also**: `baldlyrepo-registry-driven-navigation-pattern.md`

---

### Comprehensive Validation Flow

**Definition**: Process describing how agents execute validation Cursor Commands to perform deep checks beyond fast Cursor Hooks detection. Cursor Commands guide comprehensive validation, identify issues, and provide fix guidance.

**Related Terms**: Reactive Governance Flow, Proactive Creation Flow, Cursor Commands, Cursor Hooks

**See Also**: `baldlyrepo-comprehensive-validation-flow.md`, `baldlyrepo-governance-framework.md`

---

### Compositional Pattern

**Definition**: Reusable pattern where Cursor Commands and Cursor Hooks reference Cursor Rules and BaldlyRepo Templates rather than embedding behaviors. Ensures standards are defined once and enforced consistently.

**Related Terms**: Cursor Commands, Cursor Rules, Cursor Hooks, BaldlyRepo Templates, Multi-Layer Governance Pattern

**See Also**: `baldlyrepo-compositional-pattern.md`, `baldlyrepo-governance-framework.md`

---

### Cursor Agent Loop

**Definition**: The actual Cursor interaction cycle that includes user input processing, context gathering (files, violations, rules, commands), tool/command execution, response generation, file editing, and hook execution. ReACT provides a simplified mental model for understanding agent behavior within this cycle.

**Related Terms**: ReACT, Cursor Hooks, Cursor Commands

**See Also**: `baldlyrepo-governance-operational-patterns.md`

---

### Cursor Commands

**Definition**: Reusable process templates that define HOW to do something. Cursor Commands are markdown files containing step-by-step instructions that agents execute. They are first-class artifacts—they ARE the work, not wrappers around scripts.

**Location**: `{system}/.cursor/commands/{command-name}-command.md`

**Types**:
- **Task Cursor Commands**: Focused, single-purpose workflows
- **Orchestration Cursor Commands**: Meta-commands that compose multiple sub-commands

**Related Terms**: Cursor Rules, Cursor Hooks, BaldlyRepo Templates, Command Execution Mechanism, Token Budget Pattern

**See Also**: `baldlyrepo-command-pattern.md`, `baldlyrepo-governance-overview.md`, `baldlyrepo-architecture-components-reference.md`

---

### Cursor Commands Pattern

**Definition**: Reusable pattern for creating Cursor Commands (process templates) that agents execute, following compositional pattern where templates reference Cursor Rules rather than embedding behaviors.

**Related Terms**: Cursor Commands, Compositional Pattern, Cursor Rules Pattern, Cursor Hooks Pattern

**See Also**: `baldlyrepo-command-pattern.md`

---

### Cursor Hooks

**Definition**: Event-triggered shell scripts that run at specific stages of the Cursor agent loop, providing environment-level governance and fast violation detection. They are not the same as BaldlyRepo's conceptual "hooks" (YAML configs that trigger Cursor Commands).

**Location**: `.cursor/hooks/{hook-name}.sh`

**Event Types**: afterFileEdit, beforeShellExecution, beforeSubmitPrompt

**Key Principle**: Cursor Hooks detect violations quickly. Cursor Commands provide guidance for agents to fix violations comprehensively. `afterFileEdit` hooks communicate via violation files, not stdout.

**Related Terms**: Violations System, Cursor Commands, Cursor Rules, Standards Cursor Rules

**See Also**: `baldlyrepo-hooks-pattern.md`, `baldlyrepo-governance-overview.md`, `baldlyrepo-architecture-components-reference.md`

---

### Cursor Hooks Pattern

**Definition**: Reusable pattern for creating Cursor Hooks (event-triggered shell scripts) that provide environment-level governance and fast violation detection.

**Related Terms**: Cursor Hooks, Cursor Commands Pattern, Cursor Rules Pattern, Compositional Pattern

**See Also**: `baldlyrepo-hooks-pattern.md`

---

### Cursor Rules

**Definition**: Behavioral constraints that define HOW to behave. Cursor Rules apply automatically across Cursor Commands and systems, enforcing standards and governance. They define "how to behave" (constraints), while Cursor Commands define "what to do" (procedures).

**Location**: `{system}/.cursor/rules/{rule-name}-rule.mdc` or `.cursor/rules/{rule-name}-rule.mdc` (root-level)

**Types**:
- **Behavioral Cursor Rules**: Define HOW agents reason and think (cannot be checked deterministically)
- **Standards Cursor Rules**: Define WHAT content must comply with (can be checked deterministically)

**Related Terms**: Behavioral Cursor Rules, Standards Cursor Rules, Cursor Commands, Rules Application Mechanisms, Rules Discovery

**See Also**: `baldlyrepo-rules-pattern.md`, `baldlyrepo-governance-overview.md`, `baldlyrepo-architecture-components-reference.md`

---

### Cursor Rules Pattern

**Definition**: Reusable pattern for creating Cursor Rules that define behavioral constraints and quality standards, distinguishing between Behavioral Rules and Standards Rules.

**Related Terms**: Cursor Rules, Cursor Commands Pattern, Cursor Hooks Pattern, Compositional Pattern

**See Also**: `baldlyrepo-rules-pattern.md`

---

### Domain-Organized Assets Pattern

**Definition**: Reusable pattern for organizing assets by semantic domain rather than producer system, enabling cross-system workflows where one system's output is another's input.

**Related Terms**: Asset, Universal System Pattern, Registry-Driven Navigation Pattern

**See Also**: `baldlyrepo-domain-organized-assets-pattern.md`

---

### Meta-System Pattern

**Definition**: Reusable pattern for creating meta-systems that manage specific artifact types or infrastructure concerns, following specialized architecture with symlink pattern. Meta-systems extend the Universal System Pattern with purpose-specific governance.

**Related Terms**: Universal System Pattern, System, Meta-Systems

**See Also**: `baldlyrepo-meta-system-pattern.md`

---

### Meta-Systems

**Definition**: Purpose-specific governance systems or infrastructure/orchestration systems. Each meta-system owns one artifact type or infrastructure concern and manages its own artifacts, registry, and validation.

**Related Terms**: System, Production-Systems, Universal System Pattern, Meta-System Pattern

**See Also**: `baldlyrepo-meta-system-pattern.md`, `baldlyrepo-architecture-components-reference.md`

---

### Multi-Layer Governance Pattern

**Definition**: Reusable pattern for implementing governance at multiple layers—declarative standards (Cursor Rules/BaldlyRepo Templates), fast detection (Cursor Hooks), and comprehensive validation (Cursor Commands). Each layer serves a distinct purpose and complements the others.

**Related Terms**: Compositional Pattern, Cursor Rules, Cursor Hooks, Cursor Commands, BaldlyRepo Templates

**See Also**: `baldlyrepo-multi-layer-governance-pattern.md`, `baldlyrepo-governance-framework.md`

---

### Orchestration Cursor Commands

**Definition**: Meta-commands that compose multiple sub-commands. Type of Cursor Commands that orchestrate other commands.

**Related Terms**: Cursor Commands, Task Cursor Commands

**See Also**: `baldlyrepo-command-pattern.md`, `baldlyrepo-architecture-components-reference.md`

---

### Proactive Creation Flow

**Definition**: Process describing how agents use BaldlyRepo Templates and Cursor Rules during creation to prevent violations from occurring. This creates a proactive feedback loop that keeps work compliant as it's created.

**Related Terms**: Reactive Governance Flow, Comprehensive Validation Flow, BaldlyRepo Templates, Cursor Rules

**See Also**: `baldlyrepo-proactive-creation-flow.md`, `baldlyrepo-governance-framework.md`

---

### Production-Systems

**Definition**: Domain-specific workflows. Type of System that implements production functionality.

**Related Terms**: System, Meta-Systems, Universal System Pattern

**See Also**: `baldlyrepo-universal-system-pattern.md`, `baldlyrepo-architecture-components-reference.md`

---

### Reactive Governance Flow

**Definition**: Process describing how violations are detected and fixed after they occur. Cursor Hooks detect violations automatically, agents observe violations, and Cursor Commands guide fixes. This creates a reactive feedback loop that maintains compliance.

**Related Terms**: Proactive Creation Flow, Comprehensive Validation Flow, Cursor Hooks, Violations System, Cursor Commands

**See Also**: `baldlyrepo-reactive-governance-flow.md`, `baldlyrepo-governance-framework.md`

---

### ReACT

**Definition**: Conceptual model (Observe → Reason → Act) for understanding agent behavior within governance systems, not a Cursor API or feature. ReACT provides a simplified mental model for reasoning about how agents interact with governance components, but agents operate through Cursor's full interaction cycle.

**Related Terms**: Cursor Agent Loop, Governance Operational Patterns

**See Also**: `baldlyrepo-governance-operational-patterns.md`

---

### Registry

**Definition**: A YAML index that enables agent discovery and navigation. Registries replace directory scanning with structured metadata. Agents discover capabilities by reading YAML registry files directly using file reading tools—no special tooling required.

**Types**:
- **System Registry** (`system-registry.yml`): Central index of all systems
- **Commands Registry** (`commands-registry.yml`): Index of Cursor Commands per system
- **Asset Registry** (`asset-registry.yml`): Maps asset locations to systems

**Related Terms**: System Registry, Commands Registry, Asset Registry, Registry-Driven Navigation Pattern

**See Also**: `baldlyrepo-registry-driven-navigation-pattern.md`, `baldlyrepo-architecture-overview.md`, `baldlyrepo-architecture-components-reference.md`

---

### Registry Discovery Mechanism

**Definition**: The process by which agents discover capabilities by reading YAML registry files directly using file reading tools. Agents read registry file, parse YAML structure, filter by metadata, and read referenced files.

**Related Terms**: Registry, Registry-Driven Navigation Pattern

**See Also**: `baldlyrepo-registry-driven-navigation-pattern.md`

---

### Registry-Driven Navigation Pattern

**Definition**: Reusable pattern for enabling agent discovery and navigation via registries (YAML indexes) instead of directory scanning, scaling to large repositories.

**Related Terms**: Registry, Universal System Pattern, Domain-Organized Assets Pattern

**See Also**: `baldlyrepo-registry-driven-navigation-pattern.md`

---

### Rules Application Mechanisms

**Definition**: The four distinct mechanisms through which Cursor Rules apply: (1) Always Apply (`alwaysApply: true`), (2) Pattern Matching (`file-patterns` with globs), (3) Intelligent Application (structured `description`), and (4) Manual Application (referenced in Commands).

**Related Terms**: Cursor Rules, Rules Discovery, Behavioral Cursor Rules, Standards Cursor Rules

**See Also**: `baldlyrepo-rules-pattern.md`, `baldlyrepo-rule-types-reference.md`

---

### Rules Discovery

**Definition**: The process by which agents discover rules through multiple mechanisms: always-apply rules (automatic), pattern-matched rules (automatic), registry discovery, command references, and file pattern matching.

**Related Terms**: Cursor Rules, Rules Application Mechanisms, Registry

**See Also**: `baldlyrepo-rules-pattern.md`

---

### Standards Cursor Rules

**Definition**: Rules that define WHAT content must comply with. Can be checked deterministically by Cursor Hooks. Used by Cursor Hooks for detection and Cursor Commands for fix guidance.

**Related Terms**: Cursor Rules, Behavioral Cursor Rules, Rules Application Mechanisms, Cursor Hooks

**See Also**: `baldlyrepo-rules-pattern.md`, `baldlyrepo-rule-types-reference.md`

---

### System

**Definition**: A self-contained domain following the Universal System Pattern. Systems organize related Cursor Commands, Cursor Rules, and workflows.

**Location**: Root-level directory `{system-name}/`

**Types**:
- **Meta-Systems**: Purpose-specific governance systems or infrastructure/orchestration systems
- **Production-Systems**: Domain-specific workflows

**Related Terms**: Universal System Pattern, Meta-Systems, Production-Systems, Registry

**See Also**: `baldlyrepo-universal-system-pattern.md`, `baldlyrepo-architecture-overview.md`, `baldlyrepo-architecture-components-reference.md`

---

### System Registry

**Definition**: Central YAML index of all systems. Lists systems, types, versions, and asset relationships. Located at repository root as `system-registry.yml`.

**Related Terms**: Registry, Commands Registry, Asset Registry, Registry-Driven Navigation Pattern

**See Also**: `baldlyrepo-registry-driven-navigation-pattern.md`

---

### Task Cursor Commands

**Definition**: Focused, single-purpose workflows. Type of Cursor Commands that perform specific tasks.

**Related Terms**: Cursor Commands, Orchestration Cursor Commands

**See Also**: `baldlyrepo-command-pattern.md`, `baldlyrepo-architecture-components-reference.md`

---

### Token Budget Pattern

**Definition**: Pattern where token budgets in Resource Profile are estimates for planning, not hard limits. Agents cannot track their own token usage in real-time. Used to help agents plan work scope, guide complexity assessment, and support resource allocation decisions.

**Related Terms**: Cursor Commands, Command Execution Mechanism

**See Also**: `baldlyrepo-command-pattern.md`

---

### Universal System Pattern

**Definition**: Reusable architectural pattern defining the standard structure that every system in a BaldlyRepo repository must follow, enabling agents to work across systems without learning system-specific patterns. Ensures that **what** (commands, rules) lives at the system level, while **how** (tools, templates) lives at the version level.

**Related Terms**: System, Meta-System Pattern, Registry-Driven Navigation Pattern

**See Also**: `baldlyrepo-universal-system-pattern.md`

---

### Violations System

**Definition**: Custom BaldlyRepo pattern where files written by hooks to `{assets}/execution/violations/` communicate detected issues to agents, creating a persistent governance loop. **Note**: The violations system is a custom BaldlyRepo pattern, not a Cursor feature. Agents must actively read violation files (they're not automatically surfaced by Cursor).

**Location**: `{assets}/execution/violations/`

**Format**: Markdown files following violation template pattern (`{template-path}/_template-violation.md`)

**Required Fields**: Title, File, Timestamp, Severity, Rule, Description, Required Action, Context

**Related Terms**: Cursor Hooks, Cursor Commands, Reactive Governance Flow

**See Also**: `baldlyrepo-governance-framework.md`, `baldlyrepo-architecture-components-reference.md`, `baldlyrepo-reactive-governance-flow.md`

## Cross-References

### Terms by Category

<!-- Internal organization only - categories used for extraction tracking -->

**Architecture**: Terms related to repository structure, systems, and navigation

**Governance**: Terms related to Cursor Commands, Cursor Rules, Cursor Hooks, and violations

**Patterns**: Terms related to architectural and governance patterns

**Processes**: Terms related to operational flows and workflows

**Concepts**: Terms related to conceptual models and frameworks

