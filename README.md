# HazardTrack

HazardTrack is a digital ticketing and tracking system designed to streamline the collection, labeling, and disposal process for hazardous waste materials at Oregon State University.

The app is two pieces: `Client/` (React) and `Server/` (Express + SQL Server), each with its own `package.json`.

## Capstone expansion (2026–2027)

The team is extending the existing application for OSU Environmental Health and Safety (EH&S). As of Sprint 4 (December 2026), radiological pickup requests support eight container types and seven waste types, with user and technician request displays. Creation, retrieval, completion and rejection have been verified on staging by the team. Radiological labels, label history/templates and container tracking are upcoming work; cost analysis is a stretch goal. See [requirements](docs/requirements.md) for scope and validation status.

- [Azure DevOps repository](https://dev.azure.com/osu-dfa/HazardTrack/_git/HazardTrack)
- [Staging application](https://hazardtrack-staging.facilities.oregonstate.edu/)

## Tech Stack

Familiarity with these will help when contributing:

**Client**
- [React](https://react.dev/) + [TypeScript](https://www.typescriptlang.org/), bootstrapped with [Create React App](https://create-react-app.dev/)
- [MUI](https://mui.com/) (Material UI) component library, styled with [Emotion](https://emotion.sh/)
- [React Router](https://reactrouter.com/) for client-side routing
- [TanStack Query](https://tanstack.com/query/latest) for server-state/data fetching
- [MSAL for React](https://github.com/AzureAD/microsoft-authentication-library-for-js) (`@azure/msal-react`) for Microsoft Entra sign-in

**Server**
- [Express](https://expressjs.com/) for the HTTP API
- [mssql](https://www.npmjs.com/package/mssql), the SQL Server driver the app queries through directly
- [Knex](https://knexjs.org/) for migrations/seeds only (see `Server/docs/database.md`) - not used as a query builder at runtime
- [jsonwebtoken](https://github.com/auth0/node-jsonwebtoken) / [jwks-rsa](https://github.com/auth0/node-jwks-rsa) for verifying Entra ID tokens

**Across both**
- [Docker](https://www.docker.com/) / Docker Compose for the local SQL Server
- [ESLint](https://eslint.org/) + [Prettier](https://prettier.io/) for linting/formatting
- [Azure DevOps](https://azure.microsoft.com/en-us/products/devops) for git hosting (Repos) and CI/CD (Pipelines)
- [Microsoft Entra ID](https://www.microsoft.com/en-us/security/business/identity-access/microsoft-entra-id) for authentication/authorization

## Prerequisites

- [Node.js](https://nodejs.org/)
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (for a local SQL Server - no separate database install needed)
- Git

## Getting Started

1. Clone the repository.
2. From the repo root, start a local SQL Server container:
   ```
   docker compose up -d
   ```
3. Set up the server:
   ```
   cd Server
   cp .env.example .env
   npm install
   npm run db:setup
   npm run dev
   ```
   `db:setup` creates the `HazardTrack` database, runs all migrations, and seeds reference data (container types, GHS pictograms, etc). See `Server/docs/database.md` for how that works and how to make schema changes later.
4. In a second terminal, set up the client:
   ```
   cd Client
   cp .env.example .env
   npm install
   npm start
   ```
5. Open http://localhost:3000 and sign in with an OSU Microsoft account.

On Windows PowerShell, use `Copy-Item .env.example .env` in place of `cp .env.example .env` if needed. Only copy the example when `.env` does not already exist. Review both configuration files before starting; never commit local `.env` files or credentials. Use only authorized local/test database settings for setup and seeding.

### What won't work out of the box

- **Signing in at all** requires a maintainer to grant the account the `STAGING` app role in Entra first - the tenant/client IDs in `.env.example` are enough to reach the sign-in screen, but Entra will reject any account without that role assignment.
- **Campus/building/room lookups** (part of the ticket-creation form) depend on OSU's AiM facilities database, which has no local equivalent. That part of the flow won't work without real `FAC_SQL_*` credentials from a maintainer.

Requests, existing labels and container/type catalogs use the local Docker database. The facilities lookup limitation prevents a complete local creation workflow without authorized external access. Use synthetic test data and the approved staging environment for end-to-end verification. Do not assume a successful local build establishes staging behavior.

## Tests and checks

Run these commands from the indicated package directory:

| Directory | Command | Purpose |
|---|---|---|
| Client | `npm test -- --watchAll=false` | Run client Jest tests once |
| Client | `npm run build` | Production client build |
| Client and Server (separately) | `npm run lint` | ESLint |
| Client and Server (separately) | `npm run format:check` | Prettier check |

For the Sprint 4 request display changes, run from `Client/`:

```sh
npm test -- --watchAll=false --runInBand RequestDetails RequestTab MyRequestsPage TechnicianRequestsPage
```

The four targeted suites passed 41 tests during Sprint 4. An unrelated `App.test.tsx` failure involving `react-router/dom` was observed in the full suite; recheck on the current commit. Do not report the full suite as passing based on targeted results.

## CI/CD and deployment

Azure Pipelines runs PR Validation (`azure-pipelines-validate.yml`) for PRs into `staging` and `main`: lint, formatting, client build and a database migration/seed dry-run. The reviewed configuration does not explicitly run Jest; adding and verifying that gate is outstanding. See [CONTRIBUTING.md](CONTRIBUTING.md) for review and release expectations.

Merges into `staging` deploy to staging (`azure-pipelines-staging.yml`); merges into `main` deploy to production (`azure-pipelines.yml`). Do not merge into `main` without maintainer authorization. Deployment applies migrations; local seeds are not a deployed-data update mechanism. Add a new migration for required deployed reference data rather than editing an applied migration.

## Verify startup

Confirm the SQL Server container is running (`docker compose ps`), database setup completes, the server starts without unexpected errors, and the client renders at http://localhost:3000. With authorized Entra access, sign in and verify an appropriate request view. For the staging smoke test, create a synthetic radiological request, check user and technician views, and verify completion/rejection using separate requests. Record results and the tested commit. A fresh clean-clone run of these revised instructions remains to be recorded for the checkpoint.

## Where to go next

- `CONTRIBUTING.md` - branching, commit, and PR workflow.
- `Server/docs/` - API endpoints, environment variables, and database/migrations.
- [Requirements](docs/requirements.md) - scope and acceptance criteria.
- [Design](docs/design.md) - architecture and technical decisions.
- [Risks](docs/risks.md) - risks and dependencies.
- [AI guidance](AGENTS.md) - AI-assisted development and confidentiality.

Source control and PRs are in Azure DevOps; sprint planning remains on the existing GitHub project board until Azure Boards permissions are granted.

## Team

### 2026-2027

Noah Gregie (gregien@oregonstate.edu)

Mark Wenbourne (wenbourm@oregonstate.edu)

Addison Howard (howardad@oregonstate.edu)

Eduardo Juchem Balzan (juchembe@oregonstate.edu)

### 2025-2026

Luke Mahar (maharl@oregonstate.edu)

Ethan Hardey (hardeye@oregonstate.edu)

Charlie Cuellar (cuellarc@oregonstate.edu)

Adam Danielson (danieada@oregonstate.edu)
