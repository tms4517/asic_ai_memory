# ASIC AI Memory
## A Unified Engineering Knowledge Graph for ASIC Development

## Executive Summary

ASIC AI Memory is a unified engineering knowledge platform that combines:

- **RTL semantic understanding (slang)**
- **Synthesized design structure (Yosys RTLIL)**
- **Engineering intent (Obsidian)**
- **Historical evolution (Git)**

to enable AI-assisted design understanding, impact analysis, root-cause investigation, onboarding, design reviews, verification planning, and team-wide knowledge sharing.

The platform acts as a persistent memory layer for ASIC projects, allowing both engineers and AI agents to access not only the implementation of a design, but also the reasoning behind it, ownership, historical decisions, verification status, synthesizable hardware structure, and ongoing work associated with it.

Unlike traditional documentation systems, ASIC AI Memory continuously connects information extracted from RTL, synthesized hardware representations, documentation repositories, version control history, bug tracking systems, and team knowledge into a unified graph that can be queried through AI assistants such as Claude Code, GitHub Copilot, Cursor, ChatGPT, and future engineering-focused AI agents.

---

# Problem Statement

Modern ASIC projects involve large numbers of engineers distributed across multiple teams. Information relevant to understanding and modifying a design is spread across many individuals, repositories, tools, and communication channels.

## Design Engineering

Design engineers are responsible for:

- Developing RTL modules and subsystem integrations
- Maintaining timing constraints
- Running CDC/RDC analysis
- Performing synthesis
- Running power estimation and analysis
- Creating assertions and design checks
- Supporting verification and backend teams

## Verification Engineering

Verification engineers are responsible for:

- Developing block-level verification environments
- Creating subsystem and SoC test environments
- Writing directed and constrained-random tests
- Building coverage models
- Developing firmware and C-based validation tests
- Identifying and reporting design bugs

## Backend Engineering

Backend teams are responsible for:

- Static Timing Analysis (STA)
- Design For Testability (DFT)
- Clock-tree synthesis
- Place-and-route (PnR)
- Physical implementation
- Power analysis
- Signoff

## Cross-Team Communication

Examples include:

### Verification → Design

- Bug reports
- Waveform analysis
- Failing test cases
- Coverage gaps

### Design → Verification

- Bug-fix notifications
- Root-cause analysis
- Test validity reviews

### Backend → Design

- Timing closure feedback
- Unconstrained endpoints
- Synthesis reports
- CDC/RDC issues

### Design → Backend

- Constraint updates
- Timing exceptions
- Implementation guidance

---

# The Core Problem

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
- Physical implementation intent is disconnected from source RTL context
- Knowledge is lost when engineers change teams or leave projects

---

# Vision

```text
Engineer
    │
    ▼
Claude Code / GitHub Copilot
    │
    ▼
Graphify MCP
    │
    ├─────────────────────────────────────────────────────┐
    │                                                     │
    ▼                                                     ▼

Design Knowledge Layer                         Human Knowledge Layer

RTL Semantics (slang)                          Obsidian Knowledge Base
Synthesized Graph (RTLIL)                      Design Reviews
Git History                                   Architecture Decisions
Test Results                                  Bug Investigations
Constraint Data                               Ownership Information
CDC/RDC Analysis                              Team Processes

    └─────────────────────────────────────────────┬─────────┘
                                                  │
                                                  ▼

                               Unified Engineering Knowledge Graph

                                                  │
                                                  ▼

                                       ASIC AI Memory Platform
```

---

# Proposed Solution

ASIC AI Memory builds a continuously evolving engineering knowledge graph.

Rather than storing files, the platform stores **relationships** between design elements, engineers, decisions, synthesis results, verification evidence, and historical changes.

---

# Component 1: RTL Semantic Graph

**Technology: slang**

slang serves as the primary SystemVerilog front-end and elaboration engine.

Its responsibility is understanding the design exactly as an engineer sees it from source code.

## Extracted Knowledge

### Design Structure

- Modules
- Interfaces
- Packages
- Classes
- Parameters
- Typedefs
- Enums

### Hierarchy

- Instances
- Elaborated hierarchy
- Generate expansions
- Parameter overrides

### Signals

- Nets
- Registers
- Variables
- Ports
- Interfaces

### Behavior

- Always blocks
- always_ff
- always_comb
- State machines
- Assertions
- Properties
- Sequences
- Assumptions
- Cover properties

### Dependencies

- Signal read/write relationships
- Register dependencies
- Clock domains
- Reset domains
- Module dependencies

---

# Component 2: Synthesized Hardware Graph

**Technology: Yosys + RTLIL**

While slang provides semantic understanding of the source code, Yosys provides a structural understanding of the actual synthesized hardware.

Yosys generates RTLIL (RTL Intermediate Language), which becomes a second graph representation of the design.

## Extracted Knowledge

### Hardware Elements

- Flip-flops
- Latches
- Memories
- Adders
- Multipliers
- Muxes
- Comparators
- FSM encodings
- Arithmetic structures

### Connectivity

- Driver/load relationships
- Fan-in analysis
- Fan-out analysis
- Logic cones
- Register-to-register paths

### Synthesis Insights

- Logic depth
- Critical structures
- Resource utilization
- Signal propagation paths
- Optimization effects

---

## Why Both Graphs Matter

RTL semantics and synthesized structure answer different questions.

### Source-Level Questions (slang)

- What does this module do?
- Which clock domain owns this register?
- Why was this assertion added?
- Which interface drives this signal?

### Hardware-Level Questions (RTLIL)

- What logic ultimately drives this flop?
- What is the fanout of this control signal?
- Which mux selects this path?
- How many logic levels exist between source and destination?

Combining both views creates traceability between:

```text
RTL Source
     │
     ▼
slang Symbol
     │
     ▼
Synthesized RTLIL Objects
     │
     ▼
Hardware Implementation
```

---

# Component 3: Engineering Knowledge Repository

**Technology: Obsidian**

Captures engineering intent that does not exist in RTL.

## Captured Information

### Architecture

- Design decisions
- Architecture reviews
- Integration strategies
- Future plans

### Design Knowledge

- CDC assumptions
- Reset assumptions
- Timing assumptions
- Power intent

### Verification

- Test plans
- Coverage strategies
- Outstanding gaps

### Ownership

- Component ownership
- Domain experts
- Review responsibilities

---

# Component 4: Historical Knowledge Graph

**Technology: Git**

Git provides the historical evolution of the design.

## Captured Information

### Design History

- Change history
- Commit ownership
- Bug-fix lineage
- Architectural evolution

### Engineering Knowledge

- Why code changed
- When changes occurred
- Review history
- Feature development history

### Cross-Linking

Example:

```text
Module
    │
    ▼
Modified By
    │
    ▼
Commit

Commit
    │
    ▼
References

Bug
```

This enables questions such as:

- Why was this logic added?
- Who previously modified this module?
- When did the timing regression first appear?

---

# Component 5: Work Coordination Layer

Maintains awareness of ongoing engineering activity.

## Captured Activities

- Active investigations
- Bug-fix efforts
- Constraint updates
- Verification campaigns
- CDC closure activities
- Timing closure activities

Participating AI agents can use this information to avoid duplicated investigations and identify current work owners.

---

# Unified Knowledge Graph Schema

The knowledge graph links:

## Design

- Module
- Instance
- Port
- Signal
- Register
- Assertion
- Constraint

## Hardware

- RTLIL Cell
- Logic Cone
- Memory
- FSM
- Datapath

## Human Context

- Engineer
- Team
- Design Review
- Decision
- Architecture Note

## Verification

- Test
- Coverage Item
- Bug
- Failure

## History

- Commit
- Branch
- Feature
- Regression

### Example Relationships

```text
Module
    ├─ CONTAINS ─────► Register
    ├─ IMPLEMENTED_AS ► RTLIL Cell
    ├─ MODIFIED_BY ──► Commit
    ├─ OWNED_BY ─────► Engineer
    └─ DOCUMENTED_IN ► Obsidian Note

Register
    ├─ CLOCKED_BY ───► Clock Domain
    ├─ FEEDS ────────► Logic Cone
    └─ VERIFIED_BY ──► Test

Commit
    ├─ REFERENCES ───► Bug
    └─ INTRODUCED ───► Feature
```

---

# Example Queries

## Design Understanding

**Explain reset_ctrl.**

Returns:

- Functional purpose
- Source RTL location
- Hierarchical context
- Design notes
- Ownership information
- Verification status

## Impact Analysis

**What is impacted if reset_ctrl changes?**

Returns:

- Dependent modules
- Downstream logic
- Related assertions
- CDC implications
- Verification coverage
- Historical bugs

## Root Cause Investigation

**Has a similar timing issue occurred before?**

Returns:

- Previous violations
- Related commits
- Historical fixes
- Design reviews
- Previous owners

## Hardware Exploration

**What logic ultimately drives dma_req?**

Returns:

- RTL source path
- RTLIL logic cone
- Register boundaries
- Control dependencies
- Fan-in relationships

## Work Coordination

**Is anyone currently modifying the DDR controller?**

Returns:

- Active engineers
- Open investigations
- Recent commits
- Pending reviews

---

# Expected Benefits

## Engineering Productivity

- Reduced onboarding time
- Faster design understanding
- Faster impact analysis
- Faster bug resolution
- Improved design discoverability

## AI Effectiveness

- Project-wide context awareness
- Historical decision awareness
- Hardware-aware reasoning
- Better root-cause analysis
- More accurate engineering responses

## Knowledge Retention

- Reduced loss of tribal knowledge
- Persistent engineering memory
- Long-term architectural preservation
- Improved reuse of prior investigations

## Cross-Team Collaboration

- Reduced duplicate investigations
- Improved ownership discovery
- Better design-review efficiency
- Improved team alignment

---

# Long-Term Vision

ASIC AI Memory becomes the shared memory system for ASIC development, where every engineer and every AI assistant operates with access to the same continuously evolving understanding of:

- The RTL source code
- The synthesized hardware structure
- The architecture
- The design intent
- The verification strategy
- The implementation history
- The active work being performed across the project

The result is a project-wide engineering memory that transforms fragmented engineering information into a continuously connected knowledge graph, enabling engineers and AI systems to understand designs faster, make better decisions, avoid repeated investigations, and retain knowledge across the lifetime of the project.
