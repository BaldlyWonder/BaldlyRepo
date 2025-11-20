---
module_id: baldlyrepo-proactive-creation-flow
title: "Proactive Creation Flow"

type: concept
status: draft
tags: [baldlyrepo-templates, comprehensive-validation-flow, cursor-rules, flow, governance, process, proactive-creation-flow, reactive-governance-flow]

module_type_display: concept
module_layer: architecture
module_cardinality: many

created: 2025-01-20
updated: 2025-01-20
version: 1.0.0

description: >
  Process describing the proactive creation flow where agents use BaldlyRepo Templates
  and Cursor Rules during creation to prevent violations, showing the sequence and
  decision points.

purpose: >
  Describe the conceptual flow of proactive creation to ensure consistent reasoning
  about how violations are prevented during creation.

scope: >
  Outlines conceptual stages of proactive creation flow. Does not define procedural
  steps (see tutorials).

relationships:
  depends_on: [baldlyrepo-governance-framework]
  uses: []
  informs: [baldlyrepo-reactive-governance-flow, baldlyrepo-comprehensive-validation-flow]
  constrains: []
  refers_to: []
  replaces: []
---

# Proactive Creation Flow

## Purpose

The proactive creation flow describes how agents use BaldlyRepo Templates and Cursor Rules during creation to prevent violations from occurring. This creates a proactive feedback loop that keeps work compliant as it's created.

## Stages

### Stage 1: Template Reference

**Purpose**: Agent references BaldlyRepo Template for structure guidance

**Transformation**: Agent understands required structure, sections, frontmatter fields

**Expected Outputs**: Agent awareness of template requirements

### Stage 2: Cursor Rules Application

**Purpose**: Agent applies Cursor Rules for reasoning guidance

**Transformation**: Agent applies Behavioral Cursor Rules for reasoning, Standards Cursor Rules for compliance

**Expected Outputs**: Agent awareness of behavioral constraints and quality standards

### Stage 3: Compliant Creation

**Purpose**: Agent creates compliant artifact from start

**Transformation**: Agent creates artifact following BaldlyRepo Template and Cursor Rules

**Expected Outputs**: Compliant artifact created

### Stage 4: Cursor Hooks Validation

**Purpose**: Cursor Hooks validate automatically, confirm compliance

**Transformation**: Cursor Hooks check compliance, write violation files to `{assets}/execution/violations/` if non-compliant (custom BaldlyRepo pattern)

**Expected Outputs**: Compliance confirmed or violations written

## Transition Rationale

Flow progresses from template reference through rules application, compliant creation, and hook validation. Template availability triggers structure guidance, rules applicability triggers constraint application, compliance state triggers continuation or reactive fix flow.

## Key Decision Points

- **Template Available**: Is template available? → Yes: Use template, No: Create without template
- **Rules Applicable**: Are Cursor Rules applicable? → Yes: Apply rules, No: Create without rules
- **Compliance**: Is artifact compliant? → Yes: Continue, No: Fix violations

## Constraints and Boundaries

Does not define procedural steps (see tutorials). Flow describes conceptual stages, not implementation details. Templates and rules must be available and discoverable for proactive flow to function.

