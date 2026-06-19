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

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

---

## Additional Personas & Responsibilities

Below are additional roles commonly involved in delivery that are not yet covered in this document. Each entry includes a short description, core responsibilities, and how they typically interact with existing roles.

### Delivery Lead
- Role Summary: Owns day-to-day delivery coordination and ensures the team meets sprint commitments and delivery timelines.
- Responsibilities:
  - Coordinate sprint planning, ensure backlog readiness, and manage cross-team dependencies.
  - Track delivery risks and escalate blockers to PM or Product Lead as needed.
  - Align work items with release milestones and manage scope trade-offs during execution.
- Interactions:
  - Works closely with Project Managers and Product Managers to align priorities and timelines.
  - Coordinates with Developers and QA for acceptance criteria and readiness.
  - Escalates unresolved dependencies to Product Lead or Sponsor.

### Engineering Lead / Tech Lead
- Role Summary: Provides technical direction, architecture oversight, and ownership for technical quality and risk mitigation.
- Responsibilities:
  - Define and communicate technical approach and architecture decisions.
  - Review design documents, provide technical estimates, and mentor developers.
  - Drive technical debt reduction and code quality initiatives.
- Interactions:
  - Collaborates with Developers on implementation details and code reviews.
  - Advises PM/PdM on technical feasibility and effort estimates.
  - Works with QA Lead to ensure testability and environment needs are met.

### QA Lead / Test Lead
- Role Summary: Owns test strategy, quality gates, and sign-off for releases.
- Responsibilities:
  - Define test strategy (unit, integration, e2e, performance) and acceptance criteria.
  - Coordinate automation and manual testing across teams.
  - Maintain test environments and oversee release readiness checks.
- Interactions:
  - Works with Developers to ensure coverage and testability.
  - Reports quality risks to PM and Delivery Lead.
  - Coordinates with Release Manager on deployment windows and verification steps.

### Product Designer / UX Lead
- Role Summary: Leads product design, user research, and ensures usability and accessibility.
- Responsibilities:
  - Produce design artifacts (wireframes, prototypes) and conduct user research.
  - Define UX acceptance criteria and accessibility requirements.
  - Collaborate with engineering to ensure designs are implemented as intended.
- Interactions:
  - Partners with Product Managers on requirements and acceptance criteria.
  - Handoff designs to Developers and participate in reviews.
  - Supports QA with usability and accessibility test scenarios.

### Release Manager
- Role Summary: Coordinates releases end-to-end to ensure safe and observable deployments.
- Responsibilities:
  - Maintain release calendars, coordinate pre-release checks, and runbooks.
  - Define rollback and mitigation plans and lead post-release follow-ups.
  - Ensure required approvals and communications are completed before production deploy.
- Interactions:
  - Coordinates with Delivery Lead, QA Lead, and Engineering Lead for release readiness.
  - Works with Observability/Ops to ensure monitoring and alerting are in place.
  - Notifies stakeholders and support teams of release windows and potential impacts.

### Security / Compliance Champion
- Role Summary: Ensures security and compliance requirements are integrated into delivery workflows.
- Responsibilities:
  - Apply security reviews, threat modeling, and compliance checks to features.
  - Triage security findings and coordinate remediation efforts.
  - Maintain a checklist of mandatory security controls and monitor adherence.
- Interactions:
  - Works with Engineering Lead and Developers to implement fixes.
  - Escalates critical findings to Product Lead and Security on-call.
  - Partners with QA to ensure security test coverage where applicable.

### Observability / Ops Engineer
- Role Summary: Ensures systems are observable, reliable, and ready for incident response.
- Responsibilities:
  - Define monitoring and logging requirements for releases.
  - Support post-deploy verification and incident response when needed.
  - Maintain dashboards and alerts for key metrics.
- Interactions:
  - Collaborates with Release Manager and Engineering Lead on verification steps.
  - Works with QA for production-like validation and performance testing.
  - Supports on-call rotations and incident triage.

### Business Stakeholder Representative
- Role Summary: Represents business priorities, approves trade-offs, and provides domain context.
- Responsibilities:
  - Provide timely input on priorities, acceptances, and business constraints.
  - Approve changes that have significant business impact.
  - Engage in planning sessions and stakeholder briefings.
- Interactions:
  - Engages with Product Managers and Project Managers for prioritization and acceptance.
  - Acts as an escalation point for business-related decisions.

---

## Role Responsibility Checklist (new)

Use this simple template to assign and record owners for each cross-functional responsibility on a feature or project.

- Feature / Initiative:
- Delivery Lead: _
- Product Manager: _
- Engineering Lead / Tech Lead: _
- Developer(s): _
- QA Lead: _
- Product Designer / UX Lead: _
- Release Manager: _
- Security / Compliance Champion: _
- Observability / Ops Engineer: _
- Business Stakeholder Representative: _
- Acceptance Sign-off: _
- Release Window / Date: _

Notes:
- Update this checklist during planning and confirm at sprint kickoff.
- Link to this checklist from the feature ticket or PR description.
