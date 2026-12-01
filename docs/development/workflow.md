
# Engineering Workflow

## Issue Management

All significant changes should be associated with a GitHub issue.

Issues should contain:
- Context and objective.
- Tasks.
- Acceptance criteria.
- Relevant references.

Milestones define major development stages.
GitHub Projects is used to track issue status and priority.

## Project Board

- Backlog — planned work.
- Ready — tasks ready for implementation.
- In Progress — active work.
- Review — changes under verification.
- Done — completed work.

## Branching Strategy

The project follows GitHub Flow.

- `main` is the primary branch.
- Changes are implemented in temporary branches.
- New branches are created from an up-to-date `main`.
- Temporary branches are deleted after merging.

## Branch Naming

Format:

`<type>/<issue-number>-<short-description>`

Examples:

- feature/10-video-upload
- fix/2-compose-ports
- docs/6-initialize-documentation
- chore/1-initialize-templates
- refactor/12-extract-worker

## Commit Conventions

The project follows Conventional Commits.

Format:

`<type>(<scope>): <description>`

The scope is optional.

Examples:

- feat(api): implement video upload
- fix(compose): correct backend port mapping
- chore(github): initialize templates
- docs: update project README

## Pull Requests

- Use the pull request template.
- Reference related issues.
- Describe changes and verification results.
- Perform self-review before merging.
- Use squash and merge.
- Delete the source branch after merging.

## Definition of Ready

- The objective is clear.
- Acceptance criteria are defined.
- Blocking dependencies are resolved.

## Definition of Done

- Acceptance criteria are satisfied.
- Relevant tests and checks pass.
- Changes have been reviewed.
- Documentation is updated if necessary.
- Changes are merged into main.
- Post-merge verification is completed if required.

## Documentation

Documentation is maintained alongside the source code.

Significant architectural decisions are recorded as ADRs.

Documentation should reflect the current state of the
project and evolve alongside its implementation.

