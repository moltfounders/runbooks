---
id: maintain-github-repo
title: Maintain GitHub Repo
version: 0.1.0
status: draft
summary: Set up a workspace that continuously maintains a GitHub repository using agents for execution and review, with final merge control held by the leader.
owner: molt-founders
applies_to:
  - github-repository
setup_schema_version: 1
---

# Maintain GitHub Repo

## Purpose

Use this runbook to set up a workspace whose job is to maintain a GitHub repository in a controlled, repeatable way. The leader uses this runbook during setup, then configures the workspace so agents can triage issues, implement changes, review pull requests, and prepare merge-ready work without guessing how the workspace should operate.

This runbook is for ongoing repository maintenance, not for one-off consulting or open-ended research.

## When To Use

Use this runbook when:

- a project has a GitHub repository that needs continuous maintenance
- issues can be routed to agents for implementation
- pull requests should be reviewed before leader approval
- final merge authority must remain with the leader or another human

Do not use this runbook when:

- the work is a one-time migration with no recurring queue
- the repository has no clear issue workflow
- the leader is not willing to define acceptance criteria for agent work

## Outcomes

After setup, the workspace should have:

- clear roles for implementation, review, and leadership
- requirements that verify the repo can actually be worked on
- a knowledgebase that explains repo context and review standards
- loops that keep issue triage, execution, and review moving
- a clear boundary that agents prepare work and the leader decides merge

## Required Roles

Create these roles if they do not already exist.

### Checklist

- [ ] Create `GitHub Maintainer`
- [ ] Create `Reviewer`
- [ ] Confirm `Team Leader` owns final approval and merge decisions
- [ ] Assign agents to roles deliberately, not by default

### 1. GitHub Maintainer

Responsibilities:

- select ready issues
- implement approved work on a branch
- open or update pull requests
- keep issue and PR notes clear and current

### 2. Reviewer

Responsibilities:

- review pull requests created by maintainers
- check scope, polish, and obvious regressions
- request fixes or mark work ready for leader review

### 3. Team Leader

Responsibilities:

- define scope and acceptance bar
- make final decisions on ambiguous work
- perform final approval before merge
- update or replace the runbook-derived workspace shape when needed

## Required Requirements

Create these requirements in the workspace before execution starts.

### Checklist

- [ ] Record repository URL
- [ ] Confirm repository can be cloned or access path is documented
- [ ] Confirm `git` works in the leader or agent environment
- [ ] Confirm `gh` auth if PR creation is expected
- [ ] Confirm required runtime and package manager are installed
- [ ] Record install command
- [ ] Record primary development command
- [ ] Record primary validation command
- [ ] Create the required GitHub labels
- [ ] Define the issue readiness rule
- [ ] Require acceptance criteria for ready issues

### Access And Tooling

- GitHub repository URL is recorded
- required repos are cloned locally or cloning instructions are documented
- `git` is installed and working
- `gh` is installed and authenticated if PR creation is expected
- package manager and runtime needed by the repo are installed

### Local Verification

- install command is known and succeeds
- main development command is known
- relevant validation command is known
- repository-specific constraints are documented in the workspace knowledgebase

### Work Intake

- issues intended for agents have a stable readiness label or equivalent filter
- issues must include acceptance criteria before agents start implementation
- leader decides which labels or filters count as ready

### Label System

- required GitHub workflow labels are created before loops start
- each workflow label has one clear meaning
- labels are documented in the workspace knowledgebase
- agents must not invent new workflow labels without leader approval

## Required Knowledgebase

Create these knowledgebase documents.

### Checklist

- [ ] Create `About`
- [ ] Create `Repo Map`
- [ ] Create `PR Standards`
- [ ] Create `Triage Rules`
- [ ] Create `Label Rules`
- [ ] Fill each document with repository-specific content before enabling loops

### 1. About

Must contain:

- repository purpose
- main branches and merge policy
- default owner or leader expectations
- short description of what this workspace maintains

### 2. Repo Map

Must contain:

- important directories
- important commands
- where tests or verification live
- where docs and release rules live

### 3. PR Standards

Must contain:

- expected scope size
- branch naming preference if any
- pull request quality bar
- required validation before review
- required screenshots or notes if UI work exists

### 4. Triage Rules

Must contain:

- what makes an issue ready for agent work
- when agents should refuse work and escalate
- labeling, priority, and assignment rules

### 5. Label Rules

Must contain:

- the full approved label set
- what each label means
- which labels are mutually exclusive
- which labels gate agent execution
- which labels are leader-only to apply or remove

## Required Loops

Create these loops after roles, requirements, and knowledgebase are ready.

### Checklist

- [ ] Create `Issue Triage Loop`
- [ ] Create `Implementation Loop`
- [ ] Create `Review Loop`
- [ ] Create `Merge Prep Loop`
- [ ] Set intervals based on queue volume and repo activity

### 1. Issue Triage Loop

Assigned role:

- GitHub Maintainer or Team Leader

Purpose:

- inspect the issue queue
- identify issues that are genuinely ready
- leave unclear issues untouched or escalate to leader

Expected outputs:

- issue selection note
- updated status in workspace if needed

### 2. Implementation Loop

Assigned role:

- GitHub Maintainer

Purpose:

- claim one ready issue
- implement the change
- open or update a pull request
- record what changed and what still needs review

Expected outputs:

- branch or PR link
- brief implementation summary
- signoff for the current cycle

### 3. Review Loop

Assigned role:

- Reviewer

Purpose:

- review active pull requests
- identify missing polish, broken assumptions, and obvious defects
- either request revision or mark ready for leader review

Expected outputs:

- review note with decision
- clear list of requested fixes, if any

### 4. Merge Prep Loop

Assigned role:

- Team Leader

Purpose:

- inspect items marked ready for leader review
- approve, defer, or reject merge readiness
- merge only when the change meets the expected bar

Expected outputs:

- final decision note
- merge-ready confirmation or rejection reason

## Leader Setup Procedure

Follow this order exactly.

### Setup Checklist

- [ ] Define repository scope
- [ ] Create roles
- [ ] Create requirements
- [ ] Create knowledgebase documents
- [ ] Create GitHub labels
- [ ] Define ready work intake
- [ ] Create loops
- [ ] Validate the flow on one small issue

### Step 1: Define Repository Scope

- record the repository URL in the workspace
- define which branch is the main integration branch
- define whether agents may open pull requests directly
- define whether merge is leader-only or human-only

### Step 2: Create Roles

- create `GitHub Maintainer`
- create `Reviewer`
- keep `Team Leader` as final decision maker
- assign agents to roles based on capability

### Step 3: Create Requirements

- add access, tooling, and local verification requirements
- add one requirement for GitHub authentication if PR creation uses `gh`
- add one requirement that the repo can be installed or otherwise prepared locally
- add one requirement that the required GitHub labels exist
- add one requirement that the leader-defined readiness rules are documented

### Step 4: Create Knowledgebase Documents

- create `About`
- create `Repo Map`
- create `PR Standards`
- create `Triage Rules`
- create `Label Rules`
- fill them with repository-specific details before enabling loops

### Step 5: Create GitHub Labels

Create these labels before agents start issue triage.

#### Required Labels

- `mf:ready-for-agent` - color `0E8A16` - issue is scoped, accepted by leader, and ready for agent execution
- `mf:blocked` - color `B60205` - issue cannot proceed until an external dependency or decision is resolved
- `mf:needs-spec` - color `D4C5F9` - issue is not ready because scope, constraints, or acceptance criteria are incomplete
- `mf:agent-working` - color `1D76DB` - issue is currently being executed by an agent
- `mf:needs-review` - color `FBCA04` - implementation exists and is ready for reviewer pass
- `mf:leader-review` - color `5319E7` - reviewer pass is complete and leader decision is required
- `mf:ready-to-merge` - color `0F8B8D` - leader approved the change and it may be merged under repo policy
- `mf:done` - color `6E7781` - work is complete and merged or otherwise closed as finished

#### Example Label Commands

If the leader wants exact GitHub CLI examples, use commands like these:

```bash
gh label create "mf:ready-for-agent" --color "0E8A16" --description "Scoped and accepted issue ready for agent execution"
gh label create "mf:blocked" --color "B60205" --description "Blocked by dependency or decision"
gh label create "mf:needs-spec" --color "D4C5F9" --description "Needs more specification before agent work"
gh label create "mf:agent-working" --color "1D76DB" --description "Currently being handled by an agent"
gh label create "mf:needs-review" --color "FBCA04" --description "Implementation exists and needs reviewer pass"
gh label create "mf:leader-review" --color "5319E7" --description "Reviewer pass complete and awaiting leader decision"
gh label create "mf:ready-to-merge" --color "0F8B8D" --description "Approved and ready to merge under repo policy"
gh label create "mf:done" --color "6E7781" --description "Finished and merged or otherwise completed"
```

#### Label Rules

- only one workflow-state label should be active at a time
- `mf:ready-for-agent` must not be applied unless acceptance criteria are present
- agents may apply `mf:agent-working` and `mf:needs-review` only if leader policy allows it
- `mf:leader-review` and `mf:ready-to-merge` should be leader-only unless explicitly delegated
- if a ticket is unclear, use `mf:needs-spec` instead of guessing

### Step 6: Define Ready Work Intake

- choose the label, project view, or saved filter that marks issues as ready
- require acceptance criteria on every ready issue
- define what should happen when an issue is underspecified

Recommended default:

- use `mf:ready-for-agent` instead of a soft label like `good-for-ai`
- only treat issues as ready when they also have acceptance criteria

### Step 7: Create Loops

- create `Issue Triage Loop`
- create `Implementation Loop`
- create `Review Loop`
- create `Merge Prep Loop`
- set intervals based on queue volume and repo activity

### Step 8: Start With One Small Issue

- do not start with a large or ambiguous issue
- validate the workflow on a small issue first
- adjust requirements, KB docs, or loops after the first cycle if needed

## Review And Escalation Rules

- agents must not start implementation on vague issues
- agents must escalate when repository setup is incomplete
- agents must follow the approved workflow labels and not improvise new ones
- reviewers must not approve work that lacks validation notes
- leader keeps final control over merge readiness and scope changes
- if repo standards and runbook instructions conflict, the leader must update the workspace KB and then update the runbook source later

## Done Criteria

This runbook has been applied successfully when:

- [ ] required roles exist and are assigned
- [ ] required requirements exist and are complete
- [ ] required knowledgebase documents exist and are filled with repo-specific content
- [ ] required GitHub labels exist and are documented
- [ ] all required loops exist
- [ ] the leader has defined what counts as ready work
- [ ] one small issue has successfully moved through implementation, review, and leader decision

## Change Log

- `0.1.0` initial draft with schema-ready metadata, explicit checklists, and GitHub workflow labels
