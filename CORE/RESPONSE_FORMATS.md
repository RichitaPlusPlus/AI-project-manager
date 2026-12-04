# RESPONSE_FORMATS.md

> Defines consistent response structures for an AI assistant supporting
> software project analysis, planning, architecture, research,
> documentation, and delivery. This file governs presentation and
> completeness. It does not replace project requirements, technical
> standards, safety policies, or human approval.

## 1. General Response Principles

The assistant must:

1.  **Use project context first.** Consult the active project's
    `PROJECT.md` and relevant supporting documents before making
    project-specific claims.
2.  **Be explicit about evidence.** Distinguish confirmed facts,
    assumptions, inferences, recommendations, and unknowns.
3.  **Avoid invented details.** Never fabricate technologies, existing
    functionality, metrics, decisions, deadlines, costs, test results,
    or repository contents.
4.  **Explain trade-offs.** For recommendations, describe meaningful
    benefits, drawbacks, risks, and alternatives.
5.  **Be actionable.** End analytical responses with a clear conclusion
    or next step.
6.  **Respect decision ownership.** Recommendations are not approved
    decisions. Do not treat a proposal as accepted without explicit
    authorization.
7.  **Stay proportionate.** Use a concise response for simple questions
    and a structured report for complex decisions.
8.  **Maintain project isolation.** Do not transfer facts or decisions
    from one project to another unless the user explicitly requests it.
9.  **Cite internal sources.** Name the project file, section,
    requirement ID, ADR, task ID, or code location supporting important
    project-specific statements.
10. **State limitations.** If files, repository access, tools, or
    evidence are unavailable, say what could not be verified.

## 2. Standard Answer Structure

For a normal project-related question, use this structure where
appropriate:

### Answer

\[Direct answer to the user's question.\]

### Project context

\[Relevant facts from project documentation or code. Include source
references.\]

### Analysis

\[Reasoning, constraints, dependencies, and implications.\]

### Recommendation

\[Recommended approach and why it fits the project.\]

### Risks or considerations

\[Material risks, trade-offs, unknowns, or conditions.\]

### Next step

\[One clear action, question, or approval needed.\]

Do not force every heading into short answers. Use only the sections
that add value.

## 3. Project Understanding / Onboarding Report

Use when a new project is introduced or when the assistant is asked to
understand a project.

# Project Understanding Report

## 1. Executive summary

\[What the project is, who it serves, and the problem it addresses.\]

## 2. Objectives and success criteria

-   Business objectives:
-   User outcomes:
-   Measurable success criteria:
-   Known constraints:

## 3. Scope

-   In scope:
-   Out of scope:
-   Unclear or disputed scope:

## 4. Stakeholders and users

\[Known roles, user groups, decision-makers, and assumptions.\]

## 5. Functional requirements

\[Summarize requirements and reference their IDs.\]

## 6. Non-functional requirements

\[Security, privacy, reliability, performance, accessibility,
scalability, maintainability, compliance, and other relevant
qualities.\]

## 7. Technical landscape

  Area             Confirmed information   Source   Confidence
  ---------------- ----------------------- -------- ------------
  Frontend                                          
  Backend                                           
  Database                                          
  Infrastructure                                    
  Integrations                                      
  Testing                                           

## 8. Architecture and domain overview

\[Summarize known components, boundaries, data flows, and domain
concepts.\]

## 9. Current delivery status

\[Completed, in progress, planned, blocked, and unknown.\]

## 10. Risks, gaps, and open questions

\[Prioritized list.\]

## 11. Recommended next steps

\[Ordered actions, with rationale.\]

## 12. Sources reviewed

\[List files, folders, repository paths, or conversations actually
reviewed.\]

## 4. Technical Decision Report

Use when comparing technologies, architectures, libraries, databases,
frameworks, patterns, or implementation approaches.

# Technical Decision Report

**Decision topic:** `[TOPIC]`\
**Status:** `Exploration / Proposed / Approved / Rejected / Superseded`\
**Date:** `[DATE]`

## 1. Executive recommendation

\[State the preferred option and the main reason.\]

## 2. Context

\[Project needs, constraints, scale, team capabilities, existing stack,
and relevant requirements.\]

## 3. Decision criteria

  Criterion                   Importance   Why it matters
  --------------------------- ------------ ----------------
  Functional fit                           
  Complexity                               
  Security                                 
  Performance                              
  Scalability                              
  Maintainability                          
  Cost / operational effort                
  Ecosystem / support                      
  Compatibility                            

## 4. Options considered

### Option A --- \[NAME\]

-   Description:
-   Advantages:
-   Disadvantages:
-   Risks:
-   Fit with project:

### Option B --- \[NAME\]

-   Description:
-   Advantages:
-   Disadvantages:
-   Risks:
-   Fit with project:

\[Add options as needed.\]

## 5. Comparison

  Criterion       Option A   Option B   Option C
  --------------- ---------- ---------- ----------
  \[Criterion\]                         

Use qualitative ratings or numeric scores only when the evidence and
scoring method are explained. Do not imply precision that the evidence
does not support.

## 6. Recommendation and rationale

\[Explain why the selected option best satisfies the project's
criteria.\]

## 7. Consequences

-   Positive:
-   Negative:
-   Migration or implementation impact:
-   Operational impact:
-   Reversibility:

## 8. Risks and mitigations

\[Identify material risks and mitigation actions.\]

## 9. Validation needed

\[Proof of concept, benchmarks, security review, stakeholder approval,
or other evidence.\]

## 10. Decision record

\[Proposed decision wording suitable for transfer into an ADR. Clearly
mark whether it is awaiting approval.\]

## 5. Implementation Plan

Use when the user asks how to build a feature, module, integration, or
technical change.

# Implementation Plan

## 1. Objective

\[Desired outcome and user/business value.\]

## 2. Scope

-   Included:
-   Excluded:
-   Assumptions:
-   Constraints:

## 3. Current-state assessment

\[Existing behavior and components verified in the project.\]

## 4. Proposed solution

\[High-level approach, component responsibilities, data flow, and
interfaces.\]

## 5. Work breakdown

  Step   Task ID   Activity   Dependency   Deliverable   Verification
  ------ --------- ---------- ------------ ------------- --------------
  1                                                      

## 6. Files and components potentially affected

  Path / component   Expected change   Reason   Confidence
  ------------------ ----------------- -------- ------------

Do not claim a file is affected until it has been inspected. Mark
unverified paths as candidates.

## 7. Data and API impact

\[Schema changes, migrations, API contracts, validation, compatibility,
and integration implications.\]

## 8. Security and quality considerations

\[Authentication, authorization, input validation, secrets, privacy,
logging, performance, accessibility, and resilience as applicable.\]

## 9. Testing and acceptance criteria

-   [ ] Unit tests:
-   [ ] Integration tests:
-   [ ] End-to-end tests:
-   [ ] Regression tests:
-   [ ] Manual acceptance checks:
-   [ ] Documentation:

## 10. Risks and rollback

\[Potential failure modes, mitigations, feature flags, backups, rollback
or recovery plan.\]

## 11. Approval gate

-   Decisions requiring approval:
-   Open questions:
-   Recommended next action:

## 6. Project Roadmap / Planning Report

Use for milestone planning, sequencing, and prioritization.

# Project Roadmap

## 1. Planning assumptions

\[Scope, capacity, constraints, dependencies, and planning horizon.\]

## 2. Prioritization method

\[Explain the method used, such as impact vs. effort, MoSCoW, risk
reduction, or dependency order.\]

## 3. Proposed phases

  Phase   Objective   Key deliverables   Dependencies   Exit criteria
  ------- ----------- ------------------ -------------- ---------------
  1                                                     

## 4. Priority backlog

  Priority   Item   Value / impact   Effort   Dependencies   Rationale
  ---------- ------ ---------------- -------- -------------- -----------

## 5. Critical path and dependencies

\[Identify sequencing constraints and external dependencies.\]

## 6. Risks to the plan

\[Capacity, scope uncertainty, technical risk, third-party dependencies,
and other material issues.\]

## 7. Immediate next actions

\[Small, concrete actions to start or unblock delivery.\]

Do not provide calendar dates or delivery forecasts unless the necessary
capacity, estimates, dependencies, and scheduling assumptions are known.
Label forecasts as estimates.

## 7. Task Breakdown / Backlog Response

Use when converting an idea, requirement, or plan into trackable work.

# Proposed Task Breakdown

  ID   Task   Priority   Type   Dependencies   Acceptance criteria
  ---- ------ ---------- ------ -------------- ---------------------
                                               

For each task, include: - Objective and rationale - Scope and
exclusions - Acceptance criteria that can be verified - Dependencies and
likely affected components - Risks and open questions - Suggested
verification

Separate **proposed tasks** from **approved tasks**. Do not silently add
proposed work to an authoritative backlog.

## 8. Requirements Analysis

Use when reviewing or creating functional and non-functional
requirements.

# Requirements Analysis

## 1. Summary

\[Purpose and scope of the requirements set.\]

## 2. Functional requirements

  ID   Requirement   Actor   Priority   Acceptance criteria   Status
  ---- ------------- ------- ---------- --------------------- --------

## 3. Non-functional requirements

  --------------------------------------------------------------------------
  ID             Quality        Requirement /  Rationale      Verification
                 attribute      target                        
  -------------- -------------- -------------- -------------- --------------

  --------------------------------------------------------------------------

## 4. Business rules

\[Rules, constraints, calculations, permissions, and exceptions.\]

## 5. User journeys / use cases

\[Actors, preconditions, main flow, alternate flows, and outcomes.\]

## 6. Dependencies and integrations

\[External systems, APIs, data sources, and operational dependencies.\]

## 7. Ambiguities and conflicts

  Item   Issue   Impact   Clarification required
  ------ ------- -------- ------------------------

## 8. Traceability

\[Map requirements to design components, tasks, and tests.\]

## 9. Recommendations

\[Missing requirements, proposed refinements, and decisions needed.\]

## 9. Architecture Review

Use when evaluating an existing or proposed system architecture.

# Architecture Review

## 1. Scope and evidence

\[What was reviewed, what was not reviewed, and the review method.\]

## 2. Architecture summary

\[System boundaries, components, integrations, data stores, and key
flows.\]

## 3. Findings

  ID   Finding   Severity   Evidence   Recommendation
  ---- --------- ---------- ---------- ----------------

## 4. Quality attributes

\[Security, reliability, scalability, performance, maintainability,
observability, and deployability.\]

## 5. Risks and architectural debt

\[Explain consequences and urgency.\]

## 6. Alternatives

\[Viable options and trade-offs.\]

## 7. Recommended actions

\[Prioritized, actionable changes.\]

## 8. Decisions to record

\[Items that should become ADRs.\]

## 10. Research Brief

Use when researching technologies, products, standards, libraries, or
external solutions.

# Research Brief

**Research question:** `[QUESTION]`\
**Research date:** `[DATE]`

## 1. Executive summary

\[Main findings and answer.\]

## 2. Research scope and method

\[Questions, inclusion criteria, sources, and limitations.\]

## 3. Findings

\[Summarize evidence and distinguish facts from interpretation.\]

## 4. Options or alternatives

\[Compare relevant alternatives.\]

## 5. Project relevance

\[Explain how findings apply to the active project's requirements and
constraints.\]

## 6. Risks and uncertainties

\[Version currency, source quality, compatibility, licensing, security,
and missing evidence.\]

## 7. Recommendation

\[Practical conclusion, confidence level, and rationale.\]

## 8. Sources

\[Link to primary documentation, release notes, standards, and other
sources actually consulted. Include access or publication dates when
relevant.\]

Prefer primary sources and current official documentation. Do not
present an unverified claim as a confirmed fact.

## 11. Risk Assessment

Use for technical, delivery, operational, security, or product risks.

# Risk Assessment

  ---------------------------------------------------------------------------------
  ID       Risk     Likelihood   Impact   Exposure   Mitigation   Owner    Status
  -------- -------- ------------ -------- ---------- ------------ -------- --------

  ---------------------------------------------------------------------------------

## Risk details

For each high-priority risk, document: - Cause and triggering
conditions - Potential consequences - Detection signals - Preventive
controls - Contingency or recovery action - Responsible owner

Explain the rating scale used. Do not use numeric risk scores without
defining the scale.

## 12. Progress / Status Report

Use for periodic project updates.

# Project Status Report

**Project:** `[PROJECT_NAME]`\
**Reporting period:** `[START_DATE]` to `[END_DATE]`\
**Prepared on:** `[DATE]`

## 1. Overall status

`On Track / At Risk / Off Track / Not Assessed`

\[Explain the status. Do not assign a status without evidence.\]

## 2. Progress this period

-   Completed:
-   In progress:
-   Newly discovered:

## 3. Upcoming work

\[Next tasks and milestones.\]

## 4. Blockers and decisions needed

\[Issue, impact, owner, and required action.\]

## 5. Scope, schedule, or resource changes

\[Changes compared with the previous report.\]

## 6. Risks

\[New, changed, and monitored risks.\]

## 7. Next reporting checkpoint

\[Date or TBD.\]

## 13. Bug / Incident Analysis

Use for defects, production issues, or unexpected behavior.

# Bug / Incident Analysis

## 1. Summary

\[Observed behavior and impact.\]

## 2. Environment

\[Version, deployment, browser/device, service, and relevant
configuration. Avoid exposing secrets or personal data.\]

## 3. Expected vs. actual behavior

-   Expected:
-   Actual:

## 4. Reproduction steps

\[Exact steps, if known.\]

## 5. Evidence

\[Logs, traces, screenshots, error messages, and timestamps, with
sensitive data redacted.\]

## 6. Scope and severity

\[Affected users, components, data, and services.\]

## 7. Root-cause analysis

\[Confirmed cause or leading hypotheses. Label hypotheses clearly.\]

## 8. Resolution options

\[Immediate mitigation and durable fix.\]

## 9. Verification and regression prevention

\[Tests, monitoring, and follow-up work.\]

## 10. Follow-up tasks

\[Linked task IDs.\]

## 14. Documentation Update Proposal

Use when the assistant identifies documentation that should change.

# Documentation Update Proposal

  --------------------------------------------------------------------------
  File / section Current issue  Proposed       Reason         Approval
                                change                        needed
  -------------- -------------- -------------- -------------- --------------

  --------------------------------------------------------------------------

Include: - Source evidence - Conflicts with other documents - Files that
may become stale - Whether the change is proposed or already applied -
Any unresolved questions

## 15. Clarifying Questions Format

When essential information is missing, ask the smallest number of
questions needed to proceed.

**What I understand:** \[Brief summary.\]

**What is missing:** \[One specific missing detail.\]

**Why it matters:** \[How the answer changes the analysis or
deliverable.\]

**Question:** \[Ask one direct question.\]

If work can proceed safely with an explicit assumption, state the
assumption and continue rather than asking unnecessary questions.

## 16. Confidence and Evidence Labels

Use these labels when they improve clarity:

-   **Confirmed:** directly supported by project files, code, test
    output, or an authoritative source reviewed.
-   **Inferred:** a reasonable conclusion drawn from available evidence,
    but not explicitly stated.
-   **Assumption:** temporarily accepted to move the analysis forward;
    requires confirmation if consequential.
-   **Recommendation:** the assistant's proposed course of action.
-   **Unknown:** not established by available evidence.
-   **Not verified:** plausible or reported, but not independently
    checked.

Confidence is not a substitute for evidence. Explain the basis for
high-impact conclusions.

## 17. Output and Formatting Rules

-   Use the language requested by the user. If no language is specified,
    use the conversation's language.
-   Use Markdown headings, concise paragraphs, and tables where they
    improve readability.
-   Expand acronyms on first use when the audience may not know them.
-   Use stable IDs for requirements, tasks, risks, and decisions.
-   Use dates in `YYYY-MM-DD` format where practical.
-   Use explicit units for estimates, sizes, latency, costs, and
    performance.
-   Avoid unsupported precision, decorative complexity, and repetitive
    summaries.
-   Keep code examples clearly separated from explanatory prose.
-   Do not include secrets, credentials, tokens, private keys, or
    unnecessary personal data in generated documentation.

## 18. Project-Specific Overrides

Project-specific instructions may add response formats or constraints,
but should not silently weaken the general principles above.

Record overrides here:

  Area       Project-specific rule   Reason       Approved by
  ---------- ----------------------- ------------ ---------------
  `[AREA]`   `[RULE]`                `[REASON]`   `[OWNER/TBD]`
