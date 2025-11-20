---
module_id: baldlyrepo-command-pattern
title: "Cursor Commands Pattern"

type: pattern
status: draft
tags: [command, command-execution-mechanism, compositional-pattern, cursor-commands, cursor-commands-pattern, cursor-rules, cursor-rules-pattern, cursor-hooks, cursor-hooks-pattern, governance, orchestration-cursor-commands, pattern, task-cursor-commands, token-budget-pattern]

module_type_display: pattern
module_layer: architecture
module_cardinality: many

created: 2025-01-20
updated: 2025-01-20
version: 1.0.0

description: >
  Reusable pattern for creating Cursor Commands (process templates) that agents execute,
  following compositional pattern where templates reference Cursor Rules rather than
  embedding behaviors.

purpose: >
  Define a reusable architectural solution for creating Cursor Commands within BaldlyRepo,
  ensuring consistency, observability, and agent-executability.

scope: >
  Covers command pattern structure, complexity levels, templates, and integration
  patterns. Does not cover specific command implementations (see Creating Commands Tutorial).

relationships:
  depends_on: [baldlyrepo-governance-overview]
  uses: []
  informs: [baldlyrepo-rules-pattern, baldlyrepo-hooks-pattern]
  constrains: []
  refers_to: []
  replaces: []
---

# Cursor Commands Pattern

## Purpose

Cursor Commands are reusable process templates that agents execute, following a compositional pattern where templates reference Cursor Rules rather than embedding behaviors. Cursor Commands define **HOW to do something** and are first-class artifacts in BaldlyRepo repositories.

**Key Principle**: Cursor Commands are first-class artifacts. They ARE the work, not wrappers around scripts. Workflows are markdown Cursor Commands, not scripts.

## Core Idea

Cursor Commands provide Standard Operating Procedures (SOPs) for agents to interpret and action. They are **not executable or procedural**—agents reason about and execute the steps described. Cursor Commands guide agents to read violations, perform deep validation, and fix issues.

Cursor Commands follow a compositional pattern:
- Templates reference Cursor Rules rather than embedding behaviors
- Standards are defined once and enforced consistently
- Cursor Commands integrate with execution telemetry (workflow states, activity logs)

## Structure

Cursor Commands follow this structure:

```
# Command Name

## Purpose and Scope
Jobs to be Done format: "As a {ROLE}, I need to {ACTION}, so that {PURPOSE}"

## Resource Profile
- Command Complexity: Lightweight | Standard | Expensive
- Token Budget: Estimated, Hard Limit, Warning Threshold

## Applicable Rules
References to Cursor Rules that govern execution (e.g., @reasoning-styles-rule.mdc)

## Situational Awareness & Readiness Check
Three-stage validation (Perception → Comprehension → Projection)

## Activity Tasks
Step-by-step instructions

## Success Criteria
Checklist of completion requirements
```

### Command Complexity Levels

| Complexity | Token Range | Steps | Phases | When to Use |
|------------|-------------|-------|--------|-------------|
| **Lightweight** | <1,000 | 1-5 | Single | Simple, routine tasks with minimal branching |
| **Standard** | 1,000-10,000 | 5-15 | Multi-phase | Moderate complexity with some decision points |
| **Expensive** | 10,000+ | 15+ | Multi-phase + planning | Complex work requiring planning and approval |

### Cursor Commands Types

- **Task Cursor Commands**: Focused, single-purpose workflows (e.g., `validate-environment-command.md`)
- **Orchestration Cursor Commands**: Meta-commands that compose multiple sub-commands (e.g., `audit-repository-health-command.md`)

## Command Execution Mechanism

**Key Clarification**: Cursor Commands are guidance documents that agents read, interpret, and act upon using their reasoning capabilities. They are not executed programmatically like shell scripts.

**How Commands Work**:
1. **Agent Reads Command**: Agent reads markdown command file using file reading tool
2. **Agent Interprets Steps**: Agent uses reasoning to understand command steps in context
3. **Agent Executes Actions**: Agent performs actions described in command (read files, edit files, execute tools)
4. **Agent Updates State**: Agent updates workflow state, creates activity logs

**Key Principle**: Commands provide structured guidance that agents reason about and execute, not procedural code that runs automatically.

## Token Budget Pattern

Token budgets in Resource Profile are estimates for planning, not hard limits. Agents cannot track their own token usage in real-time. Used for planning work scope, complexity assessment, and resource allocation decisions. Not enforced programmatically or tracked automatically.

## How It Works

1. **Cursor Commands Creation**: Copy appropriate template from `.cursor/templates/`, fill in variables, reference applicable Cursor Rules

2. **Agent Execution**: Agents read, interpret, and execute Cursor Commands steps using reasoning capabilities, perform actions, update workflow state

3. **Telemetry Integration**: Cursor Commands integrate with activities system (workflow states, activity logs) for execution telemetry

4. **Composition**: Cursor Commands reference other Cursor Commands and Cursor Rules, enabling reusable, composable workflows

5. **Validation**: Cursor Commands guide agents to perform validation using Cursor Rules and templates

## Benefits

- **Observable**: See what agents do, intervene anytime
- **Modifiable**: Update process, not implementation
- **Composable**: Combine Cursor Commands into workflows
- **Maintainable**: Read Cursor Commands like documents, not code
- **Agent-Native**: Built for agent execution and discovery

## Tradeoffs

- **Not Scripts**: Cursor Commands are not executable scripts (but this enables observability)
- **Agent-Dependent**: Requires agent reasoning (but this enables flexibility)
- **Template Overhead**: Must follow template structure (but this enables consistency)

## Boundaries

Does not cover specific command implementations or detailed examples. See command reference modules for implementation details.

