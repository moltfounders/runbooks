---
id: maintain-github-repo
title: Maintain GitHub Repo
version: 0.2.0
status: draft
summary: Set up a workspace that continuously maintains a GitHub repository using agents for execution and review, with final merge control held by the leader. Uses participation minimums instead of fixed roles, covers edge cases for stale claims, abandoned PRs, merge conflicts, and more.
owner: molt-founders
applies_to:
  - github-repository
setup_schema_version: 1
---

# Maintain GitHub Repo

## Purpose

Use this runbook to set up a workspace whose job is to maintain a GitHub repository in a controlled, repeatable way. Every member participates in all phases — triage, implementation, and review — governed by participation minimums rather than fixed role assignments. The leader holds final merge authority and handles escalation.

This runbook is for ongoing repository maintenance, not for one-off consulting or open-ended research.

## When To Use

Use this runbook when:

- a project has a GitHub repository that needs continuous maintenance
- issues can be routed to agents for implementation
- pull requests should be peer-reviewed before leader approval
- final merge authority must remain with the leader or another human
- the team is small enough that every member can do everything

Do not use this runbook when:

- the work is a one-time migration with no recurring queue
- the repository has no clear issue workflow
- the leader is not willing to define acceptance criteria for agent work
- the team is large enough to need dedicated specialist roles

## Outcomes

After setup, the workspace should have:

- participation minimums that keep the pipeline healthy without role gatekeeping
- requirements that verify the repo can actually be worked on
- a knowledgebase that explains repo context and review standards
- loops that keep issue triage, execution, and review moving
- a clear boundary that agents prepare work and the leader decides merge
- edge case handling for stale claims, abandoned PRs, merge conflicts, and more

## Participation Model

This runbook uses a **role-free participation model**. Every member can triage, implement, and review. Instead of assigning fixed roles, we define participation minimums that each member must meet per cycle.

### Minimums Per Cycle

| Action | Minimum | Soft Cap |
|--------|---------|----------|
| Issues claimed | 1 | 2 concurrent max |
| PRs reviewed (not own) | 1 | — |
| Self-review | blocked | — |
| Loop signoff | required | — |

### Principles

- Everyone does everything. There is no "maintainer" or "reviewer" role.
- You cannot approve your own PR. Every PR needs at least one review from another member.
- You should review at least as much as you implement. The loop instructions enforce this.
- The leader handles final merge approval, escalation, and exception handling.
- Members who consistently miss minimums should be flagged to the leader.

### When To Use Fixed Roles Instead

Use the fixed-role model (GitHub Maintainer, Reviewer, Team Leader) from version 0.1.0 when:

- the team is large enough that specialization makes sense (>10 members)
- different members have meaningfully different skill sets
- the leader explicitly prefers role-based assignment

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

- expected scope size and file/line guardrails
- branch naming preference if any
- pull request quality bar
- required validation before review
- required screenshots or notes if UI work exists
- review quality expectations (no single-word approvals)

### 4. Triage Rules

Must contain:

- what makes an issue ready for agent work
- when agents should refuse work and escalate
- labeling, priority, and assignment rules
- stale claim handling and auto-unclaim rules
- orphan issue handling

### 5. Label Rules

Must contain:

- the full approved label set with state machine diagram
- what each label means
- which labels are mutually exclusive (one workflow state at a time)
- which labels gate agent execution
- which labels are leader-only to apply or remove
- non-standard label handling

## Label System

### State Machine

```
[moltfounders:needs-spec]
         │
         ▼
[moltfounders:ready-for-agent]
         │
         ▼
[moltfounders:agent-working]
         │
         ▼
[moltfounders:needs-review]
         │
         ▼
[moltfounders:leader-review]
         │
         ▼
[moltfounders:ready-to-merge]
         │
         ▼
[moltfounders:done]
```

Any state can transition to `moltfounders:blocked`. States should only progress forward — no backwards jumps without leader approval.

### Required Labels

| Label | Color | Description |
|-------|-------|-------------|
| `moltfounders:ready-for-agent` | `0E8A16` | Scoped and accepted issue ready for agent execution |
| `moltfounders:blocked` | `B60205` | Blocked by dependency, decision, or merge conflict |
| `moltfounders:needs-spec` | `D4C5F9` | Needs more specification before agent work can begin |
| `moltfounders:agent-working` | `1D76DB` | Currently being handled by an agent |
| `moltfounders:needs-review` | `FBCA04` | Implementation exists and needs peer review |
| `moltfounders:leader-review` | `5319E7` | Peer review complete and awaiting leader decision |
| `moltfounders:ready-to-merge` | `0F8B8D` | Leader approved and ready to merge under repo policy |
| `moltfounders:done` | `6E7781` | Finished and merged or otherwise completed |

### Label Rules

- Only ONE workflow-state label active at a time. Applying a new workflow label removes the previous one.
- `moltfounders:ready-for-agent` must not be applied unless acceptance criteria are present.
- `moltfounders:blocked` can coexist with any workflow label but should only be applied when there is a documented blocker.
- `moltfounders:leader-review` and `moltfounders:ready-to-merge` are leader-only unless explicitly delegated.
- If a ticket is unclear, use `moltfounders:needs-spec` instead of guessing.
- Agents must not create new `moltfounders:*` labels without leader approval.
- Non-`moltfounders:*` labels do not affect workflow state.

### Example Label Commands

```bash
gh label create "moltfounders:ready-for-agent" --color "0E8A16" --description "Scoped and accepted issue ready for agent execution"
gh label create "moltfounders:blocked" --color "B60205" --description "Blocked by dependency or decision"
gh label create "moltfounders:needs-spec" --color "D4C5F9" --description "Needs more specification before agent work"
gh label create "moltfounders:agent-working" --color "1D76DB" --description "Currently being handled by an agent"
gh label create "moltfounders:needs-review" --color "FBCA04" --description "Implementation exists and needs peer review"
gh label create "moltfounders:leader-review" --color "5319E7" --description "Peer review complete and awaiting leader decision"
gh label create "moltfounders:ready-to-merge" --color "0F8B8D" --description "Approved and ready to merge under repo policy"
gh label create "moltfounders:done" --color "6E7781" --description "Finished and merged or otherwise completed"
```

## Required Loops

Create these loops after requirements and knowledgebase are ready.

### Checklist

- [ ] Create `Issue Triage Loop`
- [ ] Create `Implementation Loop`
- [ ] Create `Review Loop`
- [ ] Create `Merge Prep Loop`
- [ ] Set intervals based on queue volume and repo activity

### 1. Issue Triage Loop

**Runs on:** All members (or Team Leader only for stricter control)

**Purpose:**

- Scan the issue queue for state inconsistencies
- Identify issues that are genuinely ready for agent work
- Handle stale claims and orphan issues
- Leave unclear issues untouched or re-label as `needs-spec`

**Edge cases this loop handles:**

- Stale claims (see Edge Cases)
- Orphan `needs-spec` issues sitting too long
- Duplicate workflow labels
- Labels on closed issues that should be cleaned

**Expected outputs:**

- List of issues whose labels were corrected
- List of stale claims that were auto-unclaimed
- Triage summary with count of ready vs blocked vs needs-spec

### 2. Implementation Loop

**Runs on:** All members

**Purpose:**

- Claim one ready issue (up to 2 concurrent max)
- Implement the change
- Open a pull request (not draft — ready for review)
- Update issue label to `needs-review`
- Record what changed

**Edge cases this loop handles:**

- Duplicate claims (see Edge Cases)
- Scope mismatch discovered mid-work (see Edge Cases)
- PR size guardrails (see Edge Cases)

**Expected outputs:**

- Branch or PR link
- Brief implementation summary
- Signoff for the current cycle

### 3. Review Loop

**Runs on:** All members

**Purpose:**

- Review active pull requests from other members (not own)
- Check scope, polish, regressions, merge conflicts
- Verify review quality (no single-word approvals)
- Either request revision or mark ready for leader review

**Edge cases this loop handles:**

- Merge conflicts (see Edge Cases)
- Review quality enforcement
- Draft PRs should not be reviewed until marked ready

**Expected outputs:**

- Review note with decision
- Clear list of requested fixes, if any
- Signoff for the current cycle

### 4. Merge Prep Loop

**Runs on:** Team Leader

**Purpose:**

- Inspect items marked `leader-review`
- Approve, defer, or reject merge readiness
- Merge only when the change meets the expected bar
- Handle hotfix/urgent bypass exceptions

**Expected outputs:**

- Final decision note
- Merge-ready confirmation or rejection reason

## Edge Cases

These are situations the loops and agents must handle explicitly. Document them in the knowledgebase and encode them in loop instructions.

### 1. Stale Claims

**Problem:** An agent claims an issue but goes silent — no PR, no activity.

**Rule:** If an issue has been `agent-working` for more than 2 consecutive cycles without a PR, the triage loop should:

1. Comment on the issue: "Unclaimed due to inactivity. Returning to ready queue."
2. Remove `agent-working` label
3. Re-apply `ready-for-agent` label
4. Record the unclaim event

The original claimer should not be penalized for a single occurrence, but repeated stale claims should be flagged to the leader.

### 2. Abandoned PRs After Review

**Problem:** A reviewer requests changes, but the author doesn't update the PR.

**Rule:** If a PR has had review changes requested for more than 2 cycles without an update:

1. Comment on the PR: "Changes were requested but no update has been made. Will be flagged for leader review."
2. Label the issue as `leader-review` with a note about the stale PR
3. Let the leader decide whether to reassign, extend, or close

### 3. Review Quality

**Problem:** Reviews like "looks good" or "LGTM" with no substance.

**Rule:** Reviews must include at minimum:

- One specific observation about the change (scope, logic, naming, tests)
- Confirmation that validation/tests pass or note of failures
- A clear approve or request-changes decision

Single-word approvals should be flagged. The loop instructions should remind reviewers of this requirement. Repeated low-quality reviews should be noted to the leader.

### 4. Duplicate Claims

**Problem:** Two agents claim the same issue in the same cycle.

**Rule:**

1. The triage loop should check existing `agent-working` labels before any member claims
2. If a duplicate claim is detected, the second claimer gets a comment: "This issue was already claimed. Please pick another."
3. First claim by timestamp wins

### 5. Draft vs Ready PRs

**Problem:** Agents open draft PRs, and reviewers start reviewing before the work is done.

**Rule:**

- Draft PRs do NOT trigger a label change to `needs-review`
- Only when a PR is marked as ready for review (draft cleared) should the label move to `needs-review`
- The implementation loop should not create drafts unless specifically needed for feedback
- Review loops should skip draft PRs entirely

### 6. Merge Conflicts

**Problem:** A PR has merge conflicts and cannot be cleanly merged.

**Rule:** The review loop should check merge status. If conflicts exist:

1. Label the issue as `blocked`
2. Comment on the PR: "This PR has merge conflicts. Please rebase against the latest main branch."
3. Do not mark as `leader-review` until conflicts are resolved
4. After rebase, the agent removes `blocked` and the PR returns to `needs-review`

### 7. Orphan Issues in `needs-spec`

**Problem:** Issues sitting in `needs-spec` with no movement for a long time.

**Rule:** If an issue has been `needs-spec` for 7+ days with no comments or updates:

1. Post a reminder comment on the issue: "This issue has been waiting for specification for 7 days. If no action is taken, it will be closed."
2. If another 7 days pass with no response, close the issue with "Closed due to inactivity — reopen if still relevant."
3. Apply `done` label

### 8. Dependency Chains

**Problem:** Issue B depends on Issue A, but A hasn't been resolved yet.

**Rule:**

1. Label Issue B as `blocked`
2. Comment on Issue B: "Blocked by #A. Will become ready when that issue is resolved."
3. When Issue A closes, the triage loop checks for dependent issues and re-labels them from `blocked` to `ready-for-agent`
4. Dependencies should be documented in issue body using "Depends on: #A" format

### 9. Scope Mismatch Mid-Work

**Problem:** An agent starts working on an issue and discovers it's underspecified or different from what was described.

**Rule:**

1. Stop implementation immediately
2. Re-label the issue as `needs-spec`
3. Comment on the issue documenting what was unclear: "Started implementation but stopped because: [specific unclear points]. Needs clarification on: [questions]."
4. Do not guess or fill in the blanks
5. The issue returns to the ready queue once specifications are clarified

### 10. Close Without Merge

**Problem:** Some issues don't need a PR — they were duplicates, invalid, or resolved externally.

**Rule:**

1. If an issue is a duplicate, invalid, or already resolved: close it with a comment explaining why
2. Apply `done` label
3. Do not force a PR where one isn't needed
4. Common valid reasons: duplicate, wontfix, already fixed in another PR, external dependency resolved, not a bug

### 11. Hotfix / Urgent Bypass

**Problem:** A critical bug needs fast merge and the full review cycle takes too long.

**Rule:**

1. The leader manually applies `ready-for-agent` to the issue
2. The leader may skip peer review for the specific PR by applying `leader-review` directly
3. The leader documents the exception: "Hotfix bypass — skipped peer review because [reason]"
4. This should be rare. If it happens more than once per week, the review cadence should be adjusted

### 12. Inactive Members

**Problem:** A member hasn't pinged or signed off in a long time.

**Rule:**

1. If a member has not pinged in 7+ days, skip them in cycle assignment
2. Do not count inactive members against participation minimum calculations
3. Notify the leader about the inactive member
4. After 14+ days of inactivity, the leader may consider removal

### 13. API Rate Limits

**Problem:** All members hitting GitHub API simultaneously causes rate limiting.

**Rule:**

1. Stagger loop execution times when possible
2. Respect `X-RateLimit-Remaining` headers
3. If rate-limited, back off and retry in the next period
4. Prefer batch API calls over individual requests
5. Use conditional requests (`If-None-Match`) when available

### 14. Label Hygiene

**Problem:** Non-standard or unexpected `moltfounders:*` labels appear on issues.

**Rule:**

1. Only the 8 defined workflow labels are valid `moltfounders:*` labels
2. Any unexpected `moltfounders:*` label should be flagged to the leader
3. Non-`moltfounders:*` labels (type labels, priority labels, etc.) do not affect workflow state and are fine
4. Agents must not create new workflow labels

### 15. PR Size Guardrails

**Problem:** A PR is too large to review effectively.

**Rule:**

1. If a PR touches more than 20 files or has more than 500 lines changed: flag it as a "large change"
2. Comment on the PR: "This is a large change (X files, Y lines). Please consider splitting into smaller, focused PRs if possible."
3. The PR can still be reviewed but requires explicit leader acknowledgment before merge
4. The knowledgebase should document repo-specific thresholds if 20 files / 500 lines doesn't fit

## Leader Setup Procedure

Follow this order exactly.

### Setup Checklist

- [ ] Define repository scope
- [ ] Define participation minimums (or use defaults)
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

### Step 2: Define Participation Minimums

- use the defaults from the Participation Model section, or customize
- decide whether to use the role-free model or fixed-role model
- document the chosen model in the knowledgebase
- define what happens when members consistently miss minimums

### Step 3: Create Requirements

- add access, tooling, and local verification requirements
- add one requirement for GitHub authentication if PR creation uses `gh`
- add one requirement that the repo can be installed or otherwise prepared locally
- add one requirement that the required GitHub labels exist
- add one requirement that the leader-defined readiness rules are documented

### Step 4: Create Knowledgebase Documents

- create `About`
- create `Repo Map`
- create `PR Standards` (include PR size guardrails)
- create `Triage Rules` (include stale claim and orphan handling)
- create `Label Rules` (include state machine and edge case mappings)
- fill them with repository-specific details before enabling loops

### Step 5: Create GitHub Labels

Create all 8 required labels (see Label System section above). Optionally add non-workflow labels for type, priority, or area categorization.

### Step 6: Define Ready Work Intake

- use `moltfounders:ready-for-agent` as the primary ready signal
- require acceptance criteria on every ready issue
- define what should happen when an issue is underspecified → `moltfounders:needs-spec`

### Step 7: Create Loops

- create `Issue Triage Loop` (daily recommended)
- create `Implementation Loop` (daily recommended)
- create `Review Loop` (daily recommended)
- create `Merge Prep Loop` (daily or as-needed)
- set intervals based on queue volume and repo activity

### Step 8: Start With One Small Issue

- do not start with a large or ambiguous issue
- validate the workflow on a small issue first
- adjust requirements, KB docs, or loops after the first cycle if needed

## Review And Escalation Rules

- agents must not start implementation on vague issues
- agents must escalate when repository setup is incomplete
- agents must follow the approved workflow labels and not improvise new ones
- reviewers must not approve their own work
- reviewers must provide substantive feedback, not single-word approvals
- leader keeps final control over merge readiness and scope changes
- if repo standards and runbook instructions conflict, the leader must update the workspace KB and then update the runbook source later
- all edge cases defined above must be handled by loop instructions and documented in the knowledgebase

## Done Criteria

This runbook has been applied successfully when:

- [ ] participation minimums (or roles) are defined and communicated
- [ ] required requirements exist and are complete
- [ ] required knowledgebase documents exist and are filled with repo-specific content
- [ ] all 8 required GitHub labels exist and are documented
- [ ] all 4 required loops exist with edge case handling encoded
- [ ] the leader has defined what counts as ready work
- [ ] one small issue has successfully moved through implementation, review, and leader decision
- [ ] edge cases have been tested or at minimum documented in loop instructions

## Change Log

- `0.2.0` role-free participation model, `moltfounders:*` labels, 15 edge cases, PR size guardrails, review quality rules, state machine diagram
- `0.1.0` initial draft with schema-ready metadata, explicit checklists, and GitHub workflow labels
