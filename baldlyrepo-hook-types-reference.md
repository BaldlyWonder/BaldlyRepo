---
module_id: baldlyrepo-hook-types-reference
title: "Cursor Hooks Types Reference"

type: reference
status: draft
tags: [afterfileedit, beforeshellexecution, beforesubmitprompt, cursor-hooks, governance, hook, reference, violations-system]

module_type_display: reference
module_layer: navigation
module_cardinality: many

created: 2025-01-20
updated: 2025-01-20
version: 1.0.0

description: >
  Quick reference lookup for Cursor Hooks event types and their use cases, with configuration
  patterns and best practices.

purpose: >
  Provide fast-navigation lookup tables for Cursor Hooks event types to support hook creation.

scope: >
  Provides reference information only. Does not define concepts or processes.

relationships:
  depends_on: [baldlyrepo-hooks-pattern]
  uses: []
  informs: []
  constrains: []
  refers_to: []
  replaces: []
---

# Cursor Hooks Types Reference

## Purpose

Quick reference lookup for Cursor Hooks event types and their use cases, with configuration patterns and best practices.

## Tables or Indexes

### Cursor Hooks Event Types Table

| Event Type | Stability | Input | Output | Use Case |
|------------|-----------|-------|--------|----------|
| **beforeShellExecution** | Stable | Command, CWD | Permission (stdout JSON required) | Block unsafe commands |
| **afterFileEdit** | Stable | File path, edits | None (void - stdout not read) | Validate template compliance, write violation files |
| **beforeSubmitPrompt** | Stable | Prompt text | Continue (stdout JSON required) | Check for active violations |

## Hook Event Types

### Stable Events (Production-Ready)

**`beforeShellExecution`**: Called before any shell command executes
- **Input**: `{ "command": "<full terminal command>", "cwd": "<current working directory>" }`
- **Output**: `{ "permission": "allow" | "deny" | "ask", "user_message": "...", "agent_message": "..." }`
- **Use Case**: Block unsafe commands, enforce security policies, audit command execution

**`afterFileEdit`**: Called after the agent edits a file
- **Input**: `{ "file_path": "<absolute path>", "edits": [{ "old_string": "...", "new_string": "..." }] }`
- **Output**: None (void hook - Cursor doesn't read stdout)
- **File System Writes**: Write violation files to `{assets}/execution/violations/` if non-compliant
- **Use Case**: Validate template compliance, check standards rule criteria, write violations

**`beforeSubmitPrompt`**: Called before user submits prompt
- **Input**: `{ "prompt": "<user prompt>" }`
- **Output**: `{ "continue": true | false }`
- **Use Case**: Check for active violations, enforce pre-submission checks

## Configuration Pattern

```json
{
  "version": 1,
  "hooks": {
    "beforeShellExecution": [
      { "command": "./hooks/block-unsafe.sh" }
    ],
    "afterFileEdit": [
      { "command": "./hooks/validate-template.sh" }
    ],
    "beforeSubmitPrompt": [
      { "command": "./hooks/check-violations.sh" }
    ]
  }
}
```

## Best Practices

- Use repository-level configuration (`.cursor/hooks.json`) for version control
- Keep hook scripts fast (<500ms execution)
- Use deterministic checks only (no LLM calls)
- Write violations to `{assets}/execution/violations/` using violation template pattern
- Note: `afterFileEdit` hooks write violation files (void for stdout), other hooks output JSON to stdout

## Organisation and Sorting

Event types listed by stability (stable events first). Each entry includes input/output format and use cases.

## Usage Notes

Use this reference to select appropriate event type and understand input/output requirements when creating hooks. See Cursor Hooks Pattern for implementation details.

