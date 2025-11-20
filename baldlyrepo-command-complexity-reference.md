---
module_id: baldlyrepo-command-complexity-reference
title: "Cursor Commands Complexity Reference"

type: reference
status: draft
tags: [command, cursor-commands, governance, orchestration-cursor-commands, reference, task-cursor-commands, token-budget-pattern]

module_type_display: reference
module_layer: navigation
module_cardinality: many

created: 2025-01-20
updated: 2025-01-20
version: 1.0.0

description: >
  Quick reference lookup for Cursor Commands complexity levels (Lightweight, Standard,
  Expensive) with token ranges, steps, phases, and when to use each.

purpose: >
  Provide fast-navigation lookup tables for Cursor Commands complexity levels to support
  template selection.

scope: >
  Provides reference information only. Does not define concepts or processes.

relationships:
  depends_on: [baldlyrepo-command-pattern]
  uses: []
  informs: []
  constrains: []
  refers_to: []
  replaces: []
---

# Cursor Commands Complexity Reference

## Purpose

Quick reference lookup for Cursor Commands complexity levels with token ranges, steps, phases, and when to use each.

## Tables or Indexes

### Complexity Levels Table

| Complexity | Token Range | Steps | Phases | When to Use |
|------------|-------------|-------|--------|-------------|
| **Lightweight** | <1,000 | 1-5 | Single | Simple, routine tasks with minimal branching |
| **Standard** | 1,000-10,000 | 5-15 | Multi-phase | Moderate complexity with some decision points |
| **Expensive** | 10,000+ | 15+ | Multi-phase + planning | Complex work requiring planning and approval |

## Complexity Levels

See Tables or Indexes section above for complexity levels table.

## Template Selection

**Lightweight Template**: Use for simple, routine tasks
- Single phase execution
- Minimal branching
- Quick completion

**Standard Template**: Use for moderate complexity
- Multi-phase execution
- Some decision points
- Structured approach

**Expensive Template**: Use for complex work
- Multi-phase + planning
- Requires approval
- Comprehensive validation

## Organisation and Sorting

Complexity levels listed from simplest (Lightweight) to most complex (Expensive). Each entry includes token range, steps, phases, and when to use.

## Usage Notes

Use this reference to select appropriate complexity level and template when creating new commands. See Cursor Commands Pattern for implementation details.

