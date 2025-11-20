---
module_id: baldlyrepo-rule-types-reference
title: "Cursor Rules Types Reference"

type: reference
status: draft
tags: [behavioral-cursor-rules, cursor-rules, governance, reference, rules-application-mechanisms, rule, standards-cursor-rules]

module_type_display: reference
module_layer: navigation
module_cardinality: many

created: 2025-01-20
updated: 2025-01-20
version: 1.0.0

description: >
  Quick reference lookup for Cursor Rules types (Behavioral Cursor Rules, Standards Cursor Rules)
  with characteristics, when to use, and examples.

purpose: >
  Provide fast-navigation lookup tables for Cursor Rules types to support rule creation.

scope: >
  Provides reference information only. Does not define concepts or processes.

relationships:
  depends_on: [baldlyrepo-rules-pattern]
  uses: []
  informs: []
  constrains: []
  refers_to: []
  replaces: []
---

# Cursor Rules Types Reference

## Purpose

Quick reference lookup for Cursor Rules types with characteristics, when to use, and examples.

## Tables or Indexes

### Cursor Rules Types Comparison Table

| Type | Purpose | Checkable | Used By | Examples |
|------|---------|-----------|---------|----------|
| **Behavioral Cursor Rules** | Define HOW agents reason | No (requires agent reasoning) | Cursor Commands only | `reasoning-styles-rule.mdc` |
| **Standards Cursor Rules** | Define WHAT content must comply | Yes (deterministic) | Cursor Hooks + Cursor Commands | `markdown-standards-rule.mdc` |

### Rules Application Mechanisms Comparison Table

| Mechanism | `alwaysApply` | `file-patterns` | `description` | Discovery | Use Case |
|-----------|---------------|-----------------|---------------|-----------|----------|
| **Always Apply** | `true` | ❌ Forbidden | ⚠️ Recommended | Automatic | Universal principles |
| **Pattern Matching** | `false` | ✅ Required | ⚠️ Recommended | Automatic | File-type-specific |
| **Intelligent** | `false` | ❌ Forbidden | ✅ Required (structured) | Agent discovery | Context-dependent |
| **Manual** | `false` | ⚠️ Optional | ⚠️ Recommended | Command reference | On-demand processes |

## Rule Types

### Behavioral Cursor Rules

**Purpose**: Define HOW agents reason and think

**Characteristics**:
- Guide agent reasoning process
- Cannot be checked deterministically (require agent reasoning)
- Used by Cursor Commands for reasoning guidance
- Examples: `reasoning-styles-rule.mdc`, `root-cause-analysis-rule.mdc`

**When to Create**:
- Need to guide agent reasoning approach
- Need to enforce thinking patterns
- Need to ensure systematic problem-solving

**Key Distinction**: Behavioral Cursor Rules are **never** consumed by Cursor Hooks or BaldlyRepo Templates—only by Cursor Commands.

### Standards Cursor Rules

**Purpose**: Define WHAT content must comply with

**Characteristics**:
- Provide checkable criteria in Quality Standards sections
- Can be checked deterministically by Cursor Hooks
- Used by Cursor Hooks for detection and Cursor Commands for fix guidance
- Examples: `markdown-standards-rule.mdc`, `naming-conventions-rule.mdc`

**When to Create**:
- Need to enforce content quality standards
- Need checkable criteria for validation
- Need to guide fixes with clear requirements

**Key Distinction**: Standards Cursor Rules provide **deterministic checkable criteria** that Cursor Hooks can implement as shell script logic.

## Organisation and Sorting

Rule types listed by purpose (Behavioral vs Standards). Application mechanisms table shows configuration patterns.

## Usage Notes

Use this reference to select appropriate rule type and application mechanism when creating new rules. See Cursor Rules Pattern for implementation details.

