# OctoAcme — Project Management Docs (README)

## Summary

OctoAcme follows a structured yet iterative project management approach designed to balance customer focus with delivery efficiency. The lifecycle spans five key phases: **Initiation** (defining the business need and success metrics), **Planning** (breaking work into shippable increments and identifying dependencies), **Execution** (daily standups and incremental delivery), **Release** (standardized deployment with rollback plans), and **Close & Retrospective** (capturing learnings and improvements). This phased approach ensures alignment early while maintaining flexibility to adapt during delivery.

The organization operates with clearly defined roles that distribute accountability: **Project Managers** coordinate schedules, risks, and communications; **Product Managers** define what should be built and prioritize the backlog; **Developers** implement features and collaborate on technical decisions; and **QA/Testing** validates acceptance criteria. Regular communication cadences—including daily standups (15 min), weekly delivery syncs, and monthly stakeholder updates—keep all personas informed and enable rapid escalation of blockers. A strong emphasis on psychological safety and data-driven decisions ensures that feedback loops inform continuous improvement.

Quality assurance is embedded throughout execution rather than treated as a final gate. Teams maintain automated testing in CI (unit, integration, and security scanning), define clear acceptance criteria in the backlog, and follow a PR workflow with peer review requirements before merge. Pre-release requirements include passing CI, documented rollback plans, and smoke tests on staging. When issues do occur, the organization has a structured escalation path (team → PM → Product Lead → Sponsor) and incident response procedures to minimize impact.

Finally, OctoAcme institutionalizes learning through retrospectives held after each sprint or milestone, where teams capture "what went well" and "what could be improved" and convert insights into tracked action items with clear owners and due dates. This commitment to continuous improvement, combined with accessible documentation in project repositories and Copilot Spaces, accelerates onboarding, reduces knowledge silos, and enables consistent execution across teams.

## Documents

- [Project Management Overview](./octoacme-project-management-overview.md) — High-level introduction to OctoAcme's approach, principles, roles, and artifacts
- [Project Initiation](./octoacme-project-initiation.md) — Validation, stakeholder alignment, and authorization of new work
- [Project Planning](./octoacme-project-planning.md) — Breaking work into shippable increments, estimating, and identifying dependencies
- [Execution & Tracking](./octoacme-execution-and-tracking.md) — Day-to-day workflows, quality practices, and progress reporting
- [Release & Deployment](./octoacme-release-and-deployment.md) — Standardized release processes, rollback procedures, and incident response
- [Retrospective & Continuous Improvement](./octoacme-retrospective-and-continuous-improvement.md) — Capturing learnings and converting them into actionable improvements
- [Roles & Personas](./octoacme-roles-and-personas.md) — Definition of Project Manager, Product Manager, Developer, and QA roles and responsibilities
- [Risks & Communication](./octoacme-risks-and-communication.md) — Risk management, stakeholder communication, and escalation paths

## How to use these docs

- **To propose an edit**: Open an issue using the "Add Content to Project Management Process Docs" template and link this README.
- **To add a new process doc**: Create a file in `docs/` and reference it in this README; use the template to request reviews.
- **To stay updated**: Keep this README synchronized whenever documents are added, moved, or renamed.

## Acceptance Criteria

- [x] README added at `docs/README.md`
- [x] Includes comprehensive summary of OctoAcme project management processes
- [x] Contains working relative links to all files in `docs/`
- [x] Ready for review and approval by Project Manager or designated reviewer
