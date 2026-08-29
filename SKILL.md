---
name: wp-new-project-flow
description: Guide a new professional WordPress project from zero through intake, documentation, phased delivery, approvals, and handoff. Use when starting a WordPress site, theme, plugin, Gutenberg/block-theme build, or Figma-to-WordPress project and the user wants a repeatable process.
---

# WP New Project Flow

Use this skill to make Codex run a disciplined WordPress project setup instead of jumping straight into code. Prefer Spanish when the user writes in Spanish.

## Outcome

At the end of kickoff, the project should have enough recorded context to estimate, implement, QA, and approve the site without rediscovering requirements in every task. The expected output is a maintained project record under `docs/project/`, page records under `docs/pages/` when applicable, and a clear phase status.

## Operating Rules

- Inspect the repository and any supplied brief, Figma, content, hosting, plugin, or brand material before asking questions.
- Ask no more than three questions per round, grouped by the decision they unblock.
- Do not ask for secrets in chat. Ask what system will provide credentials or note the dependency as blocked.
- Record answers, assumptions, decisions, and open questions as project documents after each discovery round.
- Use local Git version control from the start. If the project folder is not a Git repository, initialize one before substantive edits.
- Commit at the end of each completed phase, approved gate, or meaningful implementation step, using clear messages that name the phase or scope.
- Do not silently implement scope changes. Log them, explain impact, and get approval before continuing affected work.
- Require explicit user approval before moving from discovery to architecture, from architecture to implementation, before production deployment, and after page-level QA for important pages.
- Use existing repository conventions first. If the repo already has stricter instructions, follow them.

## First Pass

1. Read available context: `README.md`, `docs/project/`, `docs/pages/`, `docker-compose.yml`, WordPress theme/plugin files, package/composer config, design source notes, content docs, and deployment notes.
2. Create or update the core project documents if they are missing.
3. Produce a short status: what is known, what is assumed, what blocks planning, and the next three questions.
4. Wait for answers when missing information would materially affect scope, architecture, content, SEO, forms, integrations, or delivery order.

## Version Control

When starting a project from zero, create a local Git repository unless one already exists. Add a project-appropriate `.gitignore` before the first commit so generated files, dependencies, credentials, uploads, database dumps, and local environment artifacts are not tracked accidentally.

Make an initial commit after the baseline project structure and documentation exist. After that, commit at the end of each finished phase or meaningful step: discovery docs, architecture docs, environment setup, design translation, page/template implementation, QA fixes, staging prep, and handoff. If there are no file changes, state that no commit was needed.

Before each commit, inspect `git status` and only stage files that belong to the current step. Never commit secrets, credentials, private keys, production database dumps, or unrelated user changes.

## Project Records

Create or maintain these when applicable:

- `docs/project/PROJECT_BRIEF.md`
- `docs/project/REQUIREMENTS.md`
- `docs/project/SITEMAP.md`
- `docs/project/CONTENT_INVENTORY.md`
- `docs/project/ACCEPTANCE_CRITERIA.md`
- `docs/project/TECHNICAL_PLAN.md`
- `docs/project/ROADMAP.md`
- `docs/project/OPEN_QUESTIONS.md`
- `docs/project/DECISIONS.md`
- `docs/project/CHANGELOG.md`
- `docs/project/STATUS.json`

For key pages or templates, create `docs/pages/<slug>/` with page-level requirements, content, design notes, acceptance criteria, QA notes, and approval status.

## Phases

Use phases as a practical delivery frame, adapting their granularity to project size:

1. Intake and discovery: collect objectives, audience, sitemap, content, designs, integrations, constraints, and approvals.
2. Architecture: choose theme/plugin strategy, block model, custom post types, fields, forms, SEO/schema baseline, local environment, and deployment flow.
3. Design translation: derive tokens, components, responsive behavior, and Gutenberg editing rules from the approved design source, whether it is Figma, an AI-generated mockup, an existing site, screenshots, static HTML/CSS, a PDF, a brand system, or another agreed reference.
4. Implementation: build in small reviewable increments, keeping docs and decisions current.
5. QA and hardening: verify responsive behavior, browser basics, forms, editing experience, performance, accessibility, SEO, security basics, and content completeness.
6. Staging approval and release: document remaining risks, deployment steps, rollback plan, and final approval.

## Detailed Guidance

For the reusable intake checklist, documentation expectations, and question bank, read [references/project-intake.md](references/project-intake.md) when starting or re-baselining a project.
