# AGENTS.md

Context and rules for AI tools used on HazardTrack.

Owner: Addison Howard (AI Coordinator)  
Revision: 2026-12-05

## Project context

This CS 46X capstone extends HazardTrack, an inherited web application for Oregon State University Environmental Health and Safety (EH&S). The project partner is Peter Schoonover. Consult the requirements for current scope, acceptance criteria, and implementation status; cost analysis is stretch scope. Do not assume that planned radiological labels, container tracking, inventory integration, or regulatory automation already exist.

## Read before making changes

- [README.md](README.md): setup, prerequisites, environment limitations, and development commands.
- [CONTRIBUTING.md](CONTRIBUTING.md): branching, reviews, Definition of Done, verification, and release safeguards.
- [Requirements](docs/requirements.md): scope, acceptance criteria, constraints, and open questions.
- [Design](docs/design.md): architecture, interfaces, data model, and deferred decisions.
- [Risks](docs/risks.md): risks, blockers, owners, and external dependencies.
- [Database guide](Server/docs/database.md) and [API endpoints](Server/docs/endpoints.md): implementation-specific contracts and migration guidance.

Inspect the current source, package scripts, and pipeline configuration before changing code. Flag conflicts between documentation and implementation rather than silently resolving them or inventing requirements.

## Repository and workflow

- `Client/`: React/TypeScript application. `Server/`: Express API, SQL Server runtime queries through `mssql`, and Knex migrations/seeds. Each is a separate npm package.
- Azure DevOps hosts the source and pipelines. Branch from `staging` and submit changes through a reviewed PR to `staging`; follow the contribution guide and `.azuredevops/pull_request_template.md`.
- Both `staging` and `main` trigger live deployments; `main` is the production/default branch. Do not push directly to either branch, bypass review or validation, or initiate a production release without authorization.
- Keep changes scoped to the assigned task, preserve unrelated work, and follow existing conventions. Escalate new dependencies, schema changes, authentication/authorization changes, deployment changes, and other hard-to-reverse decisions for human review.
- Do not edit previously applied migrations. Use a new migration for schema changes and required deployed lookup data; deployments do not run seeds. Do not assume local and deployed schemas are identical.
- Never use production data or credentials for local tests. Do not bypass authentication or authorization to make a workflow pass. Obtain maintainer assistance for unavailable external services or permissions.

## Verification and documentation

- Follow `CONTRIBUTING.md` and the package scripts for relevant automated tests, manual regression checks, lint, formatting, and builds. Run database checks against a disposable local database where appropriate.
- Add or update tests for changed behavior. Do not weaken assertions or disable checks merely to obtain a passing result.
- Required PR Validation includes the full client Jest suite via `TestClient`. Run `npm.cmd test -- --watchAll=false --runInBand` from Client on Windows PowerShell (`npm` on Ubuntu). See CONTRIBUTING for evidence and review requirements.
- Report commands actually run, outcomes, and any skipped, failed, or blocked checks. Do not equate passing PR Validation with passing automated tests unless the pipeline actually executed those tests.
- Update the relevant living documents and server API/database guides when behavior, interfaces, setup, or design changes. Distinguish proposed, implemented, and verified functionality.

## AI use and confidentiality

- Only public information, synthetic examples, and material approved by the team and partner may be submitted to external AI services. Repository access alone does not authorize sharing its contents with external tools.
- Real EH&S records, isotope inventories, researcher or lab details, vendor rates, partner documents, and meeting notes are excluded unless the specific tool has been approved for that material.
- Tests, fixtures, screenshots, and demonstrations use synthetic data only.
- Credentials, API tokens, SSH keys, and passwords must never appear in prompts, generated files, commits, or logs. Use approved environment configuration and secret storage; redact sensitive output.
- These rules reflect Section 6 of the Team Charter. If they differ, the charter governs; notify the AI Coordinator so this file can be corrected.

## Human review

The teammate submitting AI-assisted work is responsible for understanding and explaining it. Human review and the Definition of Done apply to AI-assisted changes just as to other contributions. Passing tests alone do not establish the correctness of compliance logic, decay calculations, or cost figures; obtain independent human verification and partner clarification where necessary. Do not invent regulatory rules or make claims of regulatory compliance without evidence.

The AI Coordinator maintains this file as the workflow or approved AI-use boundaries change. Consult the coordinator before using any tool with material whose approval status is unclear.
