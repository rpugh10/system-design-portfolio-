# System Design Roadmap

## Overview 
This course has 17 modules plus a capstone, each with theory, a worked example, practice questions and a hands-on assignment; plan on 16 weeks at 6-8 hours a week. It follows the topic areas of the software architect path: principles, styles, communication, data, scaling, reliability, security, DevOps, cloud, documentation and leadership.
Every module has the same shape
1.  Objectives: what you can do afterwards.
2.  Theory: the concepts, with the trade-offs an architect must be able to argue.
3.  Worked example: one concrete scenario solved step by step.
4.  Practice questions: answer them in writing first; short answer hints sit at the end of each module.
5.  Assignment: a deliverable you produce and keep in a portfolio repo.
How to study
• Read the theory once, then close it and explain it aloud or in writing. If you cannot, reread.
• Answer practice questions before reading the hints. Write 3-6 sentences, and always state a trade-off.
• Do every assignment. Reading alone does not build design skill; making and defending decisions does.
• Keep a repo called system-design-portfolio with one folder per module (diagrams, ADRs, notes, code).
• Use any diagram tool (Excalidraw, draw.io, Mermaid). Docker on your laptop is enough for the coding labs.
16-week plan
Weeks
Modules
Milestone
1
1 Foundations
Estimation sheet for a real product
2
2 Principles and patterns, 3 Architectural styles
Refactor plan: monolith to modules
3
4 Communication and APIs
OpenAPI spec for a small service
4
5 Scalability
Load-balanced app running locally
5-6
6 Databases, 7 Distributed data
Data model and consistency write-up
7
8 Caching, 9 Messaging
Cache-aside plus a queue worker
8-9
10 Reliability, 11 Observability and DevOps
Resilience test and dashboards
10
12 Security
Threat model for one system
11
13 DDD, CQRS and event sourcing
Bounded-context map
12
14 Documentation and decisions
C4 diagrams and 3 ADRs
13
15 Cloud, 16 Soft skills
Cost model and stakeholder memo
14-15
17 Case studies
Four full designs
16
Capstone and mock interviews
Final design review
Scoring your assignments (0-3 per row, total out of 15)
Criterion
0
3
Requirements
Missing or vague
Functional and non-functional requirements, with numbers
Trade-offs
None stated
Each key choice has alternatives and a reason
Scale and failure
Ignored
Capacity estimated, failure modes handled
Clarity
Hard to follow
Diagram plus a short narrative anyone on the team could follow
Evolvability
Rigid
Notes how the design changes at 10x load or new requirements
Aim for 11 or more before moving on. Below 8, redo the assignment after rereading the theory.
