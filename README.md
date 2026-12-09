# Skills Repository

This repository is a curated library of reusable AI-assisted workflows, operating patterns, and documentation playbooks. It is designed for work that benefits from clear prompts, disciplined task structure, and repeatable execution patterns rather than application code.

## Install, update, and remove skills

Run these commands from the project where you use the skills. You need Node.js and npm to run the [Skills CLI](https://github.com/vercel-labs/skills/blob/main/docs/commands.md).

For skills you use across projects, add `--global` when installing or removing.
When updating those skills, replace `--project` with `--global`.

### Install

Choose skills from this repository and select your agent when prompted.

```bash
npx skills@latest add jccrosby/skills
```

To install one skill by name, pass `--skill`.

```bash
npx skills@latest add jccrosby/skills --skill=crosby-pr-review
```

### Update

Update all installed skills from this repository, or update one by name.

```bash
npx skills@latest update --project --source jccrosby/skills
npx skills@latest update crosby-pr-review --project
```

### Remove

Remove one skill by name, or remove all tracked skills from this repository.

```bash
npx skills@latest remove crosby-pr-review
npx skills@latest remove jccrosby/skills
```

## Overview

The project holds a collection of skills grouped by purpose. Each skill is intentionally narrow and task-oriented so it can be reused across different repos and teams without becoming a monolithic automation layer.

The repository is organized around a simple rule: keep the unit of work small, explicit, and easy to invoke.

## What is in this repo

- `skills/engineering/` contains engineering-focused skills for planning, review, documentation, architecture assessment, and delivery workflow.
- `skills/productivity/` holds broader productivity-oriented patterns and supporting materials.
- `docs/` provides human-readable summaries of the skills and their intended usage.
- `AGENTS.md` defines the repository conventions and expectations for AI-assisted contributors.
- `package.json` tracks the project metadata and tooling used by the repo.

## Main skill areas

### Engineering operations

The engineering skills cover common workflows such as:

- architecture reviews and quality audits,
- iterative planning and execution,
- ADR creation,
- documentation drafting,
- PR preparation and review,
- conventional commit hygiene.

Examples include:

- `crosby-audit-repo`
- `crosby-audit-micro`
- `crosby-plan-iterative`
- `crosby-plan-execute`
- `crosby-issue-refine`
- `crosby-debug-root-cause`
- `crosby-test-design`
- `crosby-ci-triage`
- `crosby-release-readiness`
- `crosby-dependency-upgrade`
- `crosby-postmortem-create`
- `crosby-skill-review`
- `crosby-documentation-create`
- `crosby-adr-create`
- `crosby-readme-generate`
- `crosby-readme-update`
- `crosby-pr-review`
- `crosby-pr-description`
- `crosby-conventional-commit`

### Documentation and knowledge capture

This repo treats documentation as a product in its own right. Skills help turn domain knowledge into useful guidance for humans and AI co-workers by emphasizing clear structure, user intent, maintainability, and findability.

### Idea evaluation

Use [crosby-proven-better-new](skills/productivity/crosby-proven-better-new/SKILL.md) to evaluate ideas for apps, tools, and projects before building.
It researches alternatives, separates evidence from assumptions, and suggests small tests for important unknowns.
The [usage guide](docs/productivity/crosby-proven-better-new/README.md) includes examples for personal tools, internal projects, and commercial apps.

### Peer feedback

Use [crosby-peer-feedback](skills/productivity/crosby-peer-feedback/SKILL.md) to draft year-end Culture Amp answers from your notes. The [usage guide](docs/productivity/crosby-peer-feedback/README.md) shows how to invoke it.

## Repository conventions

This repo follows a few core principles:

- keep each skill focused on one task or workflow,
- prefer practical, reusable instructions over broad abstractions,
- give each skill a clear trigger, output, and scope,
- preserve lightweight, human-readable structure and minimal duplication.

## How to use the repository

1. Find the skill that matches the task.
2. Read the corresponding `SKILL.md` file in the relevant skill directory.
3. Invoke the skill with a specific prompt that names the task, scope, and desired output.
4. Keep the work narrow and reviewable.

A typical invocation looks like this:

- "Use the `crosby-documentation-create` skill to draft a setup guide for the deployment flow."
- "Use the `crosby-plan-iterative` skill to break this migration into safe milestones."
- "Use the `crosby-conventional-commit` skill for this git diff and generate the commit message."

## Contribution approach

When adding or updating skills, keep the repo easy to navigate and easy to reuse. Favor:

- small, single-purpose skill directories,
- clear naming and descriptions,
- practical examples,
- a tight focus on workflow and output.
