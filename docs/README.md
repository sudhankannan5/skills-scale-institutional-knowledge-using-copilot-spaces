# OctoAcme Project Management Docs

Welcome to OctoAcme's Project Management documentation! This README summarizes the unified approach OctoAcme uses for project delivery and links to all detailed process guides.

## Project Management Process Overview

OctoAcme operates on a **customer-first, iterative delivery model** designed to maximize value while maintaining clear accountability. The organization has structured its project lifecycle across five key phases—**Initiation, Planning, Execution, Release, and Close & Retrospective**—each with defined deliverables and decision gates. Three core roles drive all projects: Project Managers coordinate schedules and risks, Product Managers define outcomes and prioritize work, and Developers implement features in collaboration with QA/Testing teams. The process emphasizes psychological safety, data-informed decisions, and clear ownership, with lightweight but rigorous documentation maintained in project repositories.

### Core Principles
- **Customer-first:** Value and usability drive all decisions.
- **Iterative delivery:** Work is delivered in small, testable increments.
- **Clear ownership:** Each project has a named Project Manager (PM) and Product Lead.
- **Data-informed decisions:** Measure impact and iterate based on evidence.
- **Psychological safety:** Encourage feedback and learning.

### Key Roles
- **Project Manager (PM):** Coordinates delivery, schedules, risks, and communications.
- **Product Manager (PdM):** Defines outcomes, prioritizes backlog, and measures success.
- **Developers:** Implement features, collaborate on design and testability.
- **QA/Testing:** Validate quality and acceptance criteria.
- **Stakeholders:** Provide inputs and approvals.

### Core Workflows & Practices

**Planning & Execution:** Projects begin with initiation, where teams validate business need through a Project One-pager that captures the problem statement, success metrics, stakeholders, and initial risk assessment. Once approved, the Planning phase breaks work into prioritized, estimated backlog items with clear acceptance criteria and a Definition of Done. During Execution, teams follow a daily standup cadence (15 minutes), weekly delivery syncs, and sprint-based iterations tracked on GitHub Projects with columns spanning Backlog → Ready → In Progress → In Review → QA → Done.

**Quality Assurance:** Pull requests are kept small (≤400 lines), require at least one approval, and must pass automated tests and security scanning in CI before merging. Testing includes unit tests for new logic, integration tests where applicable, end-to-end smoke tests for critical flows before release, and manual QA for feature acceptance when needed. This tight feedback loop is reinforced by end-of-sprint demos and a weekly PM/PdM alignment meeting to review progress and flag emerging risks.

**Risk Management & Communication:** Risks are captured systematically in a Risk Register (tracking ID, description, impact, likelihood, owner, and mitigation) and reviewed at weekly syncs alongside a blocker escalation ladder: Level 1 triage occurs in daily standups, Level 2 involves PM escalation to Product Lead and dependent teams, and Level 3 reaches the Sponsor for business-impacting issues. Communication is standardized through weekly status templates (progress, next steps, risks, decisions needed) and role-specific touchpoints—twice-weekly standups for engineering, monthly stakeholder updates, and ad-hoc incident communication using a blameless retrospective approach.

**Continuous Improvement:** After each sprint, milestone, or incident, the team holds a 45–75 minute retrospective to capture what went well, what could improve, and 2–3 prioritized action items with clear owners and due dates. This continuous improvement culture ensures learnings feed back into the backlog and processes, with action item impact measured and celebrated to reinforce a culture of iterative refinement.

## Documentation Index

Consult each linked doc for actionable checklists, templates, and detailed guidance for your project:

- **[Project Management Overview](octoacme-project-management-overview.md)** — Concise introduction to OctoAcme's approach, roles, and key artifacts.
- **[Project Initiation Guide](octoacme-project-initiation.md)** — Initial steps to validate and authorize work, align stakeholders, and create a lightweight plan.
- **[Project Planning](octoacme-project-planning.md)** — Turn an approved initiative into an actionable plan and backlog for delivery.
- **[Execution & Tracking](octoacme-execution-and-tracking.md)** — Manage day-to-day execution and track progress toward project milestones.
- **[Risk Management & Communication](octoacme-risks-and-communication.md)** — Identify, manage, and communicate risks and dependencies.
- **[Release & Deployment Guide](octoacme-release-and-deployment.md)** — Standardize releases to production to reduce risk and improve observability.
- **[Retrospective & Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md)** — Capture learnings and convert them into actionable improvements.
- **[Roles & Personas](octoacme-roles-and-personas.md)** — Detailed definitions of typical roles and responsibilities in OctoAcme projects.

## Getting Started

- **New to OctoAcme?** Start with [Project Management Overview](octoacme-project-management-overview.md) for a high-level orientation.
- **Starting a new project?** Follow the [Project Initiation Guide](octoacme-project-initiation.md) and then [Project Planning](octoacme-project-planning.md).
- **Managing execution?** Reference [Execution & Tracking](octoacme-execution-and-tracking.md) for daily workflows and [Risk Management & Communication](octoacme-risks-and-communication.md) for escalation and reporting.
- **Ready to release?** Consult [Release & Deployment Guide](octoacme-release-and-deployment.md) for pre-release checks and deployment procedures.
- **Closing out or learning?** Use [Retrospective & Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md) to capture and act on feedback.

---

**Questions?** Reach out to your Project Manager or Product Lead. These docs are living artifacts—feedback and improvements are always welcome.
