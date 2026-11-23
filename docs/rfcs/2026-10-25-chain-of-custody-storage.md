# RFC: Chain-of-Custody Record Storage for HazardTrack

| Field | Value |
| --- | --- |
| Author | Mark Wenbourne |
| Date | 2026-11-20 |
| Status | Proposed |
| Decision Date | TBD |
| Deciders | HazardTrack development team and project partner, as appropriate |
| Superseded By | N/A |

## Problem and Context

HazardTrack is a waste-management application being expanded by OSU software engineering capstone team for Environmental Health and Safety (EH&S). Planned features include radiological pickup requests, labeling, and container tracking. EH&S needs to know each container's current status and reconstruct custody changes through stages such as issued, filled, picked up, processed, stored, and shipped. A dashboard showing only the latest status cannot establish who made a change, when it happened, or why.

This RFC decides how to store current container state and historical custody transitions. The choice affects database schema, update logic, audit retrieval, and future migrations. Once real containers are processed, changing the storage model may require rewriting application code and migrating records; transitions never recorded cannot reliably be recovered later.

When the first draft was written, the team lacked access to the inherited codebase. Access has since been granted through Azure DevOps. Inspection shows a Node.js/Express backend, Microsoft SQL Server, and Knex migrations. The existing `Request` table stores current request status, and `Database.UpdateTicketStatus()` changes that status directly. The reviewed baseline schema contains no dedicated individual-container custody-history table. Request statuses such as Open, Completed, and Rejected are not equivalent to a container's physical lifecycle.

The partner has confirmed eight radiological container *types*, but the number of physical containers and transition frequency remain unknown. The distinction matters: eight selectable types do not imply only eight records to track. A single type may represent many containers over time. Each physical container therefore needs a persistent identifier that remains stable as its status and location change. The team needs a history strategy before implementing lifecycle updates. Otherwise, new workflows could create permanent gaps in audit records.

## Options

### Option A: Current-State Storage Only

Keep one record per container with its latest status, location, and update timestamp. Each transition overwrites the prior values. This is simple, inexpensive to store, and efficient for dashboards; it resembles the existing request-status approach.

Its weakness is lost history. A container marked Stored would not reveal who picked it up or when. This option is reasonable for a short-lived prototype with synthetic data, or if an independently verified system already captures every required custody event. Without that external history, it cannot meet the final requirement.

### Option B: Event Sourcing

Record each transition as an authoritative event containing container ID, event type, actor, timestamp, previous and new status, and relevant context. Current status is reconstructed from events or maintained as a projection. Fowler describes this approach as representing changes through stored events [1]. It supports historical reconstruction and multiple downstream views.

Costs include event ordering, concurrent writes, duplicate detection, correction policies, schema evolution, and projection maintenance. It would be appropriate if HazardTrack already used event sourcing or several systems needed independent views of one event stream. The reviewed backend does not demonstrate that architecture, so adopting it would be a significant redesign.

### Option C: Hybrid Current State and Append-Only History

Maintain a current-state container record alongside a separate history table. Each successful custody transition updates current state and inserts one history entry in the same SQL Server transaction. Entries identify the container, actor, timestamp, previous and new status, and relevant location or notes.

This preserves fast operational lookups and supports ordered audit retrieval without replaying an event stream. SQL Server transactions can commit or roll back related operations together [2]. The main cost is keeping current state and history consistent, including when concurrent updates or non-application database changes occur. This option fits a conventional relational system needing both dashboards and trustworthy history. It also supports a clear boundary between a pickup request and a physical container: multiple containers could be associated with one request without collapsing their individual histories into one request-level status. The precise relationship still requires schema design and partner confirmation.

### Option D: Do Nothing for Now

Keep the inherited design unchanged while confirming requirements and dependencies. This was justified before codebase access because an unknown existing audit mechanism might have made redesign unnecessary. It also avoids premature migrations.

Now that the codebase has been inspected, postponement carries greater risk: lifecycle features could be built without recording transitions. It remains reasonable only as time-boxed discovery. I should initiate a decision review within seven days of final submission; if partner input is unavailable, the team should document questions and set a new deadline before implementing custody transitions.

### Option E: Database-Level Audit Triggers

Use SQL Server triggers to insert history records when tracked status fields change. Unlike application-only logging, triggers can capture qualifying updates made through other database clients [3]. This is valuable if administrative scripts or multiple applications modify the same records.

However, triggers hide some behavior from application code, complicate debugging, and may not know which technician initiated a change. A database login is not necessarily the responsible human actor. For example, multiple technicians might use an application that connects through one service account. The trigger would need trustworthy session context or another mechanism to associate the change with the correct technician, and that context would need its own validation. Triggers also record changes without automatically determining whether they were authorized. This option is appropriate where database-level change capture is essential; it could supplement Option C rather than replace it.

## Analysis

**Performance.** Option A performs minimal work per update. Option B may need projections for responsive current-state queries. Option C adds a history insert while retaining direct status lookups. Option E adds trigger execution. HazardTrack needs responsive technician views, but container counts and update rates are unknown. Representative tests—not assumptions—must determine whether transition and history-query latency is acceptable.

**Complexity and maintainability.** Option A is easiest but loses essential information unless another audit mechanism exists. Option B offers flexibility at the cost of event semantics and projection management. Option C fits the existing relational database and can centralize transitions in a service. That aligns with the maintainers' requested refactor into routes, controllers, and services. Option E protects additional write paths but places important behavior in database triggers, increasing the knowledge needed to maintain the system.

**Integrity and concurrency.** Option C must update status and insert history atomically. A failure during either operation must roll back both. Concurrent technicians must not silently overwrite each other's transitions; conditional updates, suitable isolation, or another verified concurrency mechanism is needed. Direct database edits present a separate problem. Option E could record them, while permissions could instead prohibit them. Recording an unauthorized transition is not equivalent to preventing it.

**Security and auditability.** Each history entry needs enough context to support accountability. NIST recommends protecting and maintaining logs used for investigation [4]. “Append-only” application logic does not make records tamper-proof. Ordinary application credentials should lack permission to update or delete history; corrections should add explanatory entries. Privileged administrators may still be able to alter records, so stronger audit or export controls should be considered if the partner requires tamper evidence. Retention and access policies require partner approval.

**Cost and migration.** Option A has the lowest initial cost but risks expensive retrofitting. Option B imposes the greatest architectural change. Option C adds storage, indexes, and transaction logic without introducing another platform. Option E increases SQL Server-specific maintenance. Storage costs cannot yet be quantified. New schema changes should use new Knex migrations rather than rewriting the baseline. Existing request records must not be assigned invented historical transitions; unknown prior custody should remain explicitly unknown. A migration could create a clearly labeled initial observation of the current known state, but it should not present that observation as proof of earlier physical custody events. This distinction should appear in reports and audit exports.

Overall, Option C best balances the current relational architecture, efficient dashboards, and historical reconstruction. Option B would deserve reconsideration if the system becomes event-driven. Option E deserves further investigation if status changes outside application services are permitted.

## Recommendation and Verification Plan

I recommend **Option C: Hybrid Current State and Append-Only History**, subject to confirming required fields, retention, and whether database-level safeguards are necessary. This is a recommendation, not an accepted team decision. The following are proposed tests, not tests already passed:

1. **Requirements and schema review (before implementation):** Confirm lifecycle stages, actor identity, custody fields, corrections, and retention with EH&S. Review table relationships and migration effects.
2. **Atomicity (prototype):** For a successful transition, verify exactly one matching history entry. Force history insertion to fail and confirm neither write commits.
3. **Lifecycle rules (prototype):** Exercise valid transitions and reject invalid or unauthorized changes without altering state or generating misleading history.
4. **Concurrency (before merge):** Simulate simultaneous updates and retried requests. Check for stale-state overwrites and unintended duplicate events.
5. **Audit reconstruction (before merge):** Replay a known test sequence and compare retrieved actor, time, status, and location details with expected results.
6. **Bypass protection (before merge):** Attempt a direct database status change using an authorized test connection. It must be rejected or produce the required history; an unrecorded change fails.
7. **Append-only permissions (before merge):** Attempt history `UPDATE` and `DELETE` operations with application credentials. Both must fail. Verify corrections create new entries.
8. **Performance (before acceptance):** Measure transition, current-status lookup, and history retrieval times with representative data. Agree on thresholds before judging results.
9. **Migration and recovery (before deployment):** Apply migrations to a disposable database, check existing data, and rehearse approved recovery procedures.

The team should retain test output, sample histories, and migration evidence. Formal acceptance requires named deciders to approve the architecture; implementation acceptance additionally requires relevant tests to pass. The test data should include at least one complete lifecycle, one rejected transition, one retry, and one deliberately failed transaction. A reviewer should be able to trace each expected change from the test action to both the current-state record and the history query. If a bypass test fails, the team must choose whether to restrict database permissions, add trigger-based protection, or revise the recommendation before deployment.

## Constraints

**Architecture and schedule.** The design must work with the inherited SQL Server, Express, and Knex stack. Introducing a separate event platform would require additional justification and approval. The planned API refactor should preserve existing behavior while making custody operations easier to isolate and test.

**Confidentiality.** Records may contain employee identities, laboratory locations, and waste details. Use synthetic or partner-approved test data, restrict database access, and never commit credentials or confidential records. These limits rule out unapproved external audit services and require controlled access to history.

**Licensing and intellectual property.** The inherited code and dependencies are subject to university and partner terms. No new commercial service is required by Option C; any new dependency must have its license and approval checked before adoption.

**Regulation.** Potential requirements involve the Oregon Department of Environmental Quality (ORDEQ), Oregon Health Authority (OHA), and Nuclear Regulatory Commission (NRC). EH&S and Radiation Safety must determine which recordkeeping and retention rules apply. A history table alone does not establish compliance.

## Delegation and Validation

I used ChatGPT to help organize the RFC, compare approaches, and revise the writing and verification plan in response to peer feedback. AI did not implement custody storage, execute tests, or establish regulatory requirements. The new trigger option and bypass tests are proposals requiring human review.

The team now has Azure DevOps code access, a demonstrated pull-request workflow, passing PR validation for an earlier change, and a working staging deployment. These are real project safeguards, but they do not establish that this proposed storage design has passed tests. The reviewed `index.js`, `database.js`, and baseline migration support the description of the inherited architecture; they do not prove how future custody tracking will behave.

Before approving a migration, I will review the actual schema changes, personally inspect the atomicity and history-retrieval results, and confirm with teammates and the partner that the recorded fields answer real custody questions. These checkpoints matter because missing history cannot be reliably reconstructed after physical transfers occur. I will also compare the revised RFC against the peer feedback to ensure that the missing database-level alternative, direct-edit scenario, history protection, and decision deadline have all been addressed. Passing a general CI check is not sufficient evidence for a custody guarantee; the checks must specifically exercise the failure modes described here.

## Decision

**Proposed — November 22, 2026.** Option C is recommended but has not been formally accepted. I will initiate review within seven days of final submission. The team and partner, as appropriate, must confirm required fields, safeguards, and the selected option. Record the decision date, deciders, and chair when a decision occurs; if rejected or superseded, document the rationale and link the replacement RFC.

## References

[1] Fowler, Martin. “Event Sourcing.” https://martinfowler.com/eaaDev/EventSourcing.html

[2] Microsoft Learn. “Transactions (Transact-SQL).” https://learn.microsoft.com/en-us/sql/t-sql/language-elements/transactions-transact-sql

[3] Microsoft Learn. “CREATE TRIGGER (Transact-SQL).” https://learn.microsoft.com/en-us/sql/t-sql/statements/create-trigger-transact-sql

[4] National Institute of Standards and Technology. *Guide to Computer Security Log Management*, SP 800-92. https://doi.org/10.6028/NIST.SP.800-92
