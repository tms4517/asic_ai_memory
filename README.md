# ASIC AI Memory

A unified graph combining design structure (RTL), engineering intent (Obsidian), and historical evolution (Git) to enable AI-assisted design understanding, impact analysis, root-cause investigation, and onboarding.

## Problem statement

ASIC projects involve a large number of people divided into teams. Teams
traditionally consist of:
- Design: Each member may be responsible for creating the RTL of one or more
          blocks in a project or integrating blocks together. Besides ensuring
          their designs compile, designers are also responsible for creating constraints, running CDC/RDC checks, synthesizing the design and
          running power estimation checks on the design. Designers may also
          be responsible for creating assertions of their RTL.
- Verification: Each member may be responsible for verifying the RTL of one or
                more blocks in a design or creating RTL tests that verify the
                system as a whole. These teams may also create C tests that run
                on processors to verify ASIC functionality.
- BE: Run STA analysis on the RTL, insert DFT cells in the design and
      PNR the design.

Besides intra team discussions, inter-team discussions typically include:
- Verification -> Design: Bugs found in the design and the test case that
                          uncovers it.
- Design -> Verification: Reporting whether a bug is fixed or if a test case is
                          not valid.
- BE -> Design: Reporting unconstrained endpoints, reviewing synthesis reports,
                adjusting constraints to meet timing.

These roles may further be sub-divided amongst teams and there may be further
responsibilities not mentioned above. Discussions are also not limited to the
above.

All in all, besides the RTL there is a lot more information about the project
that is valuable. At any point in time, an engineer and their AI agent may
only be aware of information that they are involved with or is in their
workspace.

We need a way of capturing and sharing this information so that AI agents can work faster, and provide more accurate responses. We need a way of letting a
users AI agent know what tasks are currently being worked on by other users to
prevent duplication of efforts.

## Solution


