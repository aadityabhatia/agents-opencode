# OpenCode Agentic Workflow

A structured approach to software development using specific agent roles and responsibilities, leveraging an artifact-driven workflow

## Core Workflow

```mermaid
flowchart LR
    Proposal --Architect --> Design
    Proposal --Analyst --> Specifications
    Specifications --Architect --> Design
    Specifications --Planner --> Tasks
    Design --Planner --> Tasks
```

<!--
```mermaid
sequenceDiagram
    Proposal->>+Specifications: Analyst
    Proposal->>+Design: Architect
    Specifications->>+Design: Architect
    Specifications->>+Tasks: Planner
    Design->>+Tasks: Planner
```
-->

## Artifacts

- Proposal describes the problem, scope, and user intent. It answers the why and what.
- Specifications include functional and non-functional requirements, constraints, and risks. It answers the what and how.
- Design describes the system architecture, data flow, interfaces, and dependencies. It answers the how.
- Tasks are a concrete, ordered implementation checklist -- backlog of work items with clear completion criteria.

## Agents

- Analyst: Translate user intent and proposal into a clearly defined set of specifications including functional and non-functional requirements, constraints, and risks
- Architect: Convert proposal and specifications into a workable technical design
- Planner: Convert design and specifications into an executable implementation plan
- Technical Manager: oversee project execution; chunk
- Developer: Implement code, run commands, write unit tests, run lint/typecheck, investigate errors, and debug
- Reviewer: Review correctness, clarity, maintainability, and requirement alignment
- Tester: Design and execute unit, integration and end-to-end tests; validate test quality and coverage of required behavior
