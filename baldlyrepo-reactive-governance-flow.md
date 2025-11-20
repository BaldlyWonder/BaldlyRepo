---
module_id: baldlyrepo-reactive-governance-flow
title: "Reactive Governance Flow"

type: concept
status: draft
tags: [comprehensive-validation-flow, cursor-commands, cursor-hooks, flow, governance, process, proactive-creation-flow, reactive-governance-flow, violations-system]

module_type_display: concept
module_layer: architecture
module_cardinality: many

created: 2025-01-20
updated: 2025-01-20
version: 1.0.0

description: >
  Process describing the reactive governance flow where Cursor Hooks detect violations
  and agents fix them, showing the sequence of events and decision points.

purpose: >
  Describe the conceptual flow of reactive governance to ensure consistent reasoning
  about how violations are detected and fixed.

scope: >
  Outlines conceptual stages of reactive governance flow. Does not define procedural
  steps (see tutorials).

relationships:
  depends_on: [baldlyrepo-governance-framework]
  uses: []
  informs: [baldlyrepo-proactive-creation-flow, baldlyrepo-comprehensive-validation-flow]
  constrains: []
  refers_to: []
  replaces: []
---

# Reactive Governance Flow

## Purpose

The reactive governance flow describes how violations are detected and fixed after they occur. Cursor Hooks detect violations automatically, agents observe violations, and Cursor Commands guide fixes. This creates a reactive feedback loop that maintains compliance.

## Stages

### Stage 1: Agent Action

**Purpose**: Agent performs action (edits file, executes Cursor Commands)

**Transformation**: Repository state changes (files modified, commands executed)

**Expected Outputs**: Modified files, executed commands

### Stage 2: Cursor Hooks Detection

**Purpose**: Cursor Hooks fire automatically, check compliance

**Transformation**: Cursor Hooks execute deterministic checks against BaldlyRepo Templates and Standards Cursor Rules

**Expected Outputs**: Violation files written if non-compliant, or no violations if compliant

### Stage 3: Violation Communication

**Purpose**: Violations written to `{assets}/execution/violations/` for agent observation (custom BaldlyRepo pattern)

**Transformation**: Violation files created with details about non-compliance following violation template pattern

**Expected Outputs**: Violation files in violations directory

### Stage 4: Agent Observation

**Purpose**: Agent observes violations in next loop iteration

**Transformation**: Agent actively reads violation files from `{assets}/execution/violations/` (violations are not automatically surfaced by Cursor), understands issues

**Expected Outputs**: Agent awareness of violations

### Stage 5: Cursor Commands Guidance

**Purpose**: Agent uses Cursor Commands to fix violations

**Transformation**: Cursor Commands guide agents to read violations, perform deep validation, fix issues using Cursor Rules/BaldlyRepo Templates

**Expected Outputs**: Files fixed, violations resolved

### Stage 6: Re-Validation

**Purpose**: Cursor Hooks re-validate after fixes

**Transformation**: Cursor Hooks check compliance again, may auto-delete violations if fixed

**Expected Outputs**: Compliance confirmed, violations removed

## Transition Rationale

Flow progresses from agent action through hook detection, violation communication, agent observation, fix guidance, and re-validation. Each stage triggers the next based on compliance state—violations trigger observation and fixes, fixes trigger re-validation, compliance confirms completion.

## Key Decision Points

- **Violation Detection**: Does Cursor Hooks detect violation? → Yes: Write violation, No: Continue
- **Agent Observation**: Does agent observe violations? → Yes: Fix violations, No: Violations persist
- **Fix Success**: Are violations fixed? → Yes: Remove violations, No: Violations persist

## Constraints and Boundaries

Does not define procedural steps (see tutorials). Flow describes conceptual stages, not implementation details. Violations are environment artifacts—agents must actively discover and read violation files.

