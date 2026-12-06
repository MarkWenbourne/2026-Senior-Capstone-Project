# Hazard Track - Requirements

**Project:** Hazard Track: Radioactive Waste, Container Tracking, and Cost Analysis Expansion  
**Team:** Mark Wenbourne, Noah Gregie, Addison Howard, Eduardo Juchem Balzan  
**Status:** Sprint 4 baseline - staging verified; remaining scope subject to partner validation  
**Last Updated:** 2026-12-05

## 1. Problem Statement

Oregon State University's Environmental Health and Safety (EH&S) staff and waste generators need reliable ways to request radioactive-waste pickups, identify and track waste containers, and understand waste management costs. The Hazard Track expansion is intended to address these needs by adding radioactive-waste request workflows, container lifecycle and chain-of-custody tracking, and cost reporting capabilities (strech goal) to the existing application. These needs are identified in the capstone project description and initial team planning; the team has verified the radiological pickup workflow on staging but has not established baseline performance measurements. The goal is to improve record accuracy, operational visibility, and reporting while supporting applicable safety and compliance requirements.

## 2. Requirements Status and Prioritization

This document distinguishes current functionality from planned expansion. Unless explicitly marked implemented, requirements below are planned or unverified for this expansion.

Requirements are prioritized using the MoSCoW method:

- **Must:** Essential to the intended functionality of the expansion.
- **Should:** Important to the project's goals but potentially deliverable after the core workflows.
- **Could:** Beneficial functionality that may be deferred if resources are limited.
- **Won't:** Outside the current planned scope.

Priorities describe the importance of functionality, not the order of implementation. Implementation order will be tracked on the team's GitHub Project Board.

Requirements also have a validation status:

- **Project Scope:** Identified in the provided project description, but detailed behavior still requires partner validation.
- **Assumed:** Proposed by the team and not yet confirmed by the project partner.
- **Confirmed:** Explicitly validated by the project partner or an appropriate user.

Partner discussions confirmed the radiological container selections and label workflow details recorded below. Other original requirements remain subject to validation. Validation status is distinct from implementation status.

Acceptance criteria describe expected behavior. Local Jest tests and manual staging checks provide evidence for implemented request displays; CI test execution must be verified separately. The GitHub project board remains in use pending Azure Boards permissions.

## 3. Functional Requirements

### 3.1 Radioactive Waste Pickup Requests

#### FR-01: Submit Radioactive Waste Requests

**Priority:** Must — Request submission is the foundation of the radioactive-waste pickup workflow.  
**Status:** Project Scope — implemented; valid submission and retrieval verified on staging. Negative cases require separate evidence.

The system shall allow authorized users to submit radioactive-waste pickup requests.

**Acceptance Criteria:**
- Given a completed request containing all required information, submission succeeds and creates a retrievable request record.
- Given a request missing required information, submission is rejected with an explanation.
- A submitted request can be retrieved using its assigned identifier.

**Verification:** Manual staging submission and retrieval; automated submission coverage not established.

#### FR-02: Capture Radioactive Waste Information

**Priority:** Must  
**Status:** Confirmed for pickup selections; implemented and staging verified. Detailed radiological information belongs to the planned label workflow (FR-03); shielding requirements remain open.

The pickup request shall support the Radiological category, waste type, pickup container and quantity, and replacement container and quantity. All eight container options are available for both pickup and replacement.

| Container options (current lookup names) | Waste types |
| --- | --- |
| 55 Gallon Drum | Long-Lived dry solid (half-life > 90 days) |
| 30 Gallon Drum | Short-Lived dry solid (half-life ≤ 90 days) |
| Short-Lived 2.5 Gallon Carboy | Long-Lived aqueous (half-life > 90 days) |
| Long-Lived 2.5 Gallon | Short-Lived aqueous (half-life ≤ 90 days) |
| 4 Liter Carboy | LSC Vials |
| Short-Lived 15 Gallon Drum | Biological |
| Long-Lived 15 Gallon Drum | Resin |
| Scin. Vials 15 Gallon Drum | |

The columns are independent lists, not container-to-type mappings. Lookup data is versioned in migration `20261127120000_add_radiological_category.js`. Confirm whether the fourth container display name should include “Carboy”.

**Acceptance criteria:** Both container selectors expose the eight options; the waste type selector exposes the seven types; submitted selections and quantities are preserved and displayed correctly. Existing categories remain functional.

**Verification:** Manual staging checks and local request display tests (FR-02A).

#### FR-02A: View and Process Radiological Requests

**Priority:** Must  
**Status:** Implemented; staging verified.

Users shall see their radiological requests in My Requests. Technicians shall see radiological requests in Open Requests and be able to complete or reject them.

**Acceptance criteria:** Category, waste type, pickup and replacement container details and quantities display correctly; completed and rejected requests appear in Closed Requests with the correct status and rejection reason where applicable. Existing Chemical, Biological and Universal displays continue to work.

**Verification:** 41 passing local Jest tests across RequestDetails, RequestTab, MyRequestsPage and TechnicianRequestsPage; manual staging checks for creation, display, completion, rejection and regression. [PR #466](https://dev.azure.com/osu-dfa/HazardTrack/_git/HazardTrack/pullrequest/466) records the display implementation; confirm the final restored merge and CI links before submission. The full client suite subsequently passed 44 tests in PR #475, including the original 41 request tests.

#### FR-03: Generate Radioactive Waste Labels

**Priority:** Must  
**Status:** Partner clarified; planned.

Radiological labels shall follow the existing chemical label layout with radiological information substituted, using the current paper form as the field reference.

**Acceptance criteria:**
- Capture waste description, approval/vial number, activity (µCi), isotope, and whether the stock vial was completely used, as applicable to the approved form.
- Show chemical name and concentration only for aqueous waste; hide them for other waste types.
- Require LSC Fluid Used for LSC Vials.
- Display and print saved labels with the approved radiological information and identification markings. Confirm the exact RAM symbol, date, generator and container identifier layout against the partner's form before acceptance.
- Validate required fields and preserve saved values on retrieval.

**Verification:** Planned field validation, persistence and printable-label acceptance tests; not yet implemented.

#### FR-04: Route Pickup Requests

**Priority:** Must - Pickup location determines the appropriate handling workflow.  
**Status:** Project Scope

The system shall distinguish between on-campus and remote-site radioactive-waste pickup requests.

**Acceptance Criteria:**
- Users can specify whether a pickup is on-campus or remote.
- Saved requests retain their location classification.
- Requests are assigned to the corresponding partner-approved workflow.
- The routing rules for each location category are documented before implementation.

**Verification:** Pending implementation or requirement-specific automated evidence.

#### FR-05: Radiation Safety Inventory Integration

**Priority:** Should - Integration reduces duplicated records and improves coordination with Radiation Safety.  
**Status:** Project Scope

The system shall support associating radioactive-waste requests with relevant Radiation Safety inventory information.

**Acceptance Criteria:**
- A radioactive-waste request can be associated with an appropriate inventory record.
- The association is preserved when the request is retrieved.
- Invalid or unavailable inventory references are handled without corrupting the request.
- The integration mechanism is approved by the project partner.

**CI Test:** TBD - Pending integration requirements.

#### FR-05A: Decay-in-Storage Handling

**Priority:** Must - Applicable radioactive-waste handling rules must be respected.  
**Status:** Project Scope

The system shall support partner-approved decay-in-storage rules for applicable radioactive waste.

**Acceptance Criteria:**
- Applicable waste records can be identified for decay-in-storage handling.
- The system applies the rules supplied or approved by Radiation Safety.
- Waste that does not meet the approved release or processing conditions is not incorrectly marked eligible.
- Rule behavior is verified using partner-approved test cases.

**CI Test:** TBD - Pending regulatory and partner clarification.

### 3.2 Internal Labeling and Container Tracking

#### FR-06: Unique Container Identification

**Priority:** Must — Every container must be distinguishable for tracking and recordkeeping.  
**Status:** Project Scope

The system shall assign each registered container a unique identifier that can be represented using a QR code or barcode.

**Acceptance Criteria:**
- Registering two different containers produces two different identifiers.
- Attempting to register a duplicate identifier is rejected.
- Entering or scanning an existing identifier retrieves the corresponding container.
- Entering an unknown identifier does not return an unrelated container.

**Verification:** Pending implementation or requirement-specific automated evidence.

#### FR-07: Container Lifecycle Tracking

**Priority:** Must - Lifecycle tracking is a central objective of the expansion.  
**Status:** Project Scope

The system shall track containers through applicable lifecycle stages, including issued, filled, picked up, processed, stored, and shipped.

**Acceptance Criteria:**
- Each container has a retrievable current lifecycle status.
- Authorized users can update a container's status.
- Valid status changes are saved successfully.
- Invalid status transitions are rejected.
- Allowed transitions are documented and approved by the project partner before implementation.

**CI Test:** TBD - Pending codebase access and lifecycle validation.

#### FR-08: Container Status Dashboard

**Priority:** Must - EH&S staff need visibility into current container information.  
**Status:** Project Scope

The system shall provide authorized EH&S staff with a dashboard displaying current container statuses.

**Acceptance Criteria:**
- The dashboard displays registered containers and their current statuses.
- A container can be located using its identifier.
- A successfully saved status change is reflected when the dashboard data is refreshed.
- Users without appropriate permissions cannot access restricted information.

**Verification:** Pending implementation or requirement-specific automated evidence.

#### FR-09: Multiple Waste Type Support

**Priority:** Must - The expansion must support both hazardous and radioactive waste workflows.  
**Status:** Project Scope

The system shall support tracking containers associated with hazardous waste and radioactive waste.

**Acceptance Criteria:**
- Containers can be associated with the appropriate waste category.
- Category-specific information is preserved.
- Retrieving a container returns its correct waste category.
- Category-specific workflows follow partner-approved rules.

**Verification:** Pending implementation or requirement-specific automated evidence.

#### FR-10: Chain-of-Custody Records

**Priority:** Must - Historical records are necessary for traceability and audit support.  
**Status:** Project Scope

The system shall maintain a retrievable history of container handling and status changes.

**Acceptance Criteria:**
- A successful tracked action produces a historical record.
- Each record identifies the container, action, timestamp, and responsible user.
- Updating a container's current status does not erase earlier history.
- Authorized users can retrieve the recorded history of a container.
- Unauthorized users cannot alter historical records outside approved correction procedures.

**CI Test:** TBD - Pending codebase access and storage design.

#### FR-10A: Label Editing and History

**Priority:** Must - planned; partner clarified.

The creator can edit a label until a technician scans and accepts it into a pickup. Technicians can edit labels throughout the pickup cycle, including after completion. Changes shall retain retrievable edit history; the exact history schema and correction policy remain to be agreed.

**Acceptance criteria:** Creator edits are allowed before acceptance and denied afterward; technician edits remain available after acceptance and completion; edits preserve prior history and identify the actor and time under the approved audit policy.

#### FR-10B: Reusable Label Templates

**Priority:** Must - planned; partner clarified.

Users shall be able to save and load label templates for recurring laboratory waste.

**Acceptance criteria:** Saved templates can be retrieved and populate a new label; editing a new label does not silently alter an existing saved label. Template ownership and sharing rules remain open.

#### FR-10C: Technician Label Acceptance and Completed Pickup Access

**Priority:** Must - planned; partner clarified.

Technicians shall be able to scan labels into pickup requests, accept or reject scanned labels, and edit or delete incorrect or duplicate attachments according to the approved workflow. Labels remain viewable after pickup completion.

**Acceptance criteria:** Accepted labels are associated with the correct pickup; rejected labels are not treated as accepted; incorrect or duplicate associations can be corrected; completed pickups retain access to their labels. Confirm deletion versus unlinking semantics and audit retention before implementation.

### 3.3 Cost Tracking and Analysis

#### FR-11: Vendor Disposal Cost Tracking

**Priority:** Could - stretch goal; core request and labeling workflows take precedence.  
**Status:** Project Scope

The system shall record vendor disposal costs associated with waste records, including applicable weight, container, and waste category information.

**Acceptance Criteria:**
- Authorized users can enter a vendor disposal cost.
- Costs can be associated with the appropriate waste record.
- Retrieved cost records preserve their amounts and associations.
- Invalid cost inputs, such as negative amounts where not permitted, are rejected.

**Verification:** Pending implementation or requirement-specific automated evidence.

#### FR-12: Internal Labor Cost Tracking

**Priority:** Could - stretch goal; core request and labeling workflows take precedence.  
**Status:** Project Scope

The system shall support recording labor time and calculating internal handling costs using approved rates.

**Acceptance Criteria:**
- Authorized users can record labor time associated with waste handling.
- The system calculates cost using the approved labor rate and recorded time.
- Calculated results match independently verified sample calculations.
- The calculation method and rate source are documented.

**CI Test:** TBD - Pending cost model validation.

#### FR-13: Cost Trend Analysis

**Priority:** Could - stretch goal; core request and labeling workflows take precedence.  
**Status:** Project Scope

The system shall provide cost summaries grouped by department, waste type, and fiscal quarter.

**Acceptance Criteria:**
- Users can select a supported grouping.
- Cost totals match the underlying records in a representative test dataset.
- Records outside the selected reporting period are excluded.
- Empty reporting periods are handled without displaying misleading totals.

**Verification:** Pending implementation or requirement-specific automated evidence.

#### FR-14: Cost Forecasting

**Priority:** Could - stretch goal; core request and labeling workflows take precedence.  
**Status:** Project Scope

The system shall support forecasting future waste management costs using available historical data.

**Acceptance Criteria:**
- Authorized users can request a forecast for a supported reporting period.
- Forecast calculations follow a documented method.
- Results identify the reporting period and assumptions used.
- Insufficient historical data is handled explicitly rather than presented as a reliable forecast.

**CI Test:** TBD - Pending forecasting method approval.

#### FR-15: Exportable Reports

**Priority:** Could - stretch goal; core request and labeling workflows take precedence.  
**Status:** Project Scope

The system shall allow authorized users to export waste management and cost reports.

**Acceptance Criteria:**
- Users can export a report using a partner-approved format.
- Exported records match the selected report filters.
- Report totals match the underlying data.
- Users without appropriate permissions cannot export restricted information.

**CI Test:** TBD - Pending report format confirmation and test framework selection.

## 4. Non-Functional Requirements

The numerical thresholds below are proposed acceptance targets, not existing performance measurements or partner-approved commitments.

### NFR-01: Data Integrity

**Priority:** Must - Incorrect waste and container records could undermine safety and auditability.  
**Status:** Assumed

The system shall preserve record consistency during normal and failed operations.

**Proposed Acceptance Target:**
- In 100 automated test operations involving valid and invalid record updates, zero operations leave saved records in an inconsistent state.

**Verification:** Automated tests covering validation failures, interrupted updates, and record retrieval.

### NFR-02: Access Control

**Priority:** Must - Waste management information and restricted actions require appropriate authorization.  
**Status:** Assumed

The system shall enforce role-based or equivalent partner-approved access restrictions.

**Proposed Acceptance Target:**
- In the agreed authorization test suite, 100% of unauthorized attempts to perform restricted actions are rejected.

**Verification:** Automated permission tests for each defined user role.

### NFR-03: Audit Record Completeness

**Priority:** Must - Chain-of-custody history must remain traceable.  
**Status:** Assumed

The system shall record the required audit information for tracked container actions.

**Proposed Acceptance Target:**
- In 100 tested successful tracked actions, 100% produce records containing the container identifier, action, timestamp, and responsible user.

**Verification:** Automated tests comparing completed actions against saved audit records.

### NFR-04: Dashboard Performance

**Priority:** Should - EH&S staff need timely access to operational information.  
**Status:** Assumed

The container dashboard shall return usable results within a measurable response-time limit.

**Proposed Acceptance Target:**
- At least 95% of dashboard requests complete within 3 seconds using a representative test dataset and an agreed test environment.

**Verification:** Repeatable performance tests with documented dataset size and environment.

### NFR-05: Usability

**Priority:** Should - The system must be practical for staff performing routine workflows.  
**Status:** Assumed

Users shall be able to complete representative waste management tasks using the application interface.

**Proposed Acceptance Target:**
- At least 4 out of 5 representative users complete an agreed pickup-request or container-tracking task without developer assistance.

**Verification:** Observed usability testing with representative users and documented task definitions.

### NFR-06: Maintainability

**Priority:** Should - Future capstone teams and maintainers must be able to understand and extend the application.  
**Status:** Assumed

The expansion shall include documented setup procedures and automated checks for supported functionality.

**Proposed Acceptance Target:**
- A team member following the documented clean-clone setup can run the supported build and test commands successfully.
- All required automated checks pass before a change is considered ready for integration.

**Verification:** [PR #475](https://dev.azure.com/osu-dfa/HazardTrack/_git/HazardTrack/pullrequest/475): [Build 639](https://dev.azure.com/osu-dfa/HazardTrack/_build/results?buildId=639&view=results) passed 44 tests; [Build 640](https://dev.azure.com/osu-dfa/HazardTrack/_build/results?buildId=640&view=results) failed the sign-in click test as intended (43 passed, 1 failed); [Build 641](https://dev.azure.com/osu-dfa/HazardTrack/_build/results?buildId=641&view=results) restored 44 passing tests; [Build 642](https://dev.azure.com/osu-dfa/HazardTrack/_build/results?buildId=642&view=results) deployed staging successfully. Staging squash commit: `dd083f61d9dd86549e78d02b3412dfb0e415d0e9`. Clean-clone setup and final checkpoint commit verification remain pending. Peer review was not recorded for PR #475; see R-13 in the risk register.

### NFR-07: Reliability of Container Updates

**Priority:** Must - Failed updates must not produce misleading container statuses.  
**Status:** Assumed

Failed container status changes shall not leave the current status inconsistent with the recorded history.

**Proposed Acceptance Target:**
- Across 100 simulated failed or rejected container updates, zero leave conflicting current-state and historical records.

**Verification:** Automated failure-injection and consistency tests.

### NFR-08: Record Retention

**Priority:** Must - Applicable waste management records must remain available for required retention periods.  
**Status:** Project Scope

The system shall retain relevant waste and chain-of-custody records according to applicable, partner-approved retention rules.

**Acceptance Target:**
- 100% of records in the agreed retention test cases remain available for the required simulated retention periods.
- Records cannot be deleted before their applicable retention deadline through ordinary user workflows.

**Verification:** Automated retention-policy tests using approved retention rules and simulated dates.

**Note:** Specific retention periods remain unresolved and must be validated before implementation.

## 5. Constraints

### C-01: Inherited Codebase

The project must extend the existing Hazard Track application rather than assume a complete replacement.

The existing architecture, dependencies, tests, and deployment configuration must be reviewed before making implementation decisions.

### C-02: Access and External Services

The inherited repository is accessible through Azure DevOps. Access to staging requires authorized OSU Microsoft Entra application roles. The team does not control hosting or all project permissions; Azure Boards configuration access is pending. The separate Facilities database is not replicated locally, limiting some local end-to-end checks.

### C-03: Existing Technology and Infrastructure

The expansion uses the inherited React/TypeScript client, Node.js/Express API, SQL Server database, Knex migrations, and Azure Pipelines. Local SQL Server runs through Docker. Staging is maintained by OSU; production changes require authorization. Applied migrations must not be edited. A staging-only category constraint was corrected by the maintainer; long-term schema consistency remains unresolved.

### C-04: Data Security

Waste management records and user information must be handled according to the project partner's applicable security, privacy, and access-control policies.

Specific restrictions must be confirmed before production deployment or the use of real operational data.

### C-05: Academic Schedule and Resources

Development must be completed within the capstone schedule and available team resources.

Scope adjustments may be necessary if external dependencies remain blocked or core workflows require additional time.

## 6. Success Metrics

The following three metrics are proposed for partner validation. They measure representative end-to-end outcomes rather than claiming current performance.

### SM-01: Radioactive Waste Request Completion

**Target:** 100% of 10 representative valid radioactive-waste pickup requests can be submitted and retrieved with their required information preserved.

**Collection Method:** Execute a documented acceptance-test dataset and compare submitted values with retrieved records.

**Decision Rule:** Pass if all 10 requests are saved and retrieved correctly; otherwise, fail.

### SM-02: Container Traceability

**Target:** 100% of 10 representative container histories preserve the expected sequence of recorded lifecycle actions, with no missing required audit fields.

**Collection Method:** Perform documented container lifecycle scenarios and compare the resulting history with expected records.

**Decision Rule:** Pass if all 10 histories match the expected actions and required audit fields; otherwise, fail.

### SM-03: Cost Reporting Accuracy (stretch only)

**Target:** 100% of totals in 10 representative cost-reporting scenarios match independently calculated expected totals.

**Collection Method:** Use a known test dataset containing vendor costs, labor costs where applicable, departments, waste categories, and reporting periods.

**Decision Rule:** Pass if all 10 scenarios produce the expected totals; otherwise, fail.

**Validation Note:** These targets are proposed. The project partner must confirm that the scenarios and success thresholds reflect useful project outcomes.

## 7. Non-Goals

The following capabilities are currently considered outside the planned expansion, pending confirmation with the project partner:

- GPS-based real-time location tracking of waste containers.
- AI-generated waste management recommendations.

Cost tracking and forecasting are stretch goals rather than core release acceptance criteria. These exclusions help maintain focus on radioactive-waste requests, internal container tracking, and cost analysis. Any changes to scope should be documented and reviewed with the project partner.

## 8. Open Questions

Each open question has an accountable follow-up role and a target decision point. These are proposed assignments, not claims that the named parties have accepted responsibility.

| ID | Open Question | Follow-Up Owner | Target Decision Point |
| --- | --- | --- | --- |
| OQ-03 | How will the application integrate with Radiation Safety inventory? | Project partner; team follows up | Before FR-05 implementation |
| OQ-04 | What decay-in-storage rules must the system enforce? | Project partner / Radiation Safety; team follows up | Before FR-05A implementation |
| OQ-05 | What record retention periods apply to each waste category? | Project partner / compliance stakeholders; team follows up | Before retention implementation |
| OQ-06 | Which user roles may view, create, modify, or export records? | Project partner; team follows up | Before access-control implementation |
| OQ-07 | Which report export formats are required? | Project partner; team follows up | Before FR-15 implementation |
| OQ-08 | What forecasting method and historical data should be used? | Project partner; team follows up | Before FR-14 implementation |
| OQ-10 | What performance and availability targets are appropriate? | Project partner; team follows up | Before NFR targets are finalized |
| OQ-11 | Which lifecycle transitions are valid for each waste category? | Project partner / EH&S; team follows up | Before FR-07 implementation |
| OQ-12 | Which requirements belong in the first deliverable release? | Development team and project partner | Before finalizing the release scope |

| OQ-14 | Confirm final label layout, shielding requirements and exact field applicability against the paper form. | Project partner; team follows up | Before label acceptance |
| OQ-15 | Confirm template permissions, label deletion/unlinking semantics and edit-history retention. | Project partner; team follows up | Before related implementation |
| OQ-16 | Standardize database constraints across environments. | Maintainer; team follows up | Before production release |
| OQ-17 | Confirm staging is the agreed Fall deployment target and identify production release approvals. | Maintainer and course team | Repo Checkpoint 2 |

## 9. Requirements Validation and Traceability

The requirements in this document originate primarily from the provided capstone project description and the team's initial planning activities.

The team has completed user story mapping and identified major implementation decisions. These planning artifacts inform the proposed scope but do not substitute for direct validation with the project partner.

The following process will be used as the project progresses:

1. Review proposed requirements with the project partner or appropriate users.
2. Record confirmed requirements and revise assumptions that are incorrect.
3. Link implementation issues and Azure DevOps pull requests to their requirement IDs.
4. Associate completed functional requirements with named automated tests where applicable.
5. Update this document in the same pull request as changes that alter documented behavior.
6. Keep unresolved requirements and acceptance criteria visible until they are implemented and verified.

## 10. Current Project Status

At Sprint 4 closeout, the inherited application is accessible and the radiological pickup request slice is deployed to [staging](https://hazardtrack-staging.facilities.oregonstate.edu/). Manual staging verification covered request creation, user and technician displays, completion, rejection and existing waste categories. The request display changes passed 41 targeted local tests, lint, formatting and production build checks. Azure PR validation and staging deployment succeeded. PR #475 subsequently added the required client test job and demonstrated pass–fail–pass regression detection (see NFR-06).

Radiological label creation, label editing and history, templates, technician acceptance, and expanded container tracking remain planned. Inventory integration, routing, decay-in-storage and regulatory retention details require further partner clarification. Cost tracking and forecasting are stretch goals. Proposed success metrics and non-functional targets have not yet been measured against their full acceptance datasets.

## 11. References

- [OSU Capstone Project Requirements Guide](https://capstone.alexulbrich.com/guides/requirements/)
- Hazard Track: Radioactive Waste, Container Tracking, and Cost Analysis Expansion - provided project description.
- Team User Story Mapping - initial planning artifact.
- Team Hard-to-Reverse Decisions - initial planning artifact.
- Team Safety Net Audit - initial planning artifact.
