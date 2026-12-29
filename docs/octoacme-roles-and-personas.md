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

## UX/Design Leads

### Role Summary
UX/Design Leads own user research, interaction design, accessibility, and design quality. They help the team understand customer needs and turn them into usable, consistent experiences.

### Responsibilities
- Conduct or synthesize user research and usability validation
- Define interaction patterns, user flows, prototypes, and design specifications
- Set accessibility and visual design standards
- Review implementations for design and usability quality
- Identify and communicate design risks and dependencies

### Goals
- Improve usability, accessibility, and customer satisfaction
- Create consistent experiences across product capabilities
- Reduce rework caused by late discovery of customer or design concerns

### Typical Communication
- Design reviews and user research readouts
- Collaboration sessions with product and engineering
- Accessibility and acceptance-criteria reviews

### Interactions with Existing Roles
- Work with Product Managers to frame problems and validate proposed outcomes.
- Work with Developers on feasibility and implementation details.
- Partner with QA/Testing and Project Managers on acceptance criteria, usability risks, and review timing.
- Engage Stakeholders and users to represent customer needs and gather feedback.

---

## QA/Quality Engineering Leads

### Role Summary
QA/Quality Engineering Leads define test strategy and quality gates across development and release. They focus on preventing defects and verifying that product changes meet acceptance criteria.

### Responsibilities
- Define test approaches, quality gates, and release verification plans
- Maintain test automation and coordinate manual test coverage
- Analyze defects and recommend improvements to testability
- Validate acceptance criteria with Product Managers and delivery teams
- Track quality risks and communicate release readiness

### Goals
- Detect defects early and reduce escaped defects
- Maintain reliable, repeatable automated testing
- Give delivery teams clear evidence for release decisions

### Typical Communication
- Test planning and defect triage
- Quality-risk reviews with the Project Manager
- Acceptance reviews with Product Managers and Developers

### Interactions with Existing Roles
- Collaborate with Developers on testability, test coverage, and defect resolution.
- Work with Product Managers to make acceptance criteria observable and measurable.
- Coordinate with Project Managers on quality risks, schedules, and release gates.
- Support UX/Design Leads with usability and accessibility validation.

---

## Release Managers / Delivery Leads

### Role Summary
Release Managers / Delivery Leads coordinate release readiness, deployment activities, rollout, and rollback. They provide a clear owner for release logistics and go/no-go decisions.

### Responsibilities
- Coordinate deployment windows and release plans
- Confirm that CI, security checks, acceptance criteria, and smoke tests are complete
- Document rollout and rollback plans
- Coordinate announcements and operational readiness
- Track and escalate unresolved release risks

### Goals
- Deliver production changes safely and predictably
- Minimize downtime and rollback complexity
- Keep stakeholders informed about release status

### Typical Communication
- Release planning and go/no-go meetings
- Deployment status updates
- Incident and rollback coordination

### Interactions with Existing Roles
- Work with Project Managers on schedules and cross-team dependencies.
- Coordinate with Developers and QA/Quality Engineering Leads on readiness evidence.
- Partner with Support/Operations Leads on monitoring, communication, and rollback readiness.
- Align with Product Managers and Stakeholders on scope, timing, and customer impact.

---

## Security and Compliance Leads

### Role Summary
Security and Compliance Leads define and review security and compliance requirements. They help teams identify, document, and address risk throughout delivery.

### Responsibilities
- Define applicable security and compliance controls
- Review designs and implementation for potential exposure
- Coordinate security testing and remediation
- Advise teams on evidence and approval requirements
- Escalate unresolved high-impact risks

### Goals
- Reduce security and compliance risk
- Integrate controls early in delivery
- Maintain clear audit and decision records

### Typical Communication
- Threat, control, and compliance reviews
- Security defect and remediation discussions
- Risk escalations through project governance

### Interactions with Existing Roles
- Advise Developers on secure implementation and remediation.
- Coordinate validation with QA/Quality Engineering Leads.
- Work with Project Managers to expose risk, owners, timelines, and escalation needs.
- Provide Sponsors or other Stakeholders with clear risk and approval information.

---

## Support/Operations Leads

### Role Summary
Support/Operations Leads represent operational readiness and the customer support perspective. They ensure the team can observe, diagnose, support, and recover deployed services.

### Responsibilities
- Review observability, runbooks, support workflows, and diagnostic information
- Prepare support and operations teams for releases
- Track recurring customer issues and operational trends
- Coordinate incident response and mitigation
- Communicate customer impact and support expectations

### Goals
- Improve operational readiness and mean-time-to-recovery
- Reduce support burden and customer disruption
- Turn production experience into actionable product improvements

### Typical Communication
- Operational readiness reviews
- Incident and problem-management updates
- Customer-impact and support trend reports

### Interactions with Existing Roles
- Work with Developers and QA/Quality Engineering Leads on diagnostics, monitoring, and test scenarios.
- Partner with Release Managers on deployment, rollback, and announcements.
- Share recurring issues and customer feedback with Product Managers.
- Coordinate schedules and escalations with Project Managers.

---

## Business Analysts / Requirements Leads

### Role Summary
Business Analysts / Requirements Leads clarify stakeholder needs and translate them into consistent, testable requirements. They reduce ambiguity between business intent and delivery work.

### Responsibilities
- Gather and analyze stakeholder needs
- Document workflows, requirements, assumptions, and dependencies
- Resolve requirement conflicts and ambiguities
- Support backlog refinement and traceability
- Help teams validate that delivered work satisfies the agreed need

### Goals
- Reduce ambiguity and rework
- Improve alignment between stakeholders and delivery teams
- Keep requirements traceable to outcomes and acceptance criteria

### Typical Communication
- Requirements and process workshops
- Backlog refinement and acceptance reviews
- Decision logs and stakeholder clarifications

### Interactions with Existing Roles
- Partner with Product Managers on priorities and desired outcomes.
- Work with Developers on feasibility and detailed specifications.
- Collaborate with QA/Quality Engineering Leads on measurable acceptance criteria.
- Engage Stakeholders and UX/Design Leads to validate needs and workflows.

---

## Data/Analytics Leads

### Role Summary
Data/Analytics Leads define how project outcomes are measured, instrumented, analyzed, and reported. They help teams make decisions from reliable evidence.

### Responsibilities
- Define success metrics and reporting requirements
- Specify telemetry and experiment instrumentation
- Analyze usage, performance, and experiment results
- Identify measurement gaps and data-quality risks
- Communicate findings and recommended decisions

### Goals
- Improve the accuracy and timeliness of outcome measurement
- Make instrumented, evidence-based decisions
- Close the loop between delivery and measurable impact

### Typical Communication
- Metrics and instrumentation reviews
- Experiment and adoption analysis
- Stakeholder outcome updates

### Interactions with Existing Roles
- Work with Product Managers to define success measures and validate outcomes.
- Partner with Developers on telemetry implementation and data quality.
- Help Project Managers track meaningful delivery and outcome signals.
- Present findings to Stakeholders and advise UX/Design Leads on research evidence.

---

## Change/Enablement Leads

### Role Summary
Change/Enablement Leads plan adoption, training, documentation, and stakeholder communication. They ensure a delivered change is understood and usable beyond the technical implementation.

### Responsibilities
- Assess stakeholder and customer readiness for change
- Coordinate training and enablement materials
- Plan communications and adoption support
- Track adoption issues and feedback
- Align release timing with change activities

### Goals
- Increase successful adoption and minimize disruption
- Ensure audiences receive clear, timely guidance
- Connect delivery completion with real customer and organizational outcomes

### Typical Communication
- Enablement and communications planning
- Stakeholder readiness reviews
- Adoption updates and feedback reports

### Interactions with Existing Roles
- Coordinate with Product Managers on messaging and intended customer outcomes.
- Work with Project Managers on rollout sequencing and milestones.
- Partner with Support/Operations Leads on training, documentation, and customer readiness.
- Use UX/Design and Data/Analytics inputs to improve adoption materials and measure effectiveness.

---

## Role Selection

These personas describe capabilities and accountability patterns rather than requiring every project to create every role as a separate full-time position. Small projects may combine personas, while larger or regulated projects may assign them separately. Each project should document named owners, decision boundaries, and handoffs so that accountability remains clear even when a person has multiple responsibilities.

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

