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

## Release Manager / Release Coordinator

### Role Summary
Release Managers coordinate release readiness and ensure that deployments are planned, verified, and reversible.

### Responsibilities
- Coordinate deployment windows, release approvals, and release communications
- Confirm that acceptance criteria, tests, security scans, and rollback plans are complete
- Maintain release notes and support handoff materials
- Track release dependencies and escalate blocked readiness

### Goals
- Deliver predictable releases with minimal customer and operational risk
- Ensure every release has clear ownership, verification, and rollback steps

### Typical Communication
- Release go/no-go reviews
- Deployment plans and status updates
- Stakeholder and support notifications

### Interactions with Existing Roles
- Works with the Project Manager on schedules, dependencies, and status reporting
- Partners with Product Managers to confirm scope and customer-facing changes
- Reviews implementation readiness with Developers and QA/Testing
- Coordinates operational verification with Operations/SRE and Support Leads

---

## Security Lead

### Role Summary
Security Leads establish security expectations and help teams identify, prioritize, and remediate security risks.

### Responsibilities
- Set security and threat-modeling requirements for projects
- Review critical designs and findings from security scans
- Coordinate remediation priorities and security exception decisions
- Provide guidance during security incidents

### Goals
- Reduce preventable security risk across the delivery lifecycle
- Ensure security findings have clear owners and resolution timelines

### Typical Communication
- Threat and risk reviews
- Security findings and remediation plans
- Incident escalation and post-incident reviews

### Interactions with Existing Roles
- Advises Developers on secure implementation and code reviews
- Coordinates validation with QA/Testing
- Works with Project Managers and Product Managers to prioritize remediation and exceptions
- Partners with Operations/SRE and Incident Managers during security-related incidents

---

## Operations / SRE Lead

### Role Summary
Operations and Site Reliability Engineering Leads represent production reliability, observability, and operational readiness.

### Responsibilities
- Define service-level expectations and monitoring requirements
- Review deployment, capacity, backup, and rollback readiness
- Coordinate incident response and operational mitigations
- Identify reliability risks and improvement opportunities

### Goals
- Protect production availability and performance
- Make operational risks visible and measurable

### Typical Communication
- Operational readiness reviews
- On-call and incident coordination
- Reliability metrics and post-incident reports

### Interactions with Existing Roles
- Works with Developers on operability, telemetry, and service ownership
- Coordinates release verification with Release Managers
- Raises delivery and operational risks to Project Managers
- Partners with Support Leads and Incident Managers on customer-impacting issues

---

## UX / Design Lead

### Role Summary
UX and Design Leads ensure that project solutions meet customer needs and are clear, usable, and consistent.

### Responsibilities
- Translate customer and stakeholder needs into workflows and prototypes
- Define usability expectations and contribute acceptance criteria
- Facilitate design reviews and user validation
- Track design dependencies and unresolved usability decisions

### Goals
- Improve customer value and usability
- Reduce rework caused by late or unclear design decisions

### Typical Communication
- Discovery and design reviews
- Prototype and usability findings
- Acceptance criteria and design handoff

### Interactions with Existing Roles
- Partners with Product Managers on problem framing and customer outcomes
- Reviews implementation expectations with Developers
- Defines usability scenarios and acceptance evidence with QA/Testing
- Presents validated findings to Stakeholders and incorporates their feedback

---

## Data / Analytics Lead

### Role Summary
Data and Analytics Leads define how project outcomes will be measured and ensure teams have reliable evidence for decisions.

### Responsibilities
- Create measurement plans for success metrics
- Review instrumentation, data quality, and reporting readiness
- Analyze outcomes and communicate findings
- Identify data dependencies and unresolved metric definitions

### Goals
- Ensure product decisions are supported by accurate evidence
- Detect unexpected impact after launch

### Typical Communication
- Metrics and instrumentation reviews
- Experiment and adoption reports
- Post-release outcome summaries

### Interactions with Existing Roles
- Works with Product Managers to define and interpret success metrics
- Helps Developers instrument features and QA/Testing validate measurement
- Provides Project Managers with evidence for status, scope, and benefit tracking
- Shares findings with Stakeholders and Support Leads

---

## Support Lead

### Role Summary
Support Leads represent customer impact and ensure support teams are prepared to receive, diagnose, and communicate issues.

### Responsibilities
- Document support impacts, known issues, and escalation paths
- Provide customer feedback and recurring issue themes
- Coordinate support readiness for releases
- Route high-impact issues to delivery and incident teams

### Goals
- Improve customer readiness and issue resolution
- Reduce surprises caused by incomplete support handoffs

### Typical Communication
- Support readiness reviews
- Known-issue updates and customer communications
- Incident and escalation summaries

### Interactions with Existing Roles
- Provides customer context to Product Managers and Stakeholders
- Works with Developers on troubleshooting and known issues
- Coordinates launch communications with Release Managers
- Partners with Operations/SRE and Incident Managers during incidents

---

## Risk / Compliance Lead

### Role Summary
Risk and Compliance Leads ensure that legal, regulatory, and organizational obligations are identified and addressed throughout delivery.

### Responsibilities
- Identify applicable compliance and control requirements
- Track required evidence, approvals, and exceptions
- Assess project risks and coordinate mitigations
- Support audits and compliance reporting

### Goals
- Prevent compliance obligations from becoming late-stage delivery blockers
- Maintain clear evidence of required controls and decisions

### Typical Communication
- Compliance and control reviews
- Risk register updates
- Approval and exception documentation

### Interactions with Existing Roles
- Works with Project Managers to track obligations and dependencies
- Partners with Product Managers on scope trade-offs and approval needs
- Coordinates control design and validation with Security Leads and QA/Testing
- Reports material risks and decisions to Stakeholders

---

## Incident Manager

### Role Summary
Incident Managers coordinate response when a release or production issue affects service or customers.

### Responsibilities
- Establish incident roles, priorities, and communication cadence
- Coordinate mitigation, escalation, and status updates
- Maintain timelines and decision records
- Ensure post-incident reviews produce owned action items

### Goals
- Reduce incident duration and customer impact
- Improve organizational learning after incidents

### Typical Communication
- Incident bridges and stakeholder updates
- Action logs and escalation notices
- Blameless post-incident reviews

### Interactions with Existing Roles
- Coordinates technical response with Operations/SRE, Developers, and Security Leads
- Partners with Support Leads on customer impact and communications
- Keeps Project Managers informed of timelines, risks, and follow-up work
- Reports major impacts and decisions to Product Managers and Stakeholders

---

## Persona Accountability

Roles may be assigned to dedicated individuals or combined when team size or project scope requires it. A single person should not implicitly own an area merely because it was not assigned; the Project Manager should make named-role ownership explicit in plans and the Risk Register. Project Managers coordinate delivery and escalation, while role leads remain accountable for their domain decisions and deliverables.

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

