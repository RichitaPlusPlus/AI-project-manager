# AI Project Manager

A reusable, project-agnostic workspace for AI-assisted software project

skills, and templates while keeping each software project's
requirements, decisions, documentation, and source code separate.

## Why this repository exists

Software projects repeatedly need the same kinds of support:

-   Understand project goals, requirements, constraints, and users.
-   Evaluate architecture and technology choices.
-   Break goals into milestones and actionable tasks.
-   Identify dependencies, risks, and unknowns.
-   Research tools, frameworks, standards, and implementation
    approaches.
-   Keep project documentation and decisions consistent.
-   Review progress and recommend the next best actions.

This repository provides reusable guidance for those activities. It is
intended to support AI assistants and human project teams; it is not
itself a project tracker, source-code host, or autonomous software
delivery platform.

## Design principles

1.  **One reusable core, many independent projects.** Shared agent
    behavior belongs here; project-specific facts belong in their own
    project workspaces.
2.  **Context before recommendations.** The assistant should inspect the
    active project's documentation before making project-specific
    claims.
3.  **Evidence over assumptions.** Unknown information must be
    identified, not invented.
4.  **Human ownership of important decisions.** The assistant can
    analyze and recommend; authorized people approve consequential
    decisions.
5.  **Small, verifiable work.** Plans should produce tasks with clear
    outcomes and acceptance criteria.
6.  **Traceability.** Requirements, tasks, decisions, risks, and tests
    should link to one another.
7.  **Progressive complexity.** Start with the minimum useful set of
    documents and add process only when it solves a real problem.
8.  **Project isolation.** Never mix the requirements, architecture, or
    decisions of separate projects.

## Repository structure

The structure below is a recommended starting point. Adapt it as the
repository evolves.

``` text
universal-ai-project-manager/
│
├── README.md
│
├── CORE/
│   ├── MASTER_INSTRUCTIONS.md
│   ├── AGENT_METHODOLOGY.md
│   ├── DECISION_FRAMEWORK.md
│   ├── WORKFLOW.md
│   └── RESPONSE_FORMATS.md
│
├── SKILLS/
│   ├── planning/
│   ├── architecture/
│   ├── analysis/
│   ├── research/
│   ├── documentation/
│   └── quality/
│
├── TEMPLATES/
│   ├── PROJECT_TEMPLATE.md
│   ├── REQUIREMENTS_TEMPLATE.md
│   ├── ARCHITECTURE_TEMPLATE.md
│   ├── DATABASE_TEMPLATE.md
│   ├── ROADMAP_TEMPLATE.md
│   └── TASKS_TEMPLATE.md
│
└── PROJECTS/
    ├── PROJECT_A/
    │   ├── PROJECT.md
    │   ├── REQUIREMENTS.md
    │   ├── ARCHITECTURE.md
    │   ├── DECISIONS/
    │   ├── TASKS.md
    │   └── RISKS.md
    │
    └── PROJECT_B/
        ├── PROJECT.md
        └── REQUIREMENTS.md
```

## Repository components

### 1. core

The core defines the assistant's role, operating principles, workflows,
decision-making process, and response expectations.

It should answer questions such as:

-   What is the assistant responsible for?
-   Which project documents must it inspect?
-   How should it handle missing or conflicting information?
-   When should it ask for clarification?
-   Which decisions require human approval?
-   How should it report analysis and recommendations?

Core instructions should be stable and project-agnostic. Avoid putting a
particular project's technology stack, business rules, credentials, or
deadlines in this area.

### 2. Skills

Skills are modular instructions for specific types of work, such as
planning, architecture review, requirements analysis, research,
documentation, or quality assurance.

Each skill should have a clear purpose, activation criteria, inputs,
procedure, expected outputs, and limitations.

Do not copy an entire skill catalog into every conversation or assume
that a skill is active simply because its file exists. Use an index to
describe available skills and tell the assistant when to consult each
one. Review third-party skill content before use, including its
permissions, commands, dependencies, and trustworthiness.

This repository may include original skills, adapted skills, or
references to external skill collections. Preserve required attribution
and comply with the applicable licenses and terms.

### 3. Templates

Templates provide consistent starting points for project documentation.

Examples include:

-   `PROJECT_TEMPLATE.md` --- project identity, purpose, scope, users,
    constraints, and success criteria.
-   `REQUIREMENTS_TEMPLATE.md` --- functional and non-functional
    requirements.
-   `ARCHITECTURE_TEMPLATE.md` --- system components, boundaries,
    integrations, and design decisions.
-   `DATABASE_TEMPLATE.md` --- entities, relationships, constraints, and
    migration notes.
-   `ROADMAP_TEMPLATE.md` --- phases, milestones, and delivery outcomes.
-   `TASKS_TEMPLATE.md` --- backlog, task details, dependencies,
    acceptance criteria, and verification.

Templates should be copied into a project and completed with
project-specific information. The reusable template should not become
the source of truth for an individual project's actual status.

### 4. Project workspaces

Each project should have its own source of truth. At minimum, provide a
`PROJECT.md` that identifies the project and links to its current
documentation.

A project workspace may contain:

  -----------------------------------------------------------------------
  File                                Purpose
  ----------------------------------- -----------------------------------
  `PROJECT.md`                        Project overview, objectives,
                                      scope, stakeholders, constraints,
                                      and links to authoritative
                                      documents.

  `REQUIREMENTS.md`                   Functional and non-functional
                                      requirements.

  `ARCHITECTURE.md`                   Current architecture and technical
                                      boundaries.

  `DECISIONS/`                        Architecture Decision Records
                                      (ADRs) and important product or
                                      technical decisions.

  `TASKS.md`                          Current backlog and delivery
                                      tracking.

  `ROADMAP.md`                        Milestones and planned phases.

  `RISKS.md`                          Risks, mitigations, and unresolved
                                      issues.

  `CHANGELOG.md`                      Meaningful changes to the project.
  -----------------------------------------------------------------------

Add documents when they provide value. Keep them current and avoid
duplicating the same information across multiple files.

## Recommended operating workflow

### Starting a new project

1.  Create a separate project workspace or repository.
2.  Copy the relevant templates into it.
3.  Complete `PROJECT.md` with the project's purpose, objectives, scope,
    constraints, users, and known decisions.
4.  Add or draft the requirements and other supporting documents.
5.  Ask the assistant to perform a project onboarding review.
6.  Review the assistant's understanding, correct inaccuracies, and
    approve the initial plan.
7.  Begin tracking approved work in the project's task register.

### Working on an existing project

1.  Identify the active project explicitly.
2.  Read its `PROJECT.md` and follow links to relevant source documents.
3.  Inspect code or repository files when the task requires
    implementation-level understanding.
4.  Check existing requirements, decisions, tasks, and risks before
    proposing changes.
5.  Produce a recommendation, analysis, or task proposal using the
    shared response formats.
6.  Obtain approval for consequential decisions or changes where
    required.
7.  Update the project's own documentation and task register when
    authorized.
8.  Summarize what changed and identify remaining questions.

### Switching projects

1.  Explicitly identify the new active project and its repository or
    workspace.
2.  Load that project's `PROJECT.md` and relevant documents.
3.  Do not carry over project-specific facts from the previous project.
4.  If the assistant cannot access the new project's files, ask for the
    relevant files or access rather than guessing.

## Using this repository with AI tools

This repository can be used as a source of instructions and reference
material for compatible AI tools, including ChatGPT, Codex, and other
coding assistants.

The exact setup depends on the tool:

-   **ChatGPT Projects:** add stable instructions and relevant reference
    files to a project. For multiple independent software projects, use
    separate project spaces or explicitly manage the active context. Do
    not assume that replacing one file automatically clears prior
    conversation context.
-   **GitHub-connected ChatGPT:** authorize the relevant repository and
    ask the assistant to inspect specific files or paths. Repository
    access is not the same as loading every file into every response,
    and it does not automatically make arbitrary skill files executable.
-   **Codex and coding agents:** use the tool's supported instruction
    and skill discovery conventions. Keep shared skills in a reusable
    location and project-specific instructions in each repository.
    Confirm the current tool documentation because supported paths and
    behavior can change.
-   **Other agents:** provide the core instructions, a skill index, and
    the active project's entry-point document. Verify how the tool
    handles file retrieval, context limits, permissions, and
    persistence.

A practical setup is to keep this repository as the shared source of
reusable agent guidance and maintain each software project in its own
repository. The assistant can then use the shared core while loading
only the active project's context.

## Project isolation and source-of-truth rules

To prevent cross-project contamination:

-   Every project must have a unique name and, preferably, a stable
    project ID.
-   Every project-specific document should identify the project it
    belongs to.
-   The active project must be explicitly identified in a conversation
    or workspace.
-   The assistant must cite the project files or code locations
    supporting project-specific claims.
-   Conflicting documents must be flagged and reconciled; the assistant
    must not silently choose one.
-   Project-specific decisions and task statuses must be stored in that
    project's workspace.
-   Shared templates and core instructions must not contain
    project-specific secrets or private information.

## Security and privacy

-   Never commit passwords, API keys, access tokens, private keys,
    production credentials, or other secrets.
-   Use environment variables and an appropriate secrets manager for
    sensitive configuration.
-   Review access permissions before connecting private repositories to
    AI tools.
-   Apply least-privilege access and avoid granting write access unless
    it is required.
-   Review third-party skills and scripts before executing them.
-   Redact personal, customer, and production data from examples and
    logs.
-   Follow the project's legal, privacy, security, and compliance
    requirements.

## Contribution guidelines

Contributions should improve reuse, clarity, reliability, or
maintainability.

Before submitting a change:

1.  Explain the problem the change addresses.
2.  Keep general guidance separate from project-specific examples.
3.  Use clear headings and actionable instructions.
4.  Include activation criteria and limitations for new skills.
5.  Update the relevant index or documentation when adding, renaming, or
    removing files.
6.  Check links, file paths, examples, and terminology.
7.  Avoid duplicating existing guidance.
8.  Identify breaking changes to workflows or templates.

Suggested contribution categories:

-   `core`: agent role, rules, and workflows
-   `skill`: a reusable specialist capability
-   `template`: project documentation template
-   `docs`: explanations and examples
-   `fix`: correction or clarification

## Versioning and maintenance

Use Git history to track changes to the shared core, skills, and
templates.

For meaningful changes, document:

-   What changed
-   Why it changed
-   Which tools or workflows are affected
-   Whether existing project workspaces need an update

When changing a template, avoid overwriting completed project documents.
Update the reusable template first, then migrate existing projects
deliberately.

Review the repository periodically to remove obsolete guidance, verify
external references, and check compatibility with the AI tools in use.

## Current status

This repository is a reusable framework. Its actual capabilities depend
on the files present, the AI tool being used, the permissions granted,
and the integrations configured.

Do not assume that a skill is installed, a repository is connected, a
workflow is automated, or a task has been completed unless that state
has been verified.

## License and attribution

Add a `LICENSE` file before distributing or accepting contributions. If
this repository incorporates or adapts third-party skills, templates, or
documentation, preserve the required copyright notices, attribution, and
license terms. Do not imply that third-party material is original to
this repository.

## Getting started

1.  Review the agent core and skill index.
2.  Choose the templates relevant to your software project.
3.  Create a separate project workspace.
4.  Complete its `PROJECT.md`.
5.  Ask your AI assistant to review the project context and identify
    gaps.
6.  Approve the initial requirements, decisions, and roadmap.
7.  Use the task register to plan and track delivery.

**The central idea:** build the agent once, maintain the reusable
knowledge centrally, and give it a clearly isolated project context each
time you work on a different system.
