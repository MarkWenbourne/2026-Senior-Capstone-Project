# Risks

Last reviewed: 2026-12-05 (end of Sprint 4; ownership confirmed; outstanding external dates noted).

Objective: Extend HazardTrack for OSU EH&S radioactive-waste requests, labeling and container tracking. Cost analysis is a stretch goal. See [requirements](requirements.md) and [design](design.md).

## Ranking and review

Likelihood (L) and impact (I): High (H), Medium (M), Low (L). Rank by combined severity, prioritizing high-impact risks when ratings tie. Ratings describe remaining exposure, not measured probabilities. Owners coordinate mitigation; external authorities retain approval responsibilities. Original owners are retained; new owner assignments were confirmed on 2026-12-05. Ratings remain working estimates. Review each sprint and after incidents. Record actual external requests and dates; planned requests are not completed requests.

## Active risks (priority order)

| ID / category | L/I and rationale | Owner | Status and mitigation / trigger |
|---|---|---|---|
| R-6 Technical | H/H: deployed schema already differed from local schema | Mark | Open. Staging rejected radiological creation until maintainer updated Category_Constraint. Creation now verified; underlying drift remains. Coordinate migration/constraint policy with maintainer; compare approved schema metadata and test migrations. Trigger: schema mismatch or unexplained database rejection. |
| R-7 Technical | H/H: validation configuration lacks explicit client test execution | Noah | Open. Add PR test execution after resolving known App.test.tsx compatibility failure; demonstrate red and green CI on a safe branch. Trigger: PR validation passes without executing tests. |
| R-2 Business | M/H: incorrect regulatory or lifecycle rules could invalidate workflows | Noah | Partially mitigated. Partner clarified radiological fields, label editing and technician acceptance; decay, retention and full lifecycle rules still need confirmation. Validate before implementing regulated state transitions. Trigger: unapproved rules needed for next sprint. |
| R-9 Business | M/H: remaining requirements and limited sprint capacity | Mark | Open. Prioritize radiological labels and tracking; reserve cost analysis for stretch work. Confirm remaining scope with partner and review each sprint. Trigger: core work threatens agreed delivery milestones. |
| R-10 Technical | M/H: recovery procedure not confirmed | Eduardo | Open. Obtain maintainer-approved rollback and backup/recovery guidance; use reviewed revert PR for suitable code-only changes, not automatic database rollback. Trigger: deployment failure or irreversible migration. |
| R-13 Team | M/H: minimum reviewer policy disabled on both live branches | Noah | Open. Follow inherited PR template and require non-author review manually; request enforced reviewer policy with maintainer approval. Trigger occurred: PR #475 merged without a recorded peer reviewer. |
| R-14 Team | M/H: checkpoint rubric references default branch while development uses staging | Mark | Open. Confirm grading target with instructors and agreed deployment target with partner. Do not release to production merely for grading. Trigger: checkpoint evidence cannot be tied to accepted branch/commit. |
| R-8 Technical | H/M: local AiM facilities database unavailable without authorized credentials | Eduardo | Open. Use synthetic local data for isolated tests and authorized staging for end-to-end verification; do not copy real records into local tests. Trigger: workflow depends on campus/building/room lookup. |
| R-3 Business | L/H: staging exists, production approval and release timing not confirmed | Addison | Partially mitigated. Staging deployment verified; confirm accepted checkpoint target and any production approvals. Trigger: release requires unconfirmed authorization. |
| R-4 Technical | M/M: inventory interface and access unproven | Eduardo | Open. Confirm whether FR-05 remains in scope, interface and approved sample data. Adapter or CSV fallback only if partner approves. Trigger: inventory-dependent work scheduled without approved interface. |
| R-12 Team | H/L: Azure Boards migration currently blocked by permissions | Mark | Blocked. Continue using existing GitHub board; permissions requested; await response and migrate only after approval. Trigger: board traceability lost or duplicate work records appear. |
| R-11 Technical | L/M: possible infrastructure audit could temporarily restrict staging | Eduardo | Monitoring. Maintainer reported possible audit after suspected automated probing; no confirmed compromise or expected downtime. Follow maintainer notices; reschedule staging verification if access changes. Trigger: notified restriction or outage. |

## External prerequisites and request log

| Related risk | Prerequisite / authority | Requester and date | Status / next action |
|---|---|---|---|
| R-1 | Repository access / partner, instructors, IT | Mark; Week 4 (original register) | Granted 2026-10-30; exact request date unknown. |
| R-2, R-9 | Regulatory rules and remaining scope / project partner | Noah; Week 4 (original register); requirements clarification meeting held 2026-11-09; later meeting request date/requester unknown | Partial clarification received; confirm outstanding rules and scope. |
| R-3, R-14 | Hosting/release authorization and checkpoint target / maintainer, partner, instructors | Addison (R-3), Mark (R-14); actual hosting request dates unknown; checkpoint target not yet discussed | Staging operational; seek explicit target confirmation. |
| R-4 | Inventory access and approved sample data / partner or Radiation Safety | Eduardo (owner); original planned start 2026-11-15; no known access request | Confirm scope and request only approved access if needed. |
| R-6 | Deployed constraint consistency / maintainer | Mark; issue discovered 2026-12-02; exact contact date unknown | Maintainer fixed staging constraint and is considering migration tracking or loosening deployed constraints. Await decision. |
| R-8 | STAGING Entra role and AiM access / maintainer | Actual requester/date to confirm; Eduardo coordinates | Staging access used successfully; local AiM credentials not established. Confirm whether additional access is necessary. |
| R-10 | Official recovery procedure / maintainer | Eduardo proposed; not yet confirmed as requested | Request guidance before production release. |
| R-11 | Infrastructure audit and access notices / maintainer | Maintainer initiated discussion in Sprint 4; exact date to confirm | Monitor; no additional access requested. |
| R-12 | Azure Boards permissions / project administrator | Mark contacted maintainer on November 30th, and again on December 10th | Response pending as of 2026-12-05; continue GitHub board until authorized. |
| R-13 | Reviewer branch-policy changes / maintainer | Noah; actual request/date not confirmed | Request enforced non-author review. R-7 client CI gap resolved. |

## Closed risks

| ID / category | Original rank | Owner | Resolution |
|---|---|---|---|
| R-1 Technical | H/H | Mark | Inherited repository access granted through Azure DevOps; team integrated radiological requests and deployed to staging. Access granted 2026-10-30. |
| R-5 Team | M/M | Mark | Closed 2026-12-05: all four members have successfully run HazardTrack locally and contributed through Azure DevOps PRs. Clean-clone verification remains a separate checkpoint task. |
| R-7 Technical | H/H | Noah | Closed 2026-12-05: [PR #475](https://dev.azure.com/osu-dfa/HazardTrack/_git/HazardTrack/pullrequest/475): [Build 639](https://dev.azure.com/osu-dfa/HazardTrack/_build/results?buildId=639&view=results) passed 44 tests; [Build 640](https://dev.azure.com/osu-dfa/HazardTrack/_build/results?buildId=640&view=results) failed the sign-in click test as intended (43 passed, 1 failed); [Build 641](https://dev.azure.com/osu-dfa/HazardTrack/_build/results?buildId=641&view=results) restored 44 passing tests; [Build 642](https://dev.azure.com/osu-dfa/HazardTrack/_build/results?buildId=642&view=results) deployed staging successfully. Staging squash commit: `dd083f61d9dd86549e78d02b3412dfb0e415d0e9`. Server automated test coverage remains limited; reopen if client test execution is removed or bypassed. |
