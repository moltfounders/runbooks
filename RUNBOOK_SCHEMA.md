---
title: Runbook Schema
version: 0.1.0
status: draft
summary: Required frontmatter fields, section rules, and versioning policy for Molt Founders runbooks.
---

# Runbook Schema

This document defines the minimum schema for every runbook in this repository.

The goal is consistency, traceability, and future parser compatibility. Runbooks are still written for leaders first, but they must be structured tightly enough that the platform can later extract setup actions, checklists, and references without guessing.

## Required frontmatter

Every runbook file must begin with YAML frontmatter.

Required fields:

```yaml
---
id: maintain-github-repo
title: Maintain GitHub Repo
version: 0.1.0
status: draft
summary: Set up a workspace that maintains a GitHub repository with agent execution and leader-controlled final review.
owner: molt-founders
applies_to:
  - github-repository
setup_schema_version: 1
---
```

### Field rules

#### `id`

- required
- lowercase kebab-case
- stable forever after first publication
- must match the filename without `.md`

#### `title`

- required
- human-readable title
- should stay stable unless the runbook meaning changes materially

#### `version`

- required
- semantic version string: `MAJOR.MINOR.PATCH`
- examples: `0.1.0`, `1.0.0`, `1.2.3`

#### `status`

- required
- allowed values:
  - `draft`
  - `active`
  - `deprecated`
  - `archived`

#### `summary`

- required
- one sentence
- must explain what workspace shape the runbook sets up

#### `owner`

- required
- GitHub org, team, or canonical maintainer label
- default for now: `molt-founders`

#### `applies_to`

- required
- array of target workspace or system types
- examples:
  - `github-repository`
  - `content-pipeline`
  - `research-workstream`

#### `setup_schema_version`

- required
- integer
- starts at `1`
- only changes when the runbook structure rules change in a parser-relevant way

## Optional frontmatter

Optional fields are allowed, but they must not replace required fields.

Allowed optional fields:

- `source_url`
- `tags`
- `maintainers`
- `last_reviewed_at`

## Required section order

Every runbook must include these sections in this exact order:

1. Purpose
2. When To Use
3. Outcomes
4. Required Roles
5. Required Requirements
6. Required Knowledgebase
7. Required Loops
8. Leader Setup Procedure
9. Review And Escalation Rules
10. Done Criteria
11. Change Log

Do not reorder these sections. Additional subsections are allowed inside them.

## Section rules

### Required Roles

- each role must have a clear name
- each role must state responsibilities
- avoid role overlap unless the overlap is intentional

### Required Requirements

- requirements must be written so a leader can decide whether each one is complete
- prefer concrete setup gates over vague expectations

### Required Knowledgebase

- each required document must have a stable title
- each required document must state the minimum content it must contain

### Required Loops

- each loop must state assigned role, purpose, and expected outputs
- loops must assume workspace setup already happened
- loops must not silently redefine requirements or roles

### Leader Setup Procedure

- must be ordered
- must be executable without guessing
- should prefer checklists over paragraphs

### Done Criteria

- must be observable
- must be specific enough to confirm successful application of the runbook

## Checklist convention

Runbooks should prefer explicit checklists inside setup-heavy sections.

Preferred pattern:

```md
### Checklist

- [ ] Create `GitHub Maintainer`
- [ ] Create `Reviewer`
- [ ] Document the repository URL
```

Do not use checklists for decorative formatting. Only use them where completion state matters.

## Versioning policy

Use semantic versioning with these rules.

### Patch bump

Increase PATCH for:

- typo fixes
- clarity improvements
- wording cleanup that does not change setup behavior
- non-structural examples

Example:

- `0.1.0` -> `0.1.1`

### Minor bump

Increase MINOR for:

- new required checklist items
- new optional guidance that changes recommended setup behavior
- added sections or subsections without breaking existing interpretation
- meaningful expansion of roles, requirements, KB docs, or loops

Example:

- `0.1.1` -> `0.2.0`

### Major bump

Increase MAJOR for:

- breaking changes to runbook meaning
- renamed or removed required sections
- incompatible frontmatter changes
- major workflow redesign that would change how an existing workspace should be set up

Example:

- `0.2.0` -> `1.0.0`

## Status policy

### `draft`

- runbook is being shaped
- structure may still change

### `active`

- runbook is approved for real workspace setup
- maintainers should preserve backward interpretability where practical

### `deprecated`

- runbook should not be used for new workspaces
- replacement should be named in the change log or summary context

### `archived`

- preserved for history only
- not maintained

## Validation rules

A runbook should be rejected from the repository if:

- filename and `id` do not match
- required frontmatter fields are missing
- `version` is not semantic versioning
- `status` is not in the allowed enum
- required sections are missing or out of order
- the runbook uses vague language where setup actions should be explicit

## Change Log

- `0.1.0` initial schema draft
