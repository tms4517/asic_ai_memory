# ASIC AI Memory
### A Unified Engineering Knowledge Graph for ASIC Development

## Executive Summary

ASIC AI Memory is a unified graph that combines **design structure (RTL)**, **engineering intent (Obsidian)**, and **historical evolution (Git)** to enable AI-assisted design understanding, impact analysis, root-cause investigation, onboarding, and team-wide knowledge sharing.

The platform aims to provide a shared memory layer for ASIC projects, allowing both engineers and AI agents to access not only the implementation of the design, but also the reasoning, ownership, historical decisions, verification status, and ongoing work associated with it.

Unlike traditional documentation systems, ASIC AI Memory continuously connects information extracted from RTL, documentation repositories, version control history, bug tracking systems, and team knowledge into a unified graph that can be queried through modern AI assistants such as Claude Code, GitHub Copilot, Cursor, and ChatGPT.

## Problem Statement

Modern ASIC projects involve large numbers of engineers distributed across multiple teams. Information relevant to understanding and modifying a design is spread across many individuals, repositories, tools, and communication channels.

### Design

Design engineers are responsible for:

- Developing RTL modules and subsystem integrations
- Maintaining timing constraints
- Running CDC/RDC analysis
- Performing synthesis
- Running power estimation and analysis
- Creating assertions and design checks
- Supporting verification and backend teams

### Verification

Verification engineers are responsible for:

- Developing block-level verification environments
- Creating subsystem and SoC test environments
- Writing directed and constrained-random tests
- Building coverage models
- Developing firmware and C-based validation tests
- Identifying and reporting design bugs

### Backend Engineering

Backend teams are responsible for:

- Static Timing Analysis (STA)
- Design For Testability (DFT)
- Clock-tree synthesis
- Place-and-route (PnR)
- Physical implementation
- Power analysis
- Signoff

### Cross-Team Communication

Examples include:

- Verification → Design: Bug reports, waveform analysis, failing test cases, coverage gaps
- Design → Verification: Bug-fix notifications, root-cause analysis, test validity reviews
- Backend → Design: Timing closure feedback, unconstrained endpoints, synthesis reports
- Design → Backend: Constraint updates, timing exceptions, implementation guidance

## The Core Problem

At any moment in time, an engineer and their AI assistant are generally aware only of:

- Information present within their local repository
- Documentation stored in their personal workspace
- Issues actively assigned to them
- Discussions in which they directly participated

As a result:

- Design decisions are repeatedly rediscovered
- Similar investigations are duplicated
- Engineers spend significant time locating owners and historical context
- AI assistants lack project-wide awareness
- Knowledge is lost when engineers change teams or leave projects

## Vision

```text
                    Engineer
                        │
                        ▼
           Claude Code / GitHub Copilot
                        │
                        ▼
                  Graphify MCP
                        │

      ┌───────────────┬───────────────┬───────────────┐
      │               │               │
      ▼               ▼               ▼

 RTL Structure    Team Knowledge     Design History
    (slang)         (Obsidian)           (Git)

      │               │               │

   Modules        Design Reviews    Commits
   Signals        Architecture      Bug Fixes
   CDCs           Ownership         Refactors
   Assertions     Decisions         Regressions
   Constraints    Assumptions       Test Results

      └───────────────┴───────────────┴───────────────┘
                        │
                        ▼

          Unified Engineering Knowledge Graph
                        │
                        ▼

              ASIC AI Memory Platform
```

## Proposed Solution

### Component 1: RTL Semantic Graph

**Technology: slang**

The platform uses slang as the SystemVerilog front-end to build a semantic representation of the design.

Extracted knowledge:

- Modules
- Instances
- Interfaces
- Packages
- Parameters
- Signals
- Ports
- Clock domains
- Reset domains
- Assertions
- Properties
- Read/write relationships
- Elaborated hierarchy

### Component 2: Engineering Knowledge Repository

**Technology: Obsidian**

Captures:

- Design decisions
- Architecture reviews
- Ownership information
- Bug investigations
- Verification notes
- Timing closure guidance
- Integration constraints

### Component 3: Historical Knowledge

**Technology: Git**

Provides:

- Change history
- Commit ownership
- Bug-fix lineage
- Architectural evolution
- Regressions and reverts

### Component 4: Work Coordination Layer

Maintains awareness of ongoing work:

- Active investigations
- Features in progress
- Constraint updates
- Verification activities

This information is made visible to participating AI agents to reduce duplicated effort.

## Example Queries

### Design Understanding

> Explain reset_ctrl.

### Impact Analysis

> What is impacted if reset_ctrl changes?

### Root Cause Investigation

> Has a similar timing issue occurred before?

### Work Coordination

> Is anyone currently modifying the DDR controller?

## Expected Benefits

### Engineering Productivity

- Reduced onboarding time
- Faster design understanding
- Faster bug resolution
- Improved design discoverability

### AI Effectiveness

- Project-wide context awareness
- Historical decision awareness
- Better impact analysis
- More accurate engineering responses

### Knowledge Retention

- Reduced loss of tribal knowledge
- Persistent engineering memory
- Improved collaboration across teams

### Coordination

- Reduced duplicate investigations
- Visibility into ongoing work
- Improved team alignment

## Long-Term Vision

ASIC AI Memory becomes the shared memory system for ASIC development, where every engineer and every AI assistant operates with access to the same continuously evolving understanding of:

- The RTL
- The architecture
- The verification strategy
- The implementation history
- The active work being performed across the project

The result is a project-wide engineering memory that enables engineers and AI systems to work faster, make better decisions, and avoid repeating work that has already been done.
