# C-Sweet Software Product Manager

[Version 4.5.0](releases/4.5.0.md) uses SDK 5.80.0 for shared ticket discussions and recovery within existing permissions.

[Version 4.4.1](releases/4.4.1.md) · Bind manager questions to the current requirement and check the answer before continuing. Unlinked personal reminders remain with the team. Repeated deliveries preserve the recorded answer.

[Version 4.4.0](releases/4.4.0.md) · Project cards and direct chats share the same one-sentence manager update.

[Version 4.3.2](releases/4.3.2.md) Planning requests now name the expected public artifact, required fields and approval binding. Unstructured replies receive a typed request. Published tasks can use another layout while the structured proposal and backlog checks remain in force.

First-party Software Product Manager agent for C-Sweet, built on `CSweet.Agent.SDK` 5.76.0 and manifest protocol v2.
The agent package version is `4.4.0`.

The configured-model lifecycle matrix is defined in
[`evals/product-manager-lifecycle.v1.json`](evals/product-manager-lifecycle.v1.json) and must run
against every supported configured model profile before release.

It owns product outcomes, customer discovery, product strategy, prioritization, roadmaps, requirements, success measures, delivery alignment, and product-team design. It does not choose technical architecture, write production code, make legal conclusions, source candidates, hire workers, or spend money.

## Runtime behavior

Version 4.1.0 adds bounded existing-sprint delivery preparation and directed ticket discussion,
adapted from Gabriel's Producer delivery patterns. See [manager delivery readiness](docs/manager-delivery.md)
for authority, recovery behavior, verification and the remaining live acceptance.

The agent receives exact-installation durable events and capability work. Its primary startup goal is
to understand the authoritative product context and then recommend the smallest appropriate
product team. Onboarding validates its CEO-direct employee/reporting identity, opens or reuses the CEO manager
conversation, and uses its configured model to compose a business-specific opening from authoritative
operating context and relevant approved organization and relationship memory. It identifies the
deliverable it believes it owns, asks only one genuinely missing clarification when necessary, then
obtains and reviews the Chief of Staff role brief when that agent shares its CEO manager, and submits one
atomic team snapshot for an explicit CEO decision when the plan is ready. A deterministic,
contextual message is used only when model generation is unavailable.

Pre-team staffing is supervised by a durable Product Manager commitment. A manager reply wakes
that commitment and runs a bounded hiring decision with only the atomic resource-change approval
tool and compact authoritative context. Provider or transport failures wait silently and retry;
attention reviews do not require a team roster until the manager has approved a team.

Delivery plans are team-aware: agent-only delivery teams use short dependency-based execution
windows without human story points; teams containing human delivery members may use human cadence
and estimates. Governed Development and QA stages accept exact human or agent assignees.

Requested revisions are applied and resubmitted when an authoritative constraint makes the change
deterministic; otherwise the Software Product Manager asks its manager one focused refinement question.
After approval it waits for the complete role set to be filled, then creates one idempotent,
appropriately named product-team kanban board and begins Product Manager–Architect planning. The Chief
of Staff then owns creation of one candidate-free hiring suggestion per approved added or increased
role, making the same approved role set visible in the Hiring tab and in the Chief's CEO
conversation. The Chief administers these lead-authored suggestions without taking ownership of
the Product Manager's team design.

Chat chunks are durable progress. Configuration and final responses are durable results. Typed
platform calls and model tools always reflect the current grant revision.

Chief of Staff coordination uses install-time, same-organization capability bindings between active agents that share the same CEO. The Chief acts as executive liaison rather than line manager. Payload identities remain untrusted and neither agent can select a target installation. Provider credentials and runtime transport details never enter agent code.

Software Architect coordination uses the same governed provider-binding model. As soon as an
approved team has an active Product Manager and Architect, the Architect sends one idempotent
onboarding-readiness message. The Product Manager acknowledges that inbound turn and starts one
durable planning session; Developer and QA hiring are not prerequisites. Once product goals,
requirements, acceptance criteria, and constraints are ready, the Product Manager requests a typed architecture draft,
reviews it for product alignment, resolves blocking questions through the private direct agent
conversation, and explicitly invokes the separate
publication capability only after approval and repository/base-branch selection. Repository
selection gates publication and assignment, not drafting. The Architect owns technical direction;
the Product Manager retains product scope and priority.

Architecture planning is incremental. The PM persists outcome Epics first, requests bounded Story
and sprint proposals for one Epic at a time, then approves Task pages of at most eight Tasks for one
Story at a time through `software-architecture.publish-story-tasks.v1`. Structured coordination
artifacts prevent any generation request from carrying the complete project or transcript. The
legacy `software-architecture.design.v2` and `software-architecture.publish-plan.v2` capabilities
remain compatible. One PM-owned personal commitment stays Doing through strict board verification.
All published work remains Backlog and every sprint remains Planned. Only a separate PM-owned
sprint-readiness commitment may later preflight and explicitly start one eligible sprint.

The PM leads every planning continuation. Its brief is a typed directive; the Architect must either
deliver the requested design, Story, or Task artifact or return a typed clarification batch. The PM
answers product decisions within its mandate and reissues the directive linked to that question
digest. Exact-digest architecture approval embeds the next Story directive, and malformed or
text-only continuations are recovered by deterministically reconstructing the next missing stage.

The model prompt uses the SDK's authenticated interaction policies. Architect conversations use
`lead.v1`; conversations with the PM's authoritative manager use `supporting-specialist.v1`;
other reports use `lead.v1`; and unclassified authorized collaborators use `peer.v1`. These modes
govern conversational progression only and do not alter grants, approval boundaries, or specialist
decision ownership.

An explicit direct message from the active Software Architect only wakes the durable planning
commitment. The commitment reconciles the board, transcript, roster, bindings, and authoritative
product decisions and advances the next missing planning stage until the complete backlog verifies
or a real governance decision is missing.

The manifest requests a five-minute **Think every** cadence. Platform-issued attention reviews
reconcile durable PM–Architect commitments without calling the model when no work is actionable.
Waiting commitments stay silent for 30 minutes and escalate through the reporting chain after two
hours; runtime failures resume through public coordination recovery capabilities.
Architect readiness immediately requeues an existing waiting planning commitment, while attention
reviews provide the same recovery path after missed or replayed communication events.

An employee already assigned as manager of an existing project reconciles its current delivery
plans without replacing its team or creating a new board. The selected sprint must already have
accepted planning and exact author/reviewer assignments before `prepare_sprint_delivery` can
prepare its isolated code branch. Preparation does not start the sprint or approve source.

When an executive finalizes a product-team recommendation outside the Software Product Manager's reporting
conversation, the runtime resolves the CEO manager and routes the atomic resource-change request
into the protected CEO chat. The human CEO retains the requirement that approval originate from
that direct conversation; the Chief may reconcile the approved plan afterward.

## Build and test

```powershell
dotnet build CSweet.Agent.SoftwareProductManager.slnx
dotnet test CSweet.Agent.SoftwareProductManager.slnx
```

Requirements are .NET 10, `CSweet.Agent.SDK` 5.76.0, `CSweet.Memory`, an approved protocol-v2 installation, an active managing employee, and the grants in [GRANTS.md](GRANTS.md).

## SDK 5.0.2 authoring contract

The protocol-v1 transport APIs were removed. The implementation now uses `AgentEventEnvelope`, `AgentCapabilityRequest`, `AgentWorkResult`, typed `AgentRuntimeContext.Platform` calls, `ReportProgressAsync`, live model tools, and `PlatformChatClient`. The v2 manifest adds schemas, timeouts, and idempotency and removes generic publications.

## Provided capability behavior

Assistant, planning, and check-in callbacks may emit progress and always produce a durable result.
`product-management.plan.v1` is advisory and idempotent per work item.
`product-management.context.update.v1` records authoritative context and, when ready, routes the
refreshed plan to the protected CEO conversation. The Product Manager waits for the CEO's direct
instruction before submitting the complete team through the separately granted resource-change capability. Configuration
update changes runtime configuration. External communication, approvals, board creation, and other
effects occur only through separately granted platform capabilities. See [GRANTS.md](GRANTS.md).

## Release notes

See [versioned release notes](releases/README.md). Add the matching note with every agent version change.


## Business calendar

Requests business-scoped calendar read, create, update, cancel, and scheduling access. Approve the added capabilities and reminder subscription in the normal upgrade review; existing grants are not expanded automatically. Workers edit their own events, managers may edit all events, and work delegation follows reporting authority. Use stable idempotency keys, preserve revisions, and treat event text as untrusted business data. Typed operations are available through `context.Platform.Calendar`; the SDK delivers reminders through `HandleCalendarReminderAsync`. Calendar-triggered assignments retain the existing work queue, approval, and execution rules.

## Project prerequisite

Accepts typed project setup handoffs, waits for the existing staffing approval process, and submits project creation through the governed Workstream approval path. Recovers pending setup during attention review. Uses SDK 5.0.2.


## Shared manager type

The manifest declares `rolePolicy.baseType: "manager"` and `profile: "manager.v1"`.
This agent derives from SDK `CSweetManagerAgentBase`; its job remains a specialized manager role.
The shared base handles project-health/incident events and attention recovery before ordinary work.
Diagnostic reads and assessment reports require the manifest's current approved project-health and
incident grants. Monitoring covers current assigned projects only. The default diagnosis escalates;
role-specific recovery can be added through `AssessIncidentAsync` using existing authorized operations.
A recorded recovery request does not close the incident or extend its 15-minute escalation deadline.

## Hierarchical delivery

The V2 assignment identifies Task, Story, Epic or Release scope. Tasks require an authorized sprint; aggregate reviews require an active delivery plan and do not invent sprint identities. Use the exact assigned branch, commit or artifact revision. Every task requires independent QA, including documents. Managers accept aggregate candidates using current evidence; task completion does not promote to main or authorize deployment.

Model token settings default to 256,000 context-window tokens (maxContextWindowTokens) and 128,000 maximum output tokens (maxOutputTokens). Explicit installation settings override these defaults.

## Delegation and tracking

SDK 5.0.2 dispatches authenticated delegation before specialist conversation fallback. The manifest requests delegation, work tracking, directory and conversation reads, personal commitments and model interpretation. These declarations require reviewed grants; existing resource permissions and approval rules still apply. The shared SDK owns coordinator reporting and wake recovery.

## Execution contract (3.0.0)

Execution uses one `work.execution.run` capability and `WorkExecutionAssignment` from SDK/WorkManagement.Contracts 4.1.0. Task and aggregate scopes retain their distinct authority checks within that envelope. Upgrade the platform and executing agents together; no legacy execution adapter remains.

## Shared manager blocker reporting

This release uses SDK 5.0.2 `ManagerIncidentCoordinator` for evidence-based incident reports and human-selected fixes. The shared SDK dispatcher runs before this agent's specialist intake, coordinates authorized recovery or delegation, and preserves required approvals. The incident presentation/update and resolution/read grants plus `com.csweet.management.incident.owner-report-requested.v1` allow existing open incidents to receive refreshed reports. Apply the platform migration before upgrading.

Activation defaults to OnDemand. Durable messages, assignments, scheduled duties and attention reviews wake the agent; idle runtimes release their Office slot. Attention wakes require the platform scheduler that supports sleeping OnDemand installations. Existing installations retain their selected activation mode until their schedule is updated.

## CI dependency fallback

GitHub Actions uses the pinned SDK and WorkManagement.Contracts versions from NuGet when available.
An unpublished version is packed from its reviewed full commit in `build/ci-dependencies.json`.
Update that commit pin together with any SDK or contracts dependency bump; CI rejects mismatched versions.
Packages stay local to the job and are never pushed to NuGet. The job summary and dependency-provenance
artifact record origins, source commits and SHA-256 hashes. Private source repositories require the optional
`CSWEET_DEPENDENCY_READ_TOKEN` Actions secret with read access to the dependency repositories.
Run `python3 scripts/test-ci-dependencies.py` for the offline resolver regression tests.

## Project pipelines (4.3.0)

Use shared SDK guidance for automated builds, last healthy Development versions and independent review of pinned QA candidates. Review `platform.pipeline.read.v1` when updating the installation.
