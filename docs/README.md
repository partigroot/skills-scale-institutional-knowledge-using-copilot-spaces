# OctoAcme Project Management Docs

Welcome to the OctoAcme Project Management process documentation. This README centralizes guidance on our project management approach, key processes, and where to find detailed information on each phase of project execution.

## OctoAcme Project Management Overview

OctoAcme operates on a structured, lifecycle-based approach to project management that emphasizes **customer value**, **iterative delivery**, and **clear ownership**. The organization follows five key phases:

1. **Initiation** — Validate business need, identify stakeholders, and create a lightweight Project One-pager with problem statement, objectives, success metrics, and initial timeline.
2. **Planning** — Break work into shippable increments using a prioritized backlog with clear acceptance criteria, estimate sizing, and a defined Definition of Done.
3. **Execution** — Build, test, and review work through structured workflows (daily standups, small PRs ≤400 lines, CI/CD testing, security scanning).
4. **Release** — Deploy features to production with pre-release verification, smoke testing, and post-deploy validation.
5. **Close & Retrospective** — Capture learnings and convert them into actionable improvements.

### Core Principles
- **Customer-first**: Prioritize customer value and usability.
- **Iterative delivery**: Deliver small, testable increments.
- **Clear ownership**: Each project has a named Project Manager and Product Manager.
- **Data-informed decisions**: Measure impact and iterate based on evidence.
- **Psychological safety**: Encourage feedback and learning.

### Key Roles
- **Project Manager (PM)**: Coordinates delivery, schedules, risks, and communications.
- **Product Manager (PdM)**: Defines outcomes, prioritizes backlog, and measures success.
- **Developers**: Implement features, collaborate on design and testability.
- **QA/Testing**: Validate quality and acceptance criteria.
- **Stakeholders**: Provide inputs and approvals.

### Communication Cadence
- **Daily standups** (15 min) — Focus on progress, blockers, and dependencies.
- **Weekly PM + PdM sync** — Strategic alignment and prioritization.
- **Twice-weekly delivery team standups** — Execution and issue resolution.
- **Monthly stakeholder updates** — High-level status and decisions needed.
- **Demos/Reviews** — End of sprint or milestone to showcase progress.

### Quality & Testing
- Unit tests for new logic
- Integration tests where applicable
- End-to-end smoke tests for critical flows before release
- Security scanning in CI
- Manual QA for feature acceptance when needed

### Risk & Dependency Management
- Maintain a **Risk Register** with ID, Description, Impact, Likelihood, Owner, Mitigation, and Status.
- Review risks at weekly syncs and update status.
- Use a three-level escalation path for blockers: Team-level → PM → Product Lead → Sponsor.
- Communicate status via a single source of truth (project README or release doc).

---

## Process Documents

Detailed guidance for each phase and aspect of project management:

| Document | Purpose |
|----------|---------|
| [**octoacme-project-management-overview.md**](./octoacme-project-management-overview.md) | High-level overview of OctoAcme's approach, core roles, key artifacts, and lifecycle. Start here for orientation. |
| [**octoacme-project-initiation.md**](./octoacme-project-initiation.md) | Guide for validating and authorizing new work, including the Project One-pager template and initiation checklist. |
| [**octoacme-project-planning.md**](./octoacme-project-planning.md) | Instructions for turning an approved initiative into an actionable plan and backlog, including Definition of Done and risk management. |
| [**octoacme-execution-and-tracking.md**](./octoacme-execution-and-tracking.md) | Day-to-day execution guidance, team rhythm, PR workflows, quality practices, and execution checklist. |
| [**octoacme-release-and-deployment.md**](./octoacme-release-and-deployment.md) | Standardized approach to releasing features, including pre-release requirements, deployment checklist, rollback procedures, and release notes template. |
| [**octoacme-retrospective-and-continuous-improvement.md**](./octoacme-retrospective-and-continuous-improvement.md) | How to run retrospectives, capture learnings, track improvements, and build a continuous improvement culture. |
| [**octoacme-risks-and-communication.md**](./octoacme-risks-and-communication.md) | Risk management framework, stakeholder communication templates, and escalation paths. |
| [**octoacme-roles-and-personas.md**](./octoacme-roles-and-personas.md) | Detailed descriptions of key personas (Developers, Product Managers, Project Managers) and their responsibilities. |

---

## How to Use These Docs

- **New to OctoAcme?** Start with [octoacme-project-management-overview.md](./octoacme-project-management-overview.md) for orientation.
- **Starting a new project?** Follow the [Project Initiation Guide](./octoacme-project-initiation.md).
- **In execution?** Reference the [Execution & Tracking guide](./octoacme-execution-and-tracking.md) and use templates from [Project Planning](./octoacme-project-planning.md).
- **Preparing for release?** Use the [Release & Deployment Guide](./octoacme-release-and-deployment.md).
- **Wrapping up a project?** Conduct a retrospective using the [Retrospective Guide](./octoacme-retrospective-and-continuous-improvement.md).
- **Managing risks or communicating status?** Refer to [Risk Management & Communication](./octoacme-risks-and-communication.md).

---

## Contributing to These Docs

To suggest updates or add new content to the OctoAcme process documentation, please use the [Add Content to Project Management Process Docs](../.github/ISSUE_TEMPLATE/add-update-content-to-process-docs.yml) issue template.

Key update criteria:
- Content aligns with existing process docs and OctoAcme principles.
- Updates improve clarity or close a documented gap.
- Changes are reviewed with stakeholders when needed.

---

*Last updated: 2026-06-19*
