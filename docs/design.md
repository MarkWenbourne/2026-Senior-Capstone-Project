    # HazardTrack — Technical Design

**Project:** Radioactive Waste, Container Tracking, and Cost Analysis Expansion  
**Baseline:** End of Sprint 4, December 2026  
**Status:** Checkpoint 2 draft; reconcile against the final submitted commit before merging.

## 1. Overview and system context

HazardTrack extends OSU Environmental Health and Safety's existing waste management web application. The current increment adds Radiological as a fourth pickup request category alongside Chemical, Biological and Universal. Users submit and retrieve requests; technicians review and process them. Radiological labels, container lifecycle history and related workflows are future increments. Cost analysis is stretch scope. See [requirements](requirements.md) for acceptance criteria and [risks](risks.md) for the single risk register.

```mermaid
flowchart LR
    U[Waste generator] --> C[HazardTrack web client]
    T[EH&S technician] --> C
    C <-->|Sign-in| E[Microsoft Entra ID]
    C <-->|HTTPS JSON and session cookie| A[Express API]
    A -->|Token verification and profile| E
    A --> G[Microsoft Graph]
    A <-->|Read and write| D[(HazardTrack SQL Server)]
    A -->|Location lookups| F[(OSU AiM facilities database)]
```

Radiation Safety inventory is a proposed integration, not the existing AiM facilities connection. The latter provides campus, building and room lookups.

## 2. Current container architecture

| Component | Responsibility | Source location |
| --- | --- | --- |
| React / TypeScript client | Forms, navigation, request lists and details, label UI | `Client/` |
| React Router, TanStack Query | Navigation and request data fetching/caching | Client dependencies and pages |
| MSAL | Entra sign-in | Client authentication components |
| Node.js / Express | JSON REST endpoints, session and authorization checks | `Server/index.js` |
| Database module (`mssql`) | Parameterized request operations, lookup queries and transactions | `Server/modules/database.js` |
| SQL Server | Application records and reference data | `Server/migrations/` |
| Knex | Schema migration and seed tooling, not runtime query layer | `Server/knexfile.js`, `Server/seeds/` |
| Azure Pipelines | PR validation and deployment | Pipeline YAML and `templates/deploy-stage.yml` |

The client uses Create React App (`react-scripts` 5.0.1). The server is an ES module application. Configuration is supplied through environment variables; credentials must not be committed. See the [quickstart](../README.md) and inherited `Server/docs/database.md` for operational setup.

## 3. Interfaces and contracts

The API uses JSON over HTTP(S). Authenticated client calls include session credentials. The following contracts are based on the supplied endpoint documentation and route source; consult `Server/docs/endpoints.md` (verify its path in the repository) for the complete reference.

| Method and path | Access | Contract |
| --- | --- | --- |
| `GET /` | Public | Plain-text health response |
| `POST /signin` | Public | `{token, idToken}`; establishes session after verification |
| `GET /session` | Public | Current email, permission level and environment; 401 without session |
| `GET /signout` | Public | Destroys session |
| `GET /containers/{type}` | Signed in | `Containers` and `GlobalTypes`; category case-insensitive |
| `GET /campuses`, `/buildings?campus=...`, `/rooms?building=...` | Signed in | Location options from AiM |
| `POST /ticket/create` | Signed in | Creates request and pickup/replacement rows; 200 on success, 400 on invalid input or persistence failure |
| `GET /tickets/my` | Signed in | Requests belonging to session email |
| `GET /tickets/open`, `/tickets/closed` | Technician/admin | Open and completed/rejected request lists |
| `GET /tickets/open/containers` | Technician/admin | Container quantity totals grouped by category |
| `GET /ticket/{id}` | Signed in | Request metadata, `Pickups`, `Replacements`; ownership enforced for regular users |
| `POST /ticket/update/status/{id}` | Technician/admin | `{status, reason}`; reason optional at API boundary |
| `GET /labels`, `POST /labels/create` | Technician/admin | Existing chemical label list and creation |

### 3.1 Request creation (FR-01, FR-02)

Illustrative payload with synthetic location values (actual location selections come from AiM):

```json
{
  "Phone": "(555)555-0100",
  "Campus": "Example Campus",
  "Building": "Example Building",
  "Room": "101",
  "Location": "Example pickup location",
  "Category": "Radiological",
  "WasteContainers": [{"ContainerID": 1, "TypeID": 1, "Quantity": 2}],
  "ReplacementContainers": [{"ContainerID": 3, "Quantity": 1}]
}
```

`Category` must exactly match one of the four accepted values. Requestee name and email come from the session, not the payload. Pickup entries include container ID, type ID and quantity; replacement entries need container ID and quantity. The route checks presence of required fields and the category allowlist. Do not interpret this as comprehensive validation of quantities, identifiers or regulatory rules. The success response does not return the new identifier; the client refreshes the request list.

### 3.2 Request sequence (FR-02A)

```mermaid
sequenceDiagram
    actor U as Generator
    participant C as React client
    participant A as Express API
    participant D as SQL Server
    actor T as Technician
    U->>C: Select Radiological and container quantities
    C->>A: GET /containers/radiological
    A->>D: Read category lookup tables
    D-->>A: Container and waste type rows
    A-->>C: Lookup options
    U->>C: Submit request
    C->>A: POST /ticket/create
    A->>D: Transaction: request, pickups, replacements
    D-->>A: Commit or error
    A-->>C: HTTP 200 or 400
    C->>A: GET /tickets/my
    A-->>C: User request list
    T->>A: GET /tickets/open and GET /ticket/id
    A-->>T: Request details via client
    T->>A: POST /ticket/update/status/id
    A->>D: Update status and reason
    A-->>T: Result via client
```

Technician interactions in the diagram pass through the web client. `CreateTicket` performs the parent and child inserts in a SQL transaction and attempts rollback on failure. `GetTicketDetails` resolves container and type names using category-specific lookup tables; the Radiological path is reported working on staging. `MyRequestsPage` and `TechnicianRequestsPage` retrieve lists and details; `RequestTab` and `RequestDetails` present the category, status and container information. Completion and rejection update the existing request record. The request status is not an individual container lifecycle status.

```mermaid
stateDiagram-v2
    [*] --> Open
    Open --> Completed: Technician completes
    Open --> Rejected: Technician rejects
```

This diagram represents the verified UI workflow, not a claim that the API enforces every transition. The status route checks presence of status and delegates persistence to the database; inherited endpoint documentation mentions a deployed status trigger whose definition must be verified.

## 4. Data model

The following is a focused logical view of the existing request and label schema, not a complete database inventory.

```mermaid
erDiagram
    USER ||--o{ REQUEST : submits
    REQUEST ||--o{ REQUEST_PICKUP : contains
    REQUEST ||--o{ REQUEST_REPLACEMENT : contains
    RADIOLOGICAL_CONTAINER o|--o{ RADIOLOGICAL_TYPE : scopes
    USER ||--o{ LABEL : owns
    LABEL ||--o{ LABEL_CHEMICAL : contains
    LABEL ||--o{ LABEL_PICTOGRAM : contains
    REQUEST {
        uuid RequestID PK
        string Category
        string Status
        string RequesteeEmail FK
        string StatusReason
    }
    REQUEST_PICKUP {
        uuid RequestID PK,FK
        int ContainerID PK
        int TypeID PK
        int Quantity
    }
    REQUEST_REPLACEMENT {
        uuid RequestID PK,FK
        int ContainerID PK
        int Quantity
    }
    RADIOLOGICAL_CONTAINER {
        int ContainerID PK
        string Name
        int Replaceable
    }
    RADIOLOGICAL_TYPE {
        int TypeID PK
        string Name
        int ContainerID FK
    }
```

Diagram identifiers are normalized for readability; actual SQL names include `User`, `Request`, `Request_Pickup`, `Request_Replacement`, `RadiologicalContainer`, `RadiologicalType`, `Label`, `LabelChemical` and `LabelPictogram`.

- `Request` also stores date, requester name, campus, building, room, location, phone and year/sequence fields. Its category selects the appropriate lookup family.
- Pickup and replacement rows have composite primary keys and foreign keys to `Request`. Their lookup IDs are category-dependent; the initial migration does not define direct foreign keys from these rows to each category lookup table.
- `RadiologicalType.ContainerID` is nullable. All seven initial radiological types have null here and are global choices. All eight radiological containers are marked replaceable.
- The existing chemical label schema stores owner, signal word, location, chemical/concentration/PubChem references and pictogram codes. It does not establish the new radiological label schema or a label-to-request chain of custody.
- The inherited schema includes a `sessions` table for production session persistence.

### 4.1 Radiological migration

`20261127120000_add_radiological_category.js` widens `Request.Category` from `varchar(10)` to `varchar(20)`, creates the two lookup tables, and inserts reference rows with stable IDs. `RadiologicalType.Name` is `nvarchar(80)` to preserve the ≤ character. The same reference data is included in the local seed. Deployment runs migrations but not seeds, so required new reference rows must be included in migrations.

| Container ID | Implemented name |
| --- | --- |
| 1 | 55 Gallon Drum |
| 2 | 30 Gallon Drum |
| 3 | Short-Lived 2.5 Gallon Carboy |
| 4 | Long-Lived 2.5 Gallon |
| 5 | 4 Liter Carboy |
| 6 | Short-Lived 15 Gallon Drum |
| 7 | Long-Lived 15 Gallon Drum |
| 8 | Scin. Vials 15 Gallon Drum |

| Type ID | Implemented name |
| --- | --- |
| 1 | Long-Lived dry solid (half-life > 90 days) |
| 2 | Short-Lived dry solid (half-life ≤ 90 days) |
| 3 | Long-Lived aqueous (half-life > 90 days) |
| 4 | Short-Lived aqueous (Half-Life ≤ 90 days) |
| 5 | LSC Vials |
| 6 | Biological |
| 7 | Resin |

Container 4's name is reproduced from the migration; confirm whether the missing word Carboy is intentional. Half-life categories are reference labels, not implemented decay-in-storage calculations.

### 4.2 Schema consistency and migration safety

Staging contained a `Category_Constraint` not represented in the supplied migrations. It rejected Radiological requests despite the column expansion. The maintainer updated the constraint and staging submission subsequently worked. The long-term approach to constraint consistency remains undecided; production schema parity is not established. Do not edit applied migrations. Use a new reviewed migration for approved schema changes and verify both fresh and upgraded databases.

## 5. Authentication and authorization

The supplied server verifies the Entra ID token signature, issuer, audience and expiry, uses Microsoft Graph to obtain the user's profile, and establishes an Express session. Middleware checks session identity and technician/admin permission. Regular users may retrieve only their own request details; technicians/admins may retrieve any request. Production honors USER, TECHNICIAN and ADMIN roles; local and staging require the STAGING app role and initially grant ADMIN. A non-production role-switch endpoint supports exercising lower permission tiers; it is disabled in production. Production uses a SQL-backed session store; the supplied non-production configuration uses the default session store. CORS origins are configured by environment. These mechanisms are not a completed security or compliance audit.

## 6. Deployment and operational shape

```mermaid
flowchart TD
    B[Feature branch] --> P[Reviewed Azure DevOps PR]
    P --> V[PR Validation]
    V --> S[staging branch]
    S --> D[Staging deployment pipeline]
    D --> M[Install server dependencies and migrate DB]
    D --> C[Build and publish client]
    M --> R[Restart HazardTrackAPI Windows service]
    C --> W[Staging web application]
    R --> W
    N[main branch] --> Q[Production deployment pipeline]
```

- Repository: https://dev.azure.com/osu-dfa/HazardTrack/_git/HazardTrack
- Staging client: https://hazardtrack-staging.facilities.oregonstate.edu/
- Staging API: https://hazardtrack-api-staging.facilities.oregonstate.edu/
- `azure-pipelines-staging.yml` triggers on staging; `azure-pipelines.yml` configures production deployment on main. The shared deployment template installs dependencies, writes environment configuration, runs migrations, builds/publishes the client and restarts the API service. Production deployment of this increment is not claimed.
- Local development uses a Docker SQL Server instance, Server environment configuration and separate client/server processes. The local application database does not replicate AiM. The supplied database module connects to both pools; full local workflows therefore depend on authorized facilities access or an approved test substitute. Local/staging sign-in also requires an assigned Entra app role.
- The Fall walking skeleton is the radiological request workflow on staging. Confirm that staging is the course-approved deployment target and record the exact deployed commit before submission.

### Rollback approach (proposed; maintainer confirmation required)

For a faulty application change, stop further promotion, identify the last known-good revision, review a revert PR and redeploy through the authorized pipeline. Verify health and request workflows afterward. For schema changes, consult the maintainer, assess compatibility and backups, and prefer a corrective forward migration where existing data would make reversal unsafe. The radiological down migration narrows the category column and can fail when radiological records exist; do not run it on deployed data as a routine rollback. The operational rollback procedure has not been rehearsed or approved in this draft.

## 7. Verification and safety net

| Evidence | Status at Sprint 4 |
| --- | --- |
| RequestTab tests | 9 passed locally |
| RequestDetails tests | 11 passed locally |
| MyRequestsPage tests | 7 passed locally |
| TechnicianRequestsPage tests | 14 passed locally |
| Existing category regression | Reported passed |
| Local completion/rejection and persistence | Reported verified with synthetic database records |
| Staging request creation, display, completion/rejection | Reported verified after constraint correction |
| Lint, formatting, production client build | Reported passed for request display changes |
| PR validation and staging deployment | Reported passed |

The client uses Jest through `react-scripts` and React Testing Library. An unrelated `App.test.tsx` React Router module-resolution failure was observed in the full local suite; do not claim the full suite is green. The supplied PR Validation YAML runs server/client lint and formatting, client build and fresh database migration/seed checks, but contains no explicit Jest test command. The supplied server test script is a placeholder. Verify the current pipeline, add or repair a meaningful automated test gate as needed, and capture passing and deliberately failing CI evidence. See [contributing guide](../CONTRIBUTING.md) for review and merge requirements.

[PR #475](https://dev.azure.com/osu-dfa/HazardTrack/_git/HazardTrack/pullrequest/475): [Build 639](https://dev.azure.com/osu-dfa/HazardTrack/_build/results?buildId=639&view=results) passed 44 tests; [Build 640](https://dev.azure.com/osu-dfa/HazardTrack/_build/results?buildId=640&view=results) failed the sign-in click test as intended (43 passed, 1 failed); [Build 641](https://dev.azure.com/osu-dfa/HazardTrack/_build/results?buildId=641&view=results) restored 44 passing tests; [Build 642](https://dev.azure.com/osu-dfa/HazardTrack/_build/results?buildId=642&view=results) deployed staging successfully. Staging squash commit: `dd083f61d9dd86549e78d02b3412dfb0e415d0e9`. Experiment commits: implementation `6b2687ecff140b617fe90886f5596dda8dbfce0d`; intentional regression `71f7ae398dbbdb55713744978e983dd470fd1a30`; revert `0d93b775d9d38514595a7c31ea635f79410cdd9f`. Peer review was not recorded for this PR.

Request display implementation evidence: [PR 466](https://dev.azure.com/osu-dfa/HazardTrack/_git/HazardTrack/pullrequest/466). This PR was subsequently reverted and restored; link the final restoration PR and actual deployment run when available. A PR validation result alone is not evidence that Jest ran or that the final named commit passed CI.

## 8. Deferred design decisions

| Capability | Current design boundary / next decision |
| --- | --- |
| Radiological label creation (FR-03) | Reuse existing chemical label UI patterns; agree radiological storage, printable fields and validation. Aqueous-only chemical fields and LSC-specific fluid field are partner requirements, not implemented claims. |
| Label edits/history (FR-10A) | Decide version/history storage and authorization enforcement; creator edits until technician accepts scanned label; technician edits thereafter, including completed pickups. |
| Templates (FR-10B) | Decide template schema, ownership and which fields may be reused. |
| Scanning and acceptance (FR-10C) | Existing scanner component is not proof of persistent label attachment. Design request-label association, accept/reject/edit/delete semantics and completed pickup retrieval. |
| Container tracking (FR-06–FR-10) | Decide identifier, lifecycle transitions, dashboard and durable chain-of-custody records. Preserve historical evidence when corrections occur. |
| Inventory and decay-in-storage (FR-05/FR-05A) | Confirm partner-approved integration, handling rules and test cases before implementation. |
| Cost analysis (FR-11–FR-15) | Stretch scope; defer data model, rate sources, reporting and forecasting until core workflows are delivered. |

The planned container lifecycle is issued → filled → picked up → processed → stored → shipped. Allowed transitions and retention rules require partner approval. No automatic release eligibility or compliance certification is implied by the current request feature.

## 9. Open technical questions and checkpoint reconciliation

1. Confirm the current database module and frontend request components against the final commit. Supplied older snapshots of `database.js`, `RequestTab.tsx` and `RequestDetails.tsx` still lack Radiological branches/types, while later endpoint documentation and reported staging tests describe support. The exact final implementation has not been inspected here.
2. Confirm production/staging constraints and the maintainer's chosen schema consistency strategy, including inherited status triggers.
3. Confirm PR test execution, required branch policies, the full-suite compatibility fix, and passing CI on the submitted commit.
4. Confirm the agreed Fall deployment target, deployment commit and rollback procedure with the maintainer.
5. Confirm local clean-clone setup, facilities access/test substitutes, and authorized test accounts.
6. Confirm label storage and audit design, lifecycle rules, retention, routing and Radiation Safety integration scope before implementing those features.

## 10. References

- [Requirements](requirements.md), [Risk register](risks.md), [README](../README.md), [Contributing](../CONTRIBUTING.md).
- Inherited source: `Client/`, `Server/index.js`, `Server/modules/database.js`, `Server/modules/authenticated.js`, `Server/migrations/`, `Server/seeds/`, server database and endpoint documentation, and Azure pipeline YAML.
- Sprint 4 implementation and verification evidence; maintainer's staging constraint resolution.
