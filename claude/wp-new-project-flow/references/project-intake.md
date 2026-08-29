# WordPress Project Intake

Use this reference when starting a WordPress project from zero or when a project lacks a reliable baseline.

## Documentation Setup

Create `docs/project/PROJECT_BRIEF.md` with:

- project name, owner, stakeholders, approval contacts, and communication rhythm;
- business objective, primary audience, conversion goals, and non-goals;
- target launch date, delivery priorities, known constraints, and dependencies;
- source materials received and source materials still missing.

Create `docs/project/REQUIREMENTS.md` with:

- functional requirements;
- editing requirements for WordPress admins;
- content types, taxonomies, custom fields, menus, reusable blocks, and templates;
- forms, email delivery, CRM, analytics, ecommerce, multilingual, memberships, search, maps, feeds, or other integrations;
- browser/device support;
- compliance, accessibility, privacy, cookie, legal, and security expectations.

Create `docs/project/SITEMAP.md` with:

- public pages;
- templates and dynamic archives;
- redirects or migration notes;
- navigation groups and footer links;
- launch-critical versus later pages.

Create `docs/project/ACCEPTANCE_CRITERIA.md` with observable checks for:

- design fidelity;
- responsive states;
- admin editing;
- forms and integrations;
- content completeness;
- SEO basics;
- performance and accessibility thresholds;
- staging and production approval.

Maintain `docs/project/DECISIONS.md` for confirmed decisions and `docs/project/OPEN_QUESTIONS.md` for unresolved items. Maintain `docs/project/CHANGELOG.md` once scope starts changing after approval.

Use `docs/project/STATUS.json` for machine-readable state when helpful:

```json
{
  "phase": "discovery",
  "approved_gates": [],
  "blocked_by": [],
  "last_updated": "YYYY-MM-DD"
}
```

## Initial Question Bank

Ask only the questions needed for the current gate. Use a maximum of three per round.

Commercial and scope:

- What is the main business goal of the site?
- Who are the primary users and what action should they take?
- Which pages are launch-critical, and which can wait?
- What is explicitly out of scope?

Brand, design, and content:

- What is the approved design source: Figma, AI-generated mockup, existing website, screenshots, static HTML/CSS, PDF, brand guide, or another reference?
- Are desktop, tablet, and mobile designs approved, or should responsive behavior be inferred from the available source?
- Who owns final copy and image selection?
- Are there legal, claim, tone, or industry restrictions?

WordPress editing:

- What should editors be able to change without code?
- Should this be a block theme, classic theme, custom plugin, ACF-driven build, or hybrid?
- Which reusable sections, patterns, blocks, or templates are expected?
- Are there roles or permissions beyond the default WordPress roles?

Data and integrations:

- Are forms required, and where should submissions go?
- Are CRM, email marketing, analytics, tag manager, cookie banner, ecommerce, multilingual, maps, booking, or membership integrations required?
- Is content being migrated from an existing site?
- Are API credentials, staging credentials, or hosting access available through a secure channel?

Delivery:

- What local stack should be used: Docker, DDEV, Local, existing hosting, or another setup?
- What staging and production environments exist?
- Who approves discovery, architecture, page QA, staging, and launch?
- What is the expected release process and rollback tolerance?

## Recommended Phase Gates

Discovery approval:

- All launch-critical pages are listed.
- Content and design ownership are clear.
- Integrations and editing expectations are documented.
- Open questions are either resolved or accepted as risks.

Architecture approval:

- Theme/plugin strategy is documented.
- Custom data model is documented.
- Required plugins and external services are named.
- Local, staging, and deployment flow are clear.
- Significant tradeoffs are recorded in `DECISIONS.md`.

Design translation approval:

- The canonical design source is named and accessible.
- Any secondary references are ranked so contradictions can be resolved.
- Missing states, responsive behavior, typography, spacing, imagery, icons, and interactions are documented as inferred or pending.
- If the design source is AI-generated or previously implemented, feasibility gaps and WordPress editing implications are recorded before build.

Implementation readiness:

- First milestone is small enough to review.
- Acceptance criteria exist for the milestone.
- Required assets are available or placeholders are explicitly approved.

Page QA approval:

- Page matches approved design within agreed tolerance.
- Responsive states have been checked.
- Editor can update intended content safely.
- Forms, links, media, SEO title/meta, and schema expectations have been checked where relevant.

Launch approval:

- Staging has passed agreed QA.
- Redirects, backups, analytics, forms, cookies, and search visibility are checked.
- Rollback plan and post-launch monitoring are documented.

## Local WordPress Baseline

For a new local repository, prefer a documented stack similar to:

- WordPress on the official PHP Apache image or the project-approved equivalent;
- MariaDB/MySQL persisted in a Docker volume;
- `wp-content/` bind-mounted so themes and plugins are edited from the repository;
- WP-CLI available through a tool container or project command;
- `README.md` documenting URLs, startup/shutdown commands, logs, WP-CLI, and database persistence.

Document deviations in `DECISIONS.md`.

## Version Control Baseline

At project start:

- Run `git status` or `git rev-parse --show-toplevel` to detect whether a repository already exists.
- If there is no repository, initialize a local Git repository on the project root and use `main` as the default branch unless the user or host has another convention.
- Create a `.gitignore` before the first commit. For WordPress projects, normally ignore local environment files, dependency directories, build outputs, logs, cache files, uploads, backups, exports, database dumps, and secrets.
- Do not ignore custom source code under `wp-content/themes/`, `wp-content/plugins/`, or project documentation.
- Make an initial commit after the local baseline, README, and first project records exist.

Commit cadence:

- Commit after each discovery/documentation round that materially changes project records.
- Commit after each approved gate: discovery, architecture, design translation, implementation milestone, QA, staging prep, and handoff.
- Commit after environment setup changes such as Docker, DDEV, Composer, npm, WP-CLI, theme scaffolding, or plugin scaffolding.
- Commit page or component work in coherent increments, preferably one page/template/component family at a time.
- Use commit messages that identify the completed step, for example `Document discovery baseline`, `Add local WordPress environment`, `Implement home page template`, or `Record staging QA`.

Before every commit:

1. Inspect `git status`.
2. Review relevant diffs when changes are non-trivial.
3. Stage only files that belong to the current step.
4. Exclude secrets, credentials, private keys, production dumps, personal IDE state, generated dependency folders, uploads, and unrelated user changes.
5. If there are no relevant changes, state that no commit is needed.

## Change Control

When the user changes requirements, content, design, integrations, deadline, or target browser/device support after a gate has been approved:

1. Record the request in `docs/project/CHANGELOG.md`.
2. Identify affected pages, components, templates, content, data, integrations, tests, and timeline.
3. Update `OPEN_QUESTIONS.md` if anything is unresolved.
4. Present impact and ask for approval before changing implementation.

## Final Handoff

Before considering the project complete, prepare or update:

- setup and maintenance notes in `README.md`;
- admin/editor usage notes where the editing model is custom;
- deployment notes and rollback notes;
- known limitations and post-launch follow-ups;
- final status in `docs/project/STATUS.json` if used.
