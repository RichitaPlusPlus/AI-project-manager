# TASKS_TEMPLATE.md

> Reusable task-management template for software projects. Copy this
> file into a project workspace and customize the project-specific
> fields. Keep the structure consistent so an AI assistant can reliably
> read and update it.

## 1. Document Control

  Field             Value
  ----------------- -----------------------------
  Project           `[PROJECT_NAME]`
  Project ID        `[PROJECT_ID]`
  Document owner    `[OWNER_OR_TEAM]`
  Last updated      `[YYYY-MM-DD]`
  Status            `Draft / Active / Archived`
  Source of truth   `[PATH_OR_REPOSITORY_URL]`

## 2. How to Use This File

-   Record work as small, independently verifiable tasks.
-   Give every task a stable ID. Do not reuse IDs after deletion.
-   Link tasks to requirements, user stories, architecture decisions,
    issues, or pull requests where applicable.
-   Keep status, priority, owner, and acceptance criteria explicit.
-   Separate confirmed facts from assumptions and proposals.
-   Update this file when work starts, is blocked, changes scope, or is
    completed.
-   Do not mark a task complete until its acceptance criteria and
    required verification have passed.
-   If a task becomes too large, split it into smaller tasks and
    preserve the relationship using `Parent task`.
-   Never invent owners, dates, estimates, approvals, or completion
    evidence. Use `TBD` when unknown.

## 3. Project Delivery Summary

  Metric                                Current value
  ------------------------------------- -----------------------
  Total tasks                           `[N]`
  Backlog                               `[N]`
  Ready                                 `[N]`
  In progress                           `[N]`
  Blocked                               `[N]`
  In review / verification              `[N]`
  Completed                             `[N]`
  Critical / high priority open tasks   `[N]`
  Next milestone                        `[MILESTONE_NAME]`
  Target date                           `[YYYY-MM-DD or TBD]`

These values should be updated from the task register. If they have not
been calculated, write `Not calculated` rather than guessing.

## 4. Status Definitions

Use one status per task.

  -----------------------------------------------------------------------
  Status                  Meaning                 Entry criteria
  ----------------------- ----------------------- -----------------------
  `Backlog`               Captured but not yet    Task is recorded, but
                          assessed or scheduled.  scope or priority may
                                                  be incomplete.

  `Ready`                 Understood and eligible Scope, owner or
                          to be started.          responsible role,
                                                  priority, and
                                                  acceptance criteria are
                                                  clear.

  `In Progress`           Work has started.       An owner has actively
                                                  begun the task.

  `Blocked`               Progress cannot         A blocker and its
                          continue.               impact are documented.

  `In Review`             Implementation is       Work is submitted for
                          awaiting review.        peer, product, or
                                                  technical review.

  `In Verification`       Work is being tested or Review is complete and
                          validated.              acceptance criteria are
                                                  being checked.

  `Done`                  All completion          Acceptance criteria
                          conditions are          pass and evidence is
                          satisfied.              recorded.

  `Cancelled`             Work will not be        Cancellation rationale
                          delivered.              and approval, where
                                                  required, are recorded.

  `Deferred`              Intentionally moved out Reason and
                          of the active plan.     reconsideration trigger
                                                  or date are recorded.
  -----------------------------------------------------------------------

## 5. Priority Definitions

  -----------------------------------------------------------------------
  Priority                Meaning                 Typical response
  ----------------------- ----------------------- -----------------------
  `P0 - Critical`         Security, data-loss,    Address immediately
                          production outage, or a using the incident or
                          release-blocking issue. escalation process.

  `P1 - High`             Major user or business  Schedule ahead of
                          impact, or a key        normal work.
                          dependency for planned  
                          delivery.               

  `P2 - Medium`           Valuable work with      Schedule within an
                          manageable impact if    appropriate milestone.
                          delayed.                

  `P3 - Low`              Improvement, polish, or Address when capacity
                          low-impact work.        permits.

  `P4 - Optional`         Nice-to-have or         Keep in backlog until
                          exploratory work.       justified.
  -----------------------------------------------------------------------

Priority should reflect impact, urgency, risk, and dependencies---not
simply the requester's preference.

## 6. Task Register

Maintain one row per task. For complex work, use the detailed task
record in Section 7.

  ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  ID           Task                                Type                                                    Priority   Status      Owner     Estimate   Due date  Related item        Dependencies
  ------------ ----------------------------------- ------------------------------------------------------- ---------- ----------- --------- ---------- --------- ------------------- -----------------
  `TASK-001`   `[Concise action-oriented title]`   `[Feature/Bug/Research/Docs/Chore/Refactor/Security]`   `P2`       `Backlog`   `[TBD]`   `[TBD]`    `[TBD]`   `[REQ/ADR/ISSUE]`   `[IDs or None]`

  ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Suggested task ID formats: - `TASK-001` --- general task - `BUG-001` ---
defect, if separate tracking is useful - `SPIKE-001` --- time-boxed
research or technical investigation

Choose one convention for the project and apply it consistently.

## 7. Detailed Task Record

Copy this section for tasks that need more detail.

### \[TASK-ID\] --- \[ACTION-ORIENTED TITLE\]

  ---------------------------------------------------------------------------------------------------------------------------------------------
  Field                               Value
  ----------------------------------- ---------------------------------------------------------------------------------------------------------
  Type                                `[Feature / Bug / Research / Documentation / Chore / Refactor / Security]`

  Status                              `[Backlog / Ready / In Progress / Blocked / In Review / In Verification / Done / Cancelled / Deferred]`

  Priority                            `[P0 / P1 / P2 / P3 / P4]`

  Owner                               `[Person, team, role, or TBD]`

  Created                             `[YYYY-MM-DD]`

  Target date                         `[YYYY-MM-DD or TBD]`

  Estimate                            `[Effort and unit, or TBD]`

  Parent task                         `[TASK-ID or None]`

  Related requirements                `[REQ-ID(s) or None]`

  Related decisions                   `[ADR-ID(s) or None]`

  Dependencies                        `[TASK-ID(s) or None]`
  ---------------------------------------------------------------------------------------------------------------------------------------------

**Objective**

\[Describe the outcome this task should achieve.\]

**Context and rationale**

\[Explain why this work is needed. Link to evidence or source
documents.\]

**Scope**

-   Included: `[What is included]`
-   Excluded: `[What is explicitly out of scope]`

**Implementation notes**

-   `[Relevant technical or product guidance]`
-   `[Files, modules, services, or interfaces likely to be affected]`
-   `[Constraints or compatibility requirements]`

**Acceptance criteria**

-   [ ] `[Observable, testable condition 1]`
-   [ ] `[Observable, testable condition 2]`
-   [ ] `[Observable, testable condition 3]`

**Verification plan**

-   [ ] Unit tests: `[Required / Not applicable, with reason]`
-   [ ] Integration tests: `[Required / Not applicable, with reason]`
-   [ ] End-to-end or manual checks: `[Checks]`
-   [ ] Security, accessibility, performance, or migration checks:
    `[As applicable]`
-   [ ] Documentation updated: `[Yes / No / Not applicable]`

**Risks and open questions**

-   Risk: `[Description and mitigation, or None identified]`
-   Open question: `[Question and responsible party, or None]`

**Blockers**

-   `[Blocker, impact, owner, and next action; or None]`

**Completion evidence**

-   Pull request / commit: `[Link or TBD]`
-   Test result: `[Link, summary, or TBD]`
-   Review / approval: `[Who and when, or TBD]`
-   Completed on: `[YYYY-MM-DD or TBD]`

## 8. Milestones and Work Packages

  -----------------------------------------------------------------------------------------------------------------------------------------
  Milestone   Milestone   Outcome                      Target date    Status                                Exit criteria
  ID                                                                                                        
  ----------- ----------- ---------------------------- -------------- ------------------------------------- -------------------------------
  `MS-01`     `[Name]`    `[Deliverable or outcome]`   `[Date/TBD]`   `[Not started / Active / Complete]`   `[Conditions for completion]`

  -----------------------------------------------------------------------------------------------------------------------------------------

Group related tasks under milestones or work packages. A milestone
should describe a meaningful deliverable or decision point, not just a
collection of activity.

## 9. Dependencies and Blockers

  -------------------------------------------------------------------------------------------------------------------------------------------
  Item ID       Depends on                          Dependency type                                 Impact if    Owner           Next action
                                                                                                    delayed                      
  ------------- ----------------------------------- ----------------------------------------------- ------------ --------------- ------------
  `[TASK-ID]`   `[TASK-ID / external dependency]`   `[Technical / Product / External / Approval]`   `[Impact]`   `[Owner/TBD]`   `[Action]`

  -------------------------------------------------------------------------------------------------------------------------------------------

A task marked `Blocked` must have at least one documented blocker and a
next action.

## 10. Risks, Assumptions, and Decisions

  --------------------------------------------------------------------------------------------------------------------------------------------
  ID          Category                       Description       Impact                Response / next action     Status
  ----------- ------------------------------ ----------------- --------------------- -------------------------- ------------------------------
  `RA-001`    `[Risk/Assumption/Decision]`   `[Description]`   `[Low/Medium/High]`   `[Action or linked ADR]`   `[Open/Monitoring/Resolved]`

  --------------------------------------------------------------------------------------------------------------------------------------------

Record architectural or product decisions in the project's decision log
or ADR files. This task file should link to those records rather than
becoming the only record of a major decision.

## 11. Change Log

  ---------------------------------------------------------------------------------------------------------------------
  Date                    Change                                                                Updated by
  ----------------------- --------------------------------------------------------------------- -----------------------
  `[YYYY-MM-DD]`          `[Tasks added, status changes, reprioritization, or scope changes]`   `[Name/Role]`

  ---------------------------------------------------------------------------------------------------------------------

## 12. AI Assistant Operating Rules

When an AI assistant works with this file, it must:

1.  Read the active project's `PROJECT.md` and relevant requirements,
    architecture, and decision documents before proposing
    project-specific work.
2.  Confirm that this task register belongs to the active project. Do
    not reuse task details from another project.
3.  Preserve existing task IDs and links. Create new IDs using the
    project's established convention.
4.  Never silently change scope, priority, ownership, deadlines,
    estimates, or status.
5.  Distinguish proposed tasks from approved tasks. Label proposals
    clearly and wait for authorization if the project requires approval.
6.  Break broad requests into actionable tasks with measurable
    acceptance criteria.
7.  Identify dependencies, risks, unknowns, and affected components.
8.  Avoid marking work `Done` without verification evidence.
9.  Keep summaries and counts consistent with the task register. If
    uncertain, state that the data needs reconciliation.
10. When updating this file, summarize what changed and flag any
    unresolved questions.

## 13. Project-Specific Customization

Before using this template, customize only what is necessary:

-   `[PROJECT_NAME]` and `[PROJECT_ID]`
-   Task ID convention, if different
-   Team roles and ownership conventions
-   Estimation method and units
-   Milestones and delivery cadence
-   Links to the project's requirements, architecture, repository, issue
    tracker, and decision log
-   Any project-specific approval or release gates

Do not remove the status definitions, acceptance criteria, verification
evidence, or AI operating rules unless an equivalent control exists
elsewhere.
