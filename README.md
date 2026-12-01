# System Design Roadmap

## Overview

This course has 17 modules plus a capstone, with theory, a worked example, practice questions, and a hands-on assignment in each module. Plan on 16 weeks at 6–8 hours per week.

It follows the topic areas of the software architect path:

- Principles
- Architectural styles
- Communication
- Data
- Scaling
- Reliability
- Security
- DevOps
- Cloud
- Documentation
- Leadership

### Module Structure

Every module follows the same format:

1. **Objectives:** What you can do after completing the module.
2. **Theory:** The concepts and trade-offs an architect must be able to argue.
3. **Worked example:** A concrete scenario solved step by step.
4. **Practice questions:** Answer these in writing before reviewing the short hints at the end of each module.
5. **Assignment:** A deliverable to produce and keep in your portfolio repository.

## How to Study

- Read the theory once, then close it and explain the concepts aloud or in writing. Reread it if you cannot explain it clearly.
- Answer the practice questions before reading the hints. Write 3–6 sentences and always state a trade-off.
- Complete every assignment. Reading alone does not build design skills; making and defending decisions does.
- Keep a repository named `system-design-portfolio` with one folder per module for diagrams, ADRs, notes, and code.
- Use any diagram tool, such as Excalidraw, draw.io, or Mermaid. Docker on your laptop is sufficient for the coding labs.

## 16-Week Plan

| Week | Modules | Milestone |
| --- | --- | --- |
| 1 | 1: Foundations | Estimation sheet for a real product |
| 2 | 2: Principles and patterns; 3: Architectural styles | Refactor plan: monolith to modules |
| 3 | 4: Communication and APIs | OpenAPI specification for a small service |
| 4 | 5: Scalability | Load-balanced app running locally |
| 5–6 | 6: Databases; 7: Distributed data | Data model and consistency write-up |
| 7 | 8: Caching; 9: Messaging | Cache-aside implementation plus a queue worker |
| 8–9 | 10: Reliability; 11: Observability and DevOps | Resilience test and dashboards |
| 10 | 12: Security | Threat model for one system |
| 11 | 13: DDD, CQRS, and event sourcing | Bounded-context map |
| 12 | 14: Documentation and decisions | C4 diagrams and three ADRs |
| 13 | 15: Cloud; 16: Soft skills | Cost model and stakeholder memo |
| 14–15 | 17: Case studies | Four complete designs |
| 16 | Capstone and mock interviews | Final design review |

## Scoring Assignments

Assignments are scored on a 0–3 scale across five criteria, for a maximum total of 15 points.

| Criterion | 0 points | 3 points |
| --- | --- | --- |
| Requirements | Missing or vague | Functional and non-functional requirements with numbers |
| Trade-offs | None stated | Each key choice includes alternatives and a reason |
| Scale and failure | Ignored | Capacity estimated and failure modes handled |
| Clarity | Hard to follow | Diagram plus a short narrative that anyone on the team can follow |
| Evolvability | Rigid | Notes explain how the design changes under 10x load or new requirements |

- Aim for 11 or more points before moving on.
- Below 8 points, redo the assignment after rereading the theory.
