# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises. Roles describe areas of accountability, not necessarily separate people; in smaller teams, one person may cover multiple roles while making ownership and handoffs explicit.

---

## Developers

### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards.

### Responsibilities
- Implement features and fixes to meet acceptance criteria
- Write and maintain tests and documentation
- Participate in design and code reviews
- Assist in estimating and planning work
- Help identify technical risks and propose mitigations

### Goals
- Deliver reliable, maintainable code
- Reduce cycle time from idea to production
- Maintain high test coverage and observability

### Typical Communication
- Daily standups and sprint planning
- PR descriptions and code review comments
- Technical design docs when needed

---

## Product Managers

### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics

### Goals
- Maximize customer value and impact
- Make clear, data-driven prioritization decisions
- Ensure product-market fit and usability

### Typical Communication
- Weekly alignment with PM and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

---

## Project Managers

### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication

### Goals
- Deliver projects on time and within scope
- Minimize unplanned work and escalations
- Maintain transparency and alignment across stakeholders

### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

---

## UX/Product Designers

### Role Summary
UX/Product Designers research user needs and shape accessible, usable experiences through interaction and visual design. They help turn product goals into workflows and interfaces that can be validated and built.

### Responsibilities
- Research user needs and map key journeys
- Create and maintain interaction designs, prototypes, and design specifications
- Validate usability and accessibility with users and established standards
- Identify experience risks and communicate trade-offs early

### Goals
- Make the product understandable, usable, and accessible
- Validate important design assumptions before implementation
- Reduce rework through clear, timely design decisions and handoffs

### Typical Communication
- Research findings, journey maps, prototypes, and design files
- Design reviews with Product Managers and Developers
- Usability findings and acceptance considerations shared with QA/Test Leads

### Working Relationships
- Partner with Product Managers to frame user problems, prioritize experience needs, and align designs with product outcomes.
- Work with Developers on feasibility, implementation details, and design handoff; resolve differences between the intended experience and technical constraints together.
- Coordinate with QA/Test Leads so usability and accessibility expectations are represented in validation and acceptance criteria.
- Share user research and design decisions with Project Managers when they affect scope, dependencies, or schedule.

---

## QA/Test Leads

### Role Summary
QA/Test Leads coordinate the team's approach to verifying that changes meet requirements and are ready for release. Quality is shared across the team; this role makes the test strategy, evidence, and unresolved quality risks visible.

### Responsibilities
- Define test strategy, coverage, and quality gates with the delivery team
- Coordinate test planning, defect triage, and validation evidence
- Identify testability gaps and communicate quality risks and release-readiness status
- Ensure acceptance criteria have clear, verifiable outcomes

### Goals
- Detect important defects and regressions early
- Provide transparent evidence for release decisions
- Make quality expectations consistent across features and teams

### Typical Communication
- Test plans, test results, defect reports, and quality dashboards
- Acceptance-criteria reviews with Product Managers
- Release-readiness updates and risk escalation with Project Managers

### Working Relationships
- Work with Developers to design for testability, maintain automated and manual coverage, and diagnose and resolve defects.
- Partner with Product Managers to make requirements and acceptance criteria testable, and clarify intended behavior when edge cases arise.
- Coordinate with UX/Product Designers on usability and accessibility validation.
- Provide Project Managers with test progress, dependencies, unresolved defects, and evidence needed for release coordination; raise quality concerns without making schedule status a substitute for quality evidence.
- Collaborate with Security/Compliance Leads to include relevant security and compliance checks in the overall validation approach.

---

## Security/Compliance Leads

### Role Summary
Security/Compliance Leads help teams identify and address applicable security, privacy, and regulatory obligations throughout delivery. They advise on controls and evidence; product and engineering owners remain responsible for implementing agreed requirements.

### Responsibilities
- Identify applicable security, privacy, and compliance requirements with stakeholders
- Facilitate threat, privacy, and control reviews proportionate to project risk
- Advise on secure design, access, data handling, and control implementation
- Track findings, required evidence, and unresolved risks through agreed escalation paths

### Goals
- Address security and compliance needs early rather than at release time
- Make residual risks, mitigations, and approval ownership explicit
- Support delivery of trustworthy products without unnecessary process overhead

### Typical Communication
- Security and compliance requirements, threat models, and review findings
- Risk and remediation updates with Developers and Project Managers
- Control evidence and release concerns with QA/Test and release stakeholders

### Working Relationships
- Partner with Product Managers to identify data sensitivity, user expectations, and applicable requirements while shaping scope.
- Advise Developers on secure implementation and remediation; coordinate with QA/Test Leads on appropriate security validation and evidence.
- Work with Project Managers to record risks, dependencies, review timing, and escalation or approval needs in project plans and status updates.
- Coordinate with Release/DevOps Leads on deployment controls, secrets, access, and operational safeguards. Escalate unresolved risks to the designated decision-makers rather than silently accepting them.

---

## Data/Analytics Leads

### Role Summary
Data/Analytics Leads define how the team will measure whether a product or project achieves its intended outcomes. They help ensure that instrumentation, analysis, and data use are appropriate and interpretable.

### Responsibilities
- Translate product hypotheses and goals into measurable outcomes and indicators
- Define instrumentation and data quality requirements with delivery teams
- Ensure measurement plans respect privacy and applicable data policies
- Analyze results after launch and communicate limitations and findings

### Goals
- Make project outcomes measurable and useful for decisions
- Provide reliable evidence about adoption, effectiveness, and areas to improve
- Avoid collecting data without a clear purpose or appropriate safeguards

### Typical Communication
- Measurement plans, metric definitions, instrumentation requirements, and dashboards
- Analysis and outcome reviews with Product Managers and stakeholders
- Data quality and privacy considerations with Developers and Security/Compliance Leads

### Working Relationships
- Partner with Product Managers to define success measures, baselines, and hypotheses, and to interpret results against product goals.
- Work with Developers to implement and verify instrumentation, and with QA/Test Leads to include event and data-quality checks in validation.
- Consult Security/Compliance Leads on privacy, retention, and permitted data use.
- Share findings and measurement dependencies with Project Managers and stakeholders so follow-up work and decisions are visible.

---

## Release/DevOps Leads

### Role Summary
Release/DevOps Leads coordinate deployment readiness and the operational practices that move changes safely into production. They work with delivery teams to make releases repeatable, observable, and recoverable.

### Responsibilities
- Plan deployment steps, environments, and release dependencies
- Maintain or coordinate build, deployment, and release automation
- Define operational readiness needs, monitoring, rollback, and recovery plans
- Coordinate deployment handoffs and communicate release status and incidents

### Goals
- Make releases predictable, secure, and repeatable
- Reduce deployment-related incidents and recovery time
- Ensure operational ownership and observability are clear before launch

### Typical Communication
- Release plans, runbooks, deployment status, and rollback procedures
- Readiness checks and change coordination with QA/Test and Project Managers
- Operational handoff and incident information with Developers and support teams

### Working Relationships
- Partner with Developers on build pipelines, environments, service operability, and deployment requirements.
- Coordinate with QA/Test Leads on release gates and with Security/Compliance Leads on required deployment controls and evidence.
- Work with Project Managers to sequence dependencies and communicate release timing, risks, and status to stakeholders.
- Coordinate with Customer/Operations Support Leads on launch communications, known issues, support readiness, and incident handoff.

---

## Customer/Operations Support Leads

### Role Summary
Customer/Operations Support Leads represent the teams that help customers and operate or support the product after delivery. They prepare support processes and bring operational and customer feedback back into product decisions.

### Responsibilities
- Identify support, training, documentation, and operational-readiness needs
- Prepare escalation paths, known-issue guidance, and customer-facing support information
- Triage customer and operational feedback and route it to accountable teams
- Surface recurring issues and service-impacting trends after launch

### Goals
- Enable customers and support teams to adopt changes successfully
- Resolve and route issues with clear ownership and timely communication
- Turn real-world feedback into actionable product and operational improvements

### Typical Communication
- Support readiness checklists, help content, and known-issue notes
- Customer feedback and issue trends with Product Managers and Developers
- Launch and incident coordination with Project Managers and Release/DevOps Leads

### Working Relationships
- Partner with Product Managers to represent customer needs, communicate impact, and prioritize feedback for follow-up.
- Work with Developers to provide actionable issue details, reproduce problems, and coordinate fixes; share resolutions with support teams and affected customers.
- Coordinate with Release/DevOps Leads on service readiness, deployment communications, and incident response, and with QA/Test Leads on recurring quality signals.
- Keep Project Managers informed of support readiness, escalations, and customer-impacting issues so communications and follow-up work are coordinated.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
