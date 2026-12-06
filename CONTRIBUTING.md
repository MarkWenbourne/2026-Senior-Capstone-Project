# Contributing Guide

HazardTrack - Radioactive Waste, Container Tracking, and Cost Analysis Expansion

This guide covers code, tests, configuration, documentation and other project contributions. It combines the inherited development workflow with capstone team standards. Team requirements are not necessarily enforced by Azure branch policies.

## Code of Conduct

Treat teammates, maintainers and partners respectfully, give constructive feedback and communicate blockers promptly. Raise team concerns through email or meetings; contact the instructor or mentor privately for sensitive concerns.

## Getting Started

Obtain authorized Azure Repos access and follow [README.md](README.md) for cloning, Docker, environment setup, authentication and local startup. Review the current sprint board and [requirements](docs/requirements.md) before implementing a change. Never commit secrets or sensitive records.

## Branching & Workflow

`staging` and `main` are live branches: changes to `staging` deploy to Staging and changes to `main` deploy to Production (see `templates/deploy-stage.yml`). Branch from updated `staging` for normal development and open a PR back into `staging`.

```bash
git switch staging
git pull origin staging
git switch -c feature/short-description
```

Use reviewed PRs, not direct pushes to either live branch. Use squash merge for individual feature PRs as the capstone working convention, subject to maintainer policy. Verify the deployed staging change before marking it Done. Production releases are periodic reviewed PRs from staging to main, coordinated with the maintainer; do not initiate production releases without authorization. The configured default branch is `main`; normal capstone development targets `staging`.

### Confirmed branch policies (December 5, 2026)

Both live branches have automatic, required PR Validation, which expires when code changes. Minimum reviewer count, linked work items, comment resolution, merge-type restrictions and automatic Copilot review are disabled. No additional status checks or automatically included reviewers are configured. Required validation normally prevents direct pushes; bypass permissions have not been inspected. Non-author approval, issue links, resolution of review feedback and squash merging for feature PRs remain team conventions rather than enforced branch policies. Any policy changes require maintainer coordination.

### Rebasing vs. merging

Rebase onto staging before opening a PR or while the branch is solely yours. If a previously pushed personal branch must be rewritten, use `git push --force-with-lease`, never plain `--force`. Once active review begins, prefer merging staging into the feature branch to preserve review history. Never rewrite shared live branches.

## Issues & Planning

Use Azure Boards for sprint tracking (still waiting for authentication). Use Azure Repos for source changes and PRs. Each issue has a title, description, acceptance criteria, owner and sprint. Link the issue URL in the Azure PR and the PR URL in the issue; do not assume cross-platform automatic closure. Record blockers, split large work and review priorities during sprint planning. Suggested labels: feature, bug, documentation, testing, blocked.

## Commit Messages

Follow [Conventional Commits](https://www.conventionalcommits.org/): `type(scope): message` (scope optional), imperative mood and lowercase after the colon. Keep commits focused and meaningful; avoid confidential data in messages.

```text
feat(tickets): add radiological request display
fix(database): handle null container quantity
docs: clarify local setup instructions
test: cover request category rendering
```

## Common Commands
Run these from the directory shown (`Client/` and `Server/` are each their own npm package).

| Task | Directory | Command |
|---|---|---|
| Start local SQL Server | repo root | `docker compose up -d` |
| Install server deps | `Server/` | `npm install` |
| Create DB + run migrations + seed | `Server/` | `npm run db:setup` |
| Run server (dev, auto-reload) | `Server/` | `npm run dev` |
| Run server migrations only | `Server/` | `npm run db:migrate` |
| Roll back last migration | `Server/` | `npm run db:migrate:rollback` |
| Re-run seed data | `Server/` | `npm run db:seed` |
| Install client deps | `Client/` | `npm install` |
| Run client (dev server) | `Client/` | `npm start` |
| Build client for production | `Client/` | `npm run build` |
| Run client tests | `Client/` | `npm test` |
| Lint (either directory) | `Client/` or `Server/` | `npm run lint` |
| Lint and auto-fix what's fixable | `Client/` or `Server/` | `npm run lint:fix` |
| Check formatting | `Client/` or `Server/` | `npm run format:check` |
| Auto-format | `Client/` or `Server/` | `npm run format` |

## Code Style, Linting & Formatting
Formatter: Prettier. Linter: ESLint.

ESLint config lives separately in `Client/eslint.config.mts` and `Server/eslint.config.mjs` since the two packages need different rules (React/TS vs. Node). Prettier's config (`.prettierrc.json`) is shared from the repo root and applies to both.

`npm run lint` and `npm run format:check` (see Common Commands above) should be run before committing, with anything they report fixed. `npm run lint:fix` and `npm run format` auto-apply what's safe to auto-apply.

## Testing

Authors and reviewers manually verify changed behavior. Add or update meaningful automated tests for new or changed behavior; include regression coverage where practical. Use synthetic data and document test commands, results and limitations in the PR. Run client tests from `Client/` with `npm test`; for a non-interactive run use `npm test -- --watchAll=false`. Do not claim full-suite success based on targeted tests.

At Sprint 4 close, four radiological request test suites (41 tests) passed locally. A separate `App.test.tsx` React Router module-resolution failure was reported in the full suite. Recheck this failure and resolve it before establishing a required full-suite CI gate. No coverage threshold has been agreed. Local AiM lookups and sign-in depend on authorized external access (see README).

## Definition of Done

A contribution is Done when its acceptance criteria are met, applicable checks and reviews are complete, and the team accepts it. For deployed features, verify staging after merge.

| Check | Acceptance condition | Current enforcement / evidence |
|---|---|---|
| Issue acceptance | Linked issue criteria satisfied | Issue and PR review |
| Review | At least one non-author teammate approves | Team rule and inherited PR template; minimum reviewer policy disabled |
| Automated testing | Relevant tests pass; regression evidence recorded | Local tests available; CI execution gap open |
| Manual verification | Author and reviewer verify relevant workflows | PR evidence; document limitations |
| Style | Applicable ESLint and Prettier checks pass | Existing validation jobs |
| Security | No secrets or sensitive data; applicable security review complete | Manual review; automated scanner status unverified |
| Documentation | Affected living docs and API/setup references updated | PR review |
| CI | All configured required checks pass | Required automatic PR Validation on both live branches |
| Deployment | Deployed changes verified on staging | Deployment run and smoke-test evidence |

Do not merge with failed required checks, missing approval, or unresolved critical defects. Document unavailable checks and escalate blockers; manual testing does not substitute for checkpoint-required automated CI. The Quality Owner coordinates outstanding quality work, with named issues and target dates tracked by the Project Manager. Review the DoD during retrospectives.

## Contribution Norm

Every student completes at least one accepted piece of work per sprint. Pairing is encouraged, but individual contributions must be identifiable. Use your own account for code PRs.

| Work type | Evidence | Acceptance |
|---|---|---|
| Code, tests, configuration | Azure PR and linked issue | Reviewed, merged PR meeting applicable DoD |
| Documentation/design | Azure PR for repository docs; linked approved design artifact otherwise | Reviewed and merged or explicitly accepted |
| Research, planning, coordination | Linked issue and approved artifact in authorized storage | Concrete deliverable accepted by team or mentor |

Assign achievable work at planning, review blockers during meetings and record accepted contributions and evidence links in sprint notes. Attendance or unfinished PRs alone do not count. Aim for initial review within two working days (proposed target, subject to team confirmation).

## Pull Requests & Reviews

Follow `.azuredevops/pull_request_template.md`: create and push a feature branch, open a staging PR, obtain at least one review, pass validation, merge and verify deployed staging behavior. Include summary, issue link, acceptance criteria, test evidence, documentation impact, risks and useful screenshots with sensitive information removed. Keep PRs focused; split large changes where practical. Reviewers check correctness, readability, tests, security and documentation, manually test applicable behavior, and leave a comment confirming results or requesting changes. Authors address feedback and notify reviewers when ready for re-review. Preserve the review and CI history.

### Safety gates for hard-to-reverse changes

For schema/migrations, authentication/authorization, deployment configuration, external integrations and destructive data operations, document the impact, alternatives, validation and recovery plan before merging. Obtain non-author review and maintainer approval where infrastructure, permissions or data are affected. Use a disposable local database for migration tests and staging for authorized integration checks. Never edit applied migrations; use new migrations and follow [database guidance](Server/docs/database.md). Do not run seeds on deployed databases. Coordinate constraint changes with the maintainer to prevent schema drift. Do not expose credentials or real waste records in test evidence.

## CI/CD

CI/CD runs though Azure Pipelines. `azure-pipelines-validate.yml` defines server/client lint and format checks, client build, and migration/seed dry-run against a disposable SQL Server database. The supplied YAML uses Node 22.x. Required automatic Build validation is confirmed for main and staging; retain actual run results as evidence. All configured required checks must pass before merge.

`azure-pipelines-staging.yml` and `azure-pipelines.yml` handle staging and production deployment respectively using `templates/deploy-stage.yml`.

### Open checkpoint quality gate

The inspected validation YAML has no explicit Jest test execution. Add a non-interactive client test job or step after fixing the known full-suite failure, and verify it runs on every PR. Confirm a meaningful test fails when its covered behavior is broken: use an isolated branch/PR, capture a failed CI run, restore the change and verify green; never merge the intentional defect. Retain PR, CI run and commit links for checkpoint evidence. Verify a passing run associated with the submitted commit. Owner: Quality Owner (Noah Gregie), coordinating with the team; target: Repo Checkpoint 2, pending confirmation. Automated security scanning and branch-policy bypass permissions remain unverified.

## Security & Secrets

Never hard-code secrets, commit `.env` files, tokens, credentials or confidential records. Use documented `.env.example` placeholders and authorized server-side configuration. Client configuration must not contain secrets. Use synthetic test data. Review new dependencies and address vulnerabilities with compatibility testing. Report vulnerabilities privately to a maintainer with severity, cause and suggested remediation when known. Do not upload partner data, internal records or secrets to unapproved AI tools. Follow [AGENTS.md](AGENTS.md) and human-review AI-generated changes. Automated scanner and dependency review cadence are not yet confirmed.

## Documentation Expectations

Maintain these living documents:

- [README.md](README.md): setup, run and test instructions.
- [CONTRIBUTING.md](CONTRIBUTING.md): workflow and DoD.
- [AGENTS.md](AGENTS.md): AI-assisted development context.
- [Requirements](docs/requirements.md): scope and acceptance criteria.
- [Design](docs/design.md): actual architecture and deferred decisions.
- [Risks](docs/risks.md): ranked risks, owners and external dependencies.

Keep `Server/docs/` current for API endpoints, environment variables and migrations; document request parameters and response bodies in `Server/docs/endpoints.md`. Comment non-obvious code appropriately. Update affected docs in the same PR or explain why no update is necessary. Distinguish implemented behavior from proposals. Team-only records belong in authorized team storage, not the product repository. No CHANGELOG is currently established by the inherited guide.

## Release Process & Rollback

The project is early in development, and the current focus is not on creating versions of the application for an actual release. This section will be updated later to describe how versioning should be done, including tagging, packaging/publishing steps, and the process for rolling back in the case of severe bugs.

## Support & Ownership

Use team email and Microsoft Teams meetings for questions and blockers. Link technical decisions to issues. Contact the partner for requirements and the maintainer for access, deployment and integration decisions.

| Role | Owner |
|---|---|
| Project Manager | Mark Wenbourne |
| Quality Owner | Noah Gregie |
| Deployment and Documentation Owner | Eduardo Juchem Balzan |
| AI Coordinator | Addison Howard |

All contributors share responsibility for quality and confidentiality. Escalate urgent blockers promptly.
