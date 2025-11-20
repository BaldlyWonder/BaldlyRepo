---
module_id: baldlyrepo-hooks-pattern
title: "Cursor Hooks Pattern"

type: pattern
status: draft
tags: [afterfileedit, beforeshellexecution, beforesubmitprompt, compositional-pattern, cursor-commands, cursor-commands-pattern, cursor-hooks, cursor-hooks-pattern, cursor-rules, cursor-rules-pattern, governance, hook, pattern, standards-cursor-rules, violations-system]

module_type_display: pattern
module_layer: architecture
module_cardinality: many

created: 2025-01-20
updated: 2025-01-20
version: 1.0.0

description: >
  Reusable pattern for creating Cursor Hooks (event-triggered shell scripts)
  that provide environment-level governance and fast violation detection.

purpose: >
  Define a reusable architectural solution for creating hooks within BaldlyRepo,
  ensuring fast, deterministic governance and violation detection.

scope: >
  Covers hook pattern structure, configuration, event types, and violations
  integration. Does not cover specific hook implementations.

relationships:
  depends_on: [baldlyrepo-governance-overview]
  uses: []
  informs: [baldlyrepo-command-pattern, baldlyrepo-rules-pattern]
  constrains: []
  refers_to: []
  replaces: []
---

# Cursor Hooks Pattern

## Purpose

Cursor Hooks are event-triggered shell scripts that run at specific stages of the Cursor agent loop. They provide environment-level governance that complements BaldlyRepo's Cursor Commands and Cursor Rules patterns. Cursor Hooks act as sensors that detect violations, enforce standards, and maintain repository health without requiring agent orchestration.

**Key Distinction**: Cursor Hooks are **not** the same as BaldlyRepo's conceptual "hooks" (YAML configs that trigger Cursor Commands). Cursor Hooks are a Cursor-specific feature that provides low-level event interception.

## Core Idea

Cursor Hooks operate at the Cursor agent loop level, before agent reasoning. They enforce standards by modifying the environment (writing violation files, blocking unsafe operations) rather than communicating directly with agents.

Cursor Hooks follow these principles:
- **Fast and Deterministic**: Must execute quickly (<500ms) and deterministically
- **Violations as Communication**: Communicate with agents indirectly through violation files
- **Complementary to Cursor Commands**: Cursor Hooks provide low-level enforcement; Cursor Commands provide high-level workflows

## Structure

Cursor Hooks follow a configuration-driven architecture:

```
.cursor/
├── hooks.json                    # Configuration (which hooks run at which events)
└── hooks/                        # Hook scripts
    ├── validate-template.sh
    └── check-violations.sh
```

### Cursor Hooks Configuration

Cursor Hooks are configured in `.cursor/hooks.json` at the repository root. This is the only location supported for repository-level hooks. Script paths in `hooks.json` are relative to the `hooks.json` file location.

**Configuration Pattern**:
- Repository root: `.cursor/hooks.json` (recommended for version control)
- Script paths: Relative to `hooks.json` location (e.g., `./hooks/validate-template.sh`)
- Hook scripts: Stored in `.cursor/hooks/` directory

```json
{
  "version": 1,
  "hooks": {
    "afterFileEdit": [
      { "command": "./hooks/validate-template.sh" }
    ],
    "beforeShellExecution": [
      { "command": "./hooks/block-unsafe.sh" }
    ]
  }
}
```

### Cursor Hooks Event Types

- **afterFileEdit**: Fires after agent edits a file
- **beforeShellExecution**: Fires before agent executes shell command
- **beforeSubmitPrompt**: Fires before user submits prompt

### Hook Output Behavior by Event Type

| Event Type | stdout JSON Output | File System Writes |
|------------|-------------------|---------------------|
| `beforeShellExecution` | **Required** - Permission response | Optional (violations) |
| `afterFileEdit` | **Not required** (void) | **Required** (violations) |
| `beforeSubmitPrompt` | **Required** - Continue response | Optional (violations) |

**Key Principle**: 
- `afterFileEdit` hooks are "void" for stdout (Cursor doesn't read stdout)
- File system writes are the primary communication mechanism for `afterFileEdit`
- Violation files written to `{assets}/execution/violations/` are how hooks communicate with agents

## How It Works

1. **Cursor Hooks Configuration**: Define Cursor Hooks in `.cursor/hooks.json` with event triggers

2. **Cursor Hooks Execution**: Cursor Hooks fire automatically at specific points in the Cursor agent interaction cycle:
   - **`afterFileEdit`**: Fires immediately after agent edits a file, before agent continues reasoning
   - **`beforeShellExecution`**: Fires before agent executes shell command, can block execution
   - **`beforeSubmitPrompt`**: Fires when user submits prompt, before agent processes it

3. **Deterministic Checks**: Cursor Hooks execute deterministic checks against Standards Cursor Rules and Templates

4. **Violation Writing**: Cursor Hooks write violation files to `{assets}/execution/violations/` if non-compliant (custom BaldlyRepo pattern)

5. **Agent Observation**: Agents observe violations in next loop iteration, fix issues using Cursor Commands

## Benefits

- **Fast Detection**: Immediate feedback during creation and editing
- **Automatic**: No agent prompting required
- **Deterministic**: Can be checked by shell scripts
- **Environment-Level**: Operates at Cursor agent loop level
- **Persistent**: Violations persist until fixed

## Tradeoffs

- **Not Agent Reasoning**: Cursor Hooks cannot perform complex reasoning (but this enables speed)
- **Shell Scripts Only**: Must be shell scripts, not JavaScript (but this enables determinism)
- **Fast Execution Required**: Must complete quickly (<500ms) (but this enables responsiveness)

## Boundaries

Does not cover specific hook implementations or detailed script examples. See hook reference modules for implementation details.

