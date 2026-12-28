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

## UX and Product Designers

### Role Summary
UX and Product Designers turn customer and stakeholder needs into clear, usable experiences. They lead discovery and interaction design and validate that proposed solutions are understandable and accessible.

### Responsibilities
- Conduct user research, journey mapping, and usability validation
- Create flows, prototypes, and design specifications
- Collaborate on acceptance criteria and customer-facing behavior
- Partner with Engineering on implementation feasibility
- Review completed work for design quality and usability

### Goals
- Deliver intuitive, accessible, and consistent experiences
- Reduce rework caused by unclear or untested requirements
- Validate solutions against customer needs and success metrics

### Typical Communication
- Participate in kickoff, discovery, and design reviews
- Share prototypes and design specifications with Developers and QA
- Align with Product Managers on customer needs and priorities
- Communicate usability findings and design decisions to stakeholders

### Interactions with Existing Roles
- With Product Managers: define customer problems and validate proposed solutions
- With Developers: clarify interaction requirements and resolve implementation questions
- With QA/Testing: define usability acceptance criteria and review edge cases
- With Project Managers: surface design dependencies, reviews, and unresolved decisions
- With Stakeholders: present concepts and incorporate approved feedback

---

## Engineering and Technical Leads

### Role Summary
Engineering and Technical Leads provide technical direction across a project. They guide architecture, identify technical risks, and help the team make informed trade-offs.

### Responsibilities
- Define architecture and implementation approaches
- Review major technical designs and integration plans
- Identify and mitigate delivery and operational risks
- Support estimates, sequencing, and technical dependencies
- Mentor Developers and maintain engineering standards

### Goals
- Deliver maintainable, scalable, and reliable solutions
- Resolve technical ambiguity early
- Balance delivery speed with quality and long-term maintainability

### Typical Communication
- Lead or participate in technical design reviews
- Coordinate architecture and dependency discussions
- Provide technical updates in delivery syncs and risk reviews
- Document decisions and alternatives for the team

### Interactions with Existing Roles
- With Developers: set technical direction and support implementation
- With Product Managers: explain technical constraints and evaluate product trade-offs
- With Project Managers: identify technical dependencies, estimates, and delivery risks
- With QA/Testing: define testability, integration coverage, and quality safeguards
- With Stakeholders: communicate major technical decisions and risks in business terms

---

## Release Managers and Deployment Owners

### Role Summary
Release Managers and Deployment Owners coordinate release readiness and production rollout. They ensure the team has an approved, observable, and reversible deployment plan.

### Responsibilities
- Plan release windows and deployment sequencing
- Confirm release notes, approvals, and rollback plans
- Coordinate staging and production verification
- Track unresolved release blockers and mitigation steps
- Announce releases and hand off known issues

### Goals
- Deliver releases safely and predictably
- Reduce deployment failures and recovery time
- Provide a clear operational handoff after launch

### Typical Communication
- Maintain the release checklist and readiness status
- Coordinate go/no-go reviews with delivery leads
- Announce deployment timing and outcomes to stakeholders
- Document release verification and follow-up actions

### Interactions with Existing Roles
- With Developers: coordinate code readiness, deployment packages, and rollback steps
- With QA/Testing: confirm acceptance, smoke test, and verification coverage
- With Project Managers: align release timing, communications, and dependencies
- With Product Managers: validate scope and customer-facing release messaging
- With Support and Operations Leads: hand off known issues, runbooks, and monitoring
- With Stakeholders: communicate schedules, impacts, and release outcomes

---

## Support and Operations Leads

### Role Summary
Support and Operations Leads represent operational readiness and customer impact. They prepare the team to run, support, and recover the delivered solution.

### Responsibilities
- Review support plans, runbooks, and monitoring coverage
- Prepare support teams for new features and known issues
- Coordinate incident triage and escalation
- Feed recurring issues and customer feedback into planning
- Verify operational readiness before release

### Goals
- Reduce customer disruption and incident recovery time
- Ensure support teams can diagnose and resolve issues
- Improve products using operational and customer feedback

### Typical Communication
- Participate in release readiness and incident reviews
- Maintain escalation and support handoff information
- Report service trends and recurring customer issues
- Coordinate incident updates with technical and project leads

### Interactions with Existing Roles
- With Developers and Engineering Leads: validate observability and troubleshoot incidents
- With QA/Testing: identify support-impacting defects and edge cases
- With Project Managers: raise operational risks and coordinate incident communications
- With Product Managers: provide customer feedback and prioritize recurring problems
- With Stakeholders: communicate customer impact and recovery status

---

## Data and Analytics Leads

### Role Summary
Data and Analytics Leads define how project outcomes are measured and validated. They ensure that success metrics are measurable and that reporting is reliable.

### Responsibilities
- Define success metrics and measurement plans
- Design dashboards and experiment reporting
- Validate tracking, instrumentation, and data quality
- Analyze outcomes and explain evidence and limitations
- Recommend follow-up measures based on results

### Goals
- Make project outcomes measurable and comparable
- Improve the accuracy and timeliness of reporting
- Support evidence-based prioritization and iteration

### Typical Communication
- Define metrics during planning and kickoff
- Review instrumented events and reporting coverage
- Present results and interpretations in retrospectives and stakeholder reviews
- Document assumptions, data limitations, and follow-up analysis

### Interactions with Existing Roles
- With Product Managers: define success measures and experiment goals
- With Developers: specify instrumentation and data-quality requirements
- With QA/Testing: validate tracking and reporting behavior
- With Project Managers: report progress indicators and identify measurement risks
- With Stakeholders: explain outcomes and support data-informed decisions

---

## Security and Compliance Representatives

### Role Summary
Security and Compliance Representatives advise projects on applicable security, privacy, and regulatory requirements. They help teams build and demonstrate appropriate controls.

### Responsibilities
- Identify security and compliance requirements
- Review threats, controls, and remediation plans
- Advise on secure design and data-handling practices
- Coordinate required assessments and evidence collection
- Support incident, exception, and escalation processes

### Goals
- Reduce security and compliance risk
- Integrate controls early without blocking delivery unnecessarily
- Maintain clear evidence of required reviews and mitigations

### Typical Communication
- Participate in planning and design reviews
- Provide findings and remediation priorities
- Coordinate approvals and evidence needed for release
- Communicate incidents or exceptions through established escalation paths

### Interactions with Existing Roles
- With Developers and Engineering Leads: guide secure implementation and remediation
- With QA/Testing: define security test coverage and evidence
- With Product Managers: explain customer, legal, or compliance constraints
- With Project Managers: track assessment dependencies and unresolved findings
- With Stakeholders: communicate risk, approval status, and required decisions
- With Support and Operations Leads: coordinate incident response and reporting

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

