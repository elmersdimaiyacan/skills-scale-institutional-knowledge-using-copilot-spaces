# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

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

## QA Leads / Test Managers

### Role Summary
QA Leads define and coordinate the test strategy. They ensure that quality expectations, acceptance tests, and release readiness are clear across the delivery team.

### Responsibilities
- Define test scope, coverage, and acceptance-test readiness
- Coordinate unit, integration, end-to-end, security, and manual testing
- Assess defects and help the team prioritize quality risks
- Confirm that release verification and rollback checks are complete

### Goals
- Prevent defects from reaching customers
- Make acceptance criteria measurable and testable
- Provide consistent quality signals before release

### Typical Communication
- Test planning and defect triage with Developers
- Acceptance-criteria reviews with Product Managers
- Quality and blocker updates with Project Managers
- Release verification coordination with Release Managers

### Interactions with Existing Roles
QA Leads work with Developers to add testability and address defects, with Product Managers to clarify expected behavior, and with Project Managers to track testing milestones and blockers.

---

## Release Managers / Deployment Leads

### Role Summary
Release Managers coordinate safe, observable deployments and the decisions needed to move work from readiness through production release.

### Responsibilities
- Maintain the release calendar and deployment plan
- Coordinate go/no-go readiness, rollback, and stakeholder communications
- Verify that pre-release requirements and post-deployment checks are complete
- Track release dependencies and windows

### Goals
- Deliver releases predictably and with minimal customer impact
- Ensure rollback and mitigation plans are ready
- Keep stakeholders informed about release status

### Typical Communication
- Release readiness reviews with QA and Developers
- Deployment windows and risk updates with Project Managers
- Deployment and monitoring coordination with SRE / Operations Leads

### Interactions with Existing Roles
Release Managers partner with Developers and QA on build and verification readiness, with Project Managers on timing and stakeholder coordination, and with SRE / Operations Leads on deployment safety and post-release monitoring.

---

## SRE / Operations Leads

### Role Summary
SRE / Operations Leads establish operational readiness and own the practices that keep production services reliable and observable.

### Responsibilities
- Define service-level expectations, monitoring, and alerting
- Plan incident response and operational runbooks
- Coordinate capacity, reliability, and production-support risks
- Support post-deployment verification and recovery

### Goals
- Improve availability and operational resilience
- Reduce mean time to detect and recover from incidents
- Make operational requirements visible during planning

### Typical Communication
- Reliability and telemetry reviews with Developers
- Smoke-test and incident-readiness coordination with QA
- Deployment safety reviews with Release Managers
- Operational risk updates with Project Managers

### Interactions with Existing Roles
SRE / Operations Leads work with Developers on reliability and telemetry requirements, with QA on smoke-test coverage, with Release Managers on safe deployments, and with Project Managers on operational risks.

---

## UX / Design Leads

### Role Summary
UX / Design Leads are accountable for usable, accessible experiences and consistent application of design standards.

### Responsibilities
- Lead user research, interaction design, and prototype work
- Maintain design-system and accessibility expectations
- Incorporate customer and usability feedback into delivery
- Define design acceptance criteria

### Goals
- Improve usability and accessibility
- Deliver consistent experiences across features
- Validate designs against customer needs

### Typical Communication
- Outcome and customer research reviews with Product Managers
- Feasibility and implementation reviews with Developers
- Usability and accessibility acceptance reviews with QA

### Interactions with Existing Roles
UX / Design Leads translate Product Manager priorities into experience proposals, collaborate with Developers on feasibility and implementation, and help QA define usability and accessibility checks.

---

## Business Analysts / Requirements Leads

### Role Summary
Business Analysts clarify and trace requirements so customer needs, process changes, constraints, and dependencies are understood consistently.

### Responsibilities
- Facilitate requirements discovery and process mapping
- Document requirements, edge cases, assumptions, and traceability
- Resolve requirement ambiguities and track scope changes
- Identify dependencies across teams and systems

### Goals
- Reduce rework caused by unclear or missing requirements
- Improve traceability from outcomes to implementation
- Surface cross-team dependencies early

### Typical Communication
- Requirement and prioritization workshops with Product Managers
- Scope and dependency reviews with Project Managers
- Requirement clarification and test-mapping discussions with Developers and QA

### Interactions with Existing Roles
Business Analysts partner with Product Managers on outcomes and prioritization, with Developers and QA on requirement clarity, and with Project Managers on scope, assumptions, and dependency visibility.

---

## Security / Compliance Leads

### Role Summary
Security / Compliance Leads ensure that security, privacy, and regulatory requirements are considered throughout delivery and operational use.

### Responsibilities
- Define applicable security and compliance requirements
- Review designs and releases for significant risks
- Coordinate security evidence and required approvals
- Support security incident escalation and remediation

### Goals
- Reduce security and compliance exposure
- Make risk-based decisions visible
- Integrate security checks into normal delivery

### Typical Communication
- Threat, privacy, and control reviews with Developers and SRE / Operations Leads
- Security-test planning with QA
- Risk and trade-off discussions with Product Managers
- Approval and remediation tracking with Project Managers

### Interactions with Existing Roles
Security / Compliance Leads work with Developers and SRE / Operations Leads on secure implementation and controls, with QA on security-test coverage, with Product Managers on risk-based trade-offs, and with Project Managers on dependent reviews and approvals.

---

## Scrum Masters / Delivery Leads

### Role Summary
Scrum Masters / Delivery Leads facilitate an effective team cadence, improve delivery flow, and help remove impediments that are within the team's control.

### Responsibilities
- Facilitate sprint or iteration ceremonies
- Encourage a predictable and sustainable delivery cadence
- Remove team-level blockers and coordinate escalation
- Facilitate retrospectives and follow-up on improvements

### Goals
- Improve team flow and predictability
- Increase psychological safety and active participation
- Turn impediments and retrospective actions into follow-through

### Typical Communication
- Daily delivery and impediment reviews with Developers and QA
- Backlog readiness discussions with Product Managers
- Delivery risk and escalation updates with Project Managers

### Interactions with Existing Roles
Scrum Masters / Delivery Leads partner with Project Managers on delivery risks and escalations, with Product Managers on backlog readiness and priority discussions, and with Developers and QA on flow, commitments, and continuous improvement.

---

## Applying the Expanded Role Set

The personas above are a shared vocabulary, not a requirement that every project has a separate person for every role. Small teams may combine roles when skills and capacity allow, but one person should still be accountable for each responsibility. Project Managers should identify which personas are needed during initiation and planning and record any combined or delegated ownership in the project plan.

Use these personas at key lifecycle points:

- **Initiation and planning:** confirm Product, Project, UX, requirements, security, operations, testing, delivery, and release ownership.
- **Execution:** use role interactions to make decisions, test work, resolve blockers, and manage dependencies.
- **Release:** confirm QA, Release Manager, SRE / Operations, and Security / Compliance readiness.
- **Retrospective:** assign follow-up actions with clear owners and use the role boundaries to identify accountability gaps.

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

