## Document Control

- **Phase:** Survey (sprint zero), Iteration 1
- **Status:** Draft — governs the sprint zero; re-evaluated before each iteration
- **Milestone Target:** end-of-Survey milestone, not yet achieved

## Tailoring Overview

This document is the **delta** over the IARI DC baseline, not a restatement of it. The baseline already fixes the 26-role roster, the 10 disciplines with their canonical intensity matrix, the 16 CORE artifacts, the 6 OPTIONAL artifacts, the System Inventory of the sprint zero, and primary ownership. None of that is repeated or altered here. What follows is what OpenCATS changes.

### What this project is, as the process must see it

OpenCATS is a packaged, long-lived PHP/MariaDB applicant tracking system built for staffing agencies. Cuba Corp has taken over a fork and runs it in production for its own in-house hiring — 8 recruiters, ~60 hiring managers, ~250 hires and ~12,000 applications a year, with the careers page and CV uploads exposed to the internet. The project is therefore **a takeover and evolution of an existing system**, and the process is shaped by three facts:

1. **The system exists and is running.** What it does is recovered by reading it, not elicited from users. That is the sprint zero — Survey, then Excavation, then Consolidation — and it comes **before** the RUP phases. Inception plans changes to a system the team already understands; it does not discover the system.
2. **Recovery is authoritative input to design.** UCs come from entry points (`EP-NNN`) and risks from anomalies (`AN-NNN`) recorded in the System Inventory. A recovered element cites its anchor and needs no marker.
3. **The declared changes are few and consequential.** Automated retention and erasure, Microsoft Entra ID sign-in for employees, an audit trail of CV access. All three are changes to be worked from Inception on — they are not to be designed during recovery.

### The declared-change boundary

The stakeholder declared what changes after recovery. The process distinguishes the two bodies of work sharply, because conflating them is how a takeover project silently redesigns a live system:

- **Recovery (Survey, Excavation, Consolidation):** record the system as it is. No requirement, use case, component or table is invented; each cites `Source: <path>` / `EP-NNN` / `AN-NNN`. The Declared Scope is recorded but not refined before Inception.
- **Evolution (Inception onwards):** the declared changes are refined into UCs, NFRs and components, each tracing to a declared identifier.

```plantuml
@startuml
title OpenCATS — Development Case workflow: the sprint zero, then the active RUP disciplines
skinparam defaultFontSize 11

start
:Read `.iari/README.md`, the owner's `CONTRIBUTING.md`, `.editorconfig`, `composer.json`, `phpunit.xml.dist`, `docker/docker-compose.yml`;
:Assess the organization: 23-role working set, legacy PHP 8.4/8.5 + MariaDB, PHPUnit + Behat + Docker already in the tree;
:Record the tool references with their owning role — never their state;
:Record the DC deltas: business-process-led = false, real-time-system = false, OPTIONAL triggers, version policy;

partition "Survey — SBC (sprint zero)" {
  :Environment (High) — Process Engineer\nDevelopment Case · docs/CONTRIBUTING.md;
  :Discovery (Critical) — Software Archaeologist\nSystem Inventory;
  :Implementation (Low) — Integrator\nBuild the existing system;
  :Project Management (Medium) — Project Manager\nIteration Plan · Risk List;
  :Milestone review\nReviewer -> Management Reviewer -> Review Coordinator;
}

partition "Excavation — AR (sprint zero)" {
  :Environment (Low) — Process Engineer\nDevelopment Case refined against the recovered perimeter;
  :Requirements (High) — System Analyst\nVision · Use-Case Model (from EP-NNN) · Business Rules;
  :Analysis & Design (Critical) — Software Architect · Designer · Database Designer\nSAD · Design Model · Data Model;
  :Discovery (Critical) — Software Archaeologist\nSystem Inventory — anomalies, history, coverage;
  :Project Management (Medium) — Project Manager\nIteration Plan · Risk List;
}

partition "Consolidation — GHR (sprint zero)" {
  :Environment (Low) — Process Engineer\nDevelopment Case;
  :Requirements (High) — System Analyst\nUse-Case Model · Supplementary Specification;
  :Analysis & Design (Medium) — Software Architect · Designer · Database Designer\nSAD · Design Model · Data Model;
  :Discovery (Critical) — Software Archaeologist\nSystem Inventory closed;
  :Project Management (Medium) — Project Manager\nIteration Plan · Risk List;
}

partition "Inception — LCO" {
  :Environment (High) — Process Engineer\nDevelopment Case · Contribution Guide;
  :Requirements (Critical) — System Analyst\nVision · Use-Case Model · Supplementary Specification;
  :Project Management (High) — Project Manager\nProject Initiation;
  :Analysis & Design (Medium) — Software Architect\nCandidate Architecture;
  :Implementation (Medium) — Integrator\nBuild environment setup;
  :Test (Low) · Deployment (Low) · CM (Medium)\nTest Manager · Deployment Manager · Configuration Manager · Change Control Manager\nTest Evaluation Summary · Change Request;
}

partition "Elaboration — LCA / Construction — IOC / Transition — PR" {
  :Elaboration: Requirements High · Analysis & Design Critical · Implementation Medium · Test Medium\nUI Prototype · Architectural Proof-of-Concept · Deployment Model enter here;
  :Construction: Implementation Critical · Test Critical · Analysis & Design High\nImplementation Model · Test Evaluation Summary · User Documentation;
  :Transition: Deployment Critical · Test High\nRelease Notes · User Documentation final · Acceptance Test;
  :Milestone review of each phase\nReviewer -> Business Reviewer -> Management Reviewer -> Review Coordinator;
}

:Project Manager writes the Iteration Assessment;\nIntegrator merges the reviewed baseline when one exists;
:Process Engineer re-evaluates the DC before the next iteration starts;

stop
@enduml
```

### How the tailoring is assembled

```plantuml
@startuml
title OpenCATS — process configuration: from the RUP library to this project's Development Case
skinparam componentStyle rectangle
skinparam defaultFontSize 11

package "Process configuration" {
  [RUP Library] as RUP
  [IARI DC baseline\n26 roles · 10 disciplines\n16 CORE · 6 OPTIONAL · System Inventory\ncanonical intensity matrix] as BASE
  [OpenCATS Development Case\nTHIS DOCUMENT — deltas only] as PDC
}

package "Tailored result" {
  [IARI Development Process\ndefault iteration plan] as DEF
  [Iteration Plan — OpenCATS\nper phase, per iteration] as IP
  [docs/CONTRIBUTING.md\nchange · labels · conventions · review] as CG
}

package "OpenCATS deltas declared by this DC" {
  [D1 sprint zero\nSurvey · Excavation · Consolidation\nbefore Inception] as D1
  [D2 Business Modeling INACTIVE\nbusiness-process-led = false] as D2
  [D3 Capsule Designer INACTIVE\nreal-time-system = false] as D3
  [D4 six OPTIONAL triggers FIRED\nGlossary · Data Model · UI Prototype\nPoC · Deployment Model · Test Plan] as D4
  [D5 tool references\npath + owning role] as D5
  [D6 version policy\nPHP 8.4.27 · composer pins] as D6
  [D7 measurement policy\ntokens · agent time · human queue time] as D7
}

package "Consumers of the tailoring" {
  [23 active roles] as ROLES
  [Milestone reviews\nReviewer · Management Reviewer\nReview Coordinator] as REV
}

RUP --> BASE : instantiated by
BASE --> PDC : overridden by
DEF --> PDC : tailored by
PDC --> D1
PDC --> D2
PDC --> D3
PDC --> D4
PDC --> D5
PDC --> D6
PDC --> D7
PDC --> IP : instantiates
PDC --> CG : references guideline content
IP --> ROLES
REV --> IP : gates

note right of BASE
  The baseline is never redefined here:
  no role added or merged, no CORE omitted,
  no ownership reassigned, no intensity self-assigned.
end note

note bottom of CG
  Guideline content lives here, not in the DC.
  The owner's upstream CONTRIBUTING.md is evidence
  about the existing system, never a rule in force.
end note

@enduml
```

### Tailoring rationale — organization assessment findings

| Finding | Evidence in the delivery | Tailoring consequence |
|---|---|---|
| The system predates the team and is in production | 942-entry tree, `lib/` legacy classes, `modules/` UI, `src/OpenCATS/` partially modernised | Sprint zero first; recovery artifacts are authoritative input to design |
| One small AI-agent working set, not a large organisation | 26-role baseline, 23 triggered by this project | Process at the canonical level; no ceremony added on top of it |
| Tooling for build, test and deployment already exists in the tree | `composer.json`, `phpunit.xml.dist`, `test/behat.yml`, `docker/` | Referenced by path and owning role — never re-specified, never state-reported |
| Legacy risk concentrated in internet-facing surfaces | careers portal and CV upload modules | Security and data-protection NFRs are first-class in the Supplementary Specification; PoC trigger fired |
| A regulated data domain (GDPR, EU-only residency) | Retention 24 months, erasure within 30 days, CV access restricted | Glossary, Data Model and Test Plan triggers fired; erasure must be verifiable by HR without IT |
| The team has never maintained this code | Declared in the owner's brief | Recovery coverage matters more than recovery depth: every entry point recorded, anomalies prioritised |

## Disciplines and Intensity

All ten disciplines run at the **canonical matrix levels**, per the IARI DC baseline. No deviation is requested and none is granted.

**Inactive discipline — one delta:**

| Discipline | Status | Reason |
|---|---|---|
| Business Modeling | **INACTIVE** | `business-process-led = false`. The project takes over a packaged ATS and evolves it; the recruitment process is analysed as recovered software behaviour (entry points in the System Inventory), not modelled or redesigned as a business process. The Business Process Analyst stages of every phase do not run, and no business use-case model, business actors, business workers or business rules are produced. |

**Active disciplines — the sprint-zero ordering this project adds:**

| Order | Survey (SBC) | Excavation (AR) | Consolidation (GHR) |
|---|---|---|---|
| 1 | Environment — Development Case, contribution guide | Environment — Development Case refined | Environment — Development Case |
| 2 | Discovery — System Inventory: documentation, perimeter | Requirements — Vision, Use-Case Model from `EP-NNN`, business rules in the flows | Requirements — Use-Case Model, Supplementary Specification, Glossary |
| 3 | Implementation — build the existing system | Analysis & Design — SAD (components and connectors; mechanisms, technology, deployment), Design Model, Data Model | Analysis & Design — SAD (components; mechanisms, use-case view), Design Model, Data Model |
| 4 | Project Management — Risk List, Iteration Plan | Discovery — anomalies, history, coverage | Discovery — System Inventory closed |
| 5 | Milestone review | Project Management — Risk List, Iteration Plan | Project Management — Risk List, Iteration Plan |

Inception, Elaboration, Construction and Transition run the inherited process unchanged.

## Artifacts and Templates

CORE and OPTIONAL scope is the baseline's; this section records only what OpenCATS settles.

| Delta | Decision |
|---|---|
| Recovery writes into the CORE/OPTIONAL artifacts, not into a private document | Excavation writes the Software Architecture Document, Design Model and Data Model; Consolidation completes the Use-Case Model and Supplementary Specification. The System Inventory remains the evidence trail throughout the sprint zero and is not superseded by them. |
| Implementation Model is code in the SCM | Never upserted as a document. Produced by the Integrator and the Implementer. |
| Every recovered element cites its anchor | `Source: <path>` and lines for a recovered class, component, table or NFR; `EP-NNN` for a recovered use case; `AN-NNN` for a risk read from an anomaly. Only the declared changes carry `[DERIVED — from FR-NNN]` markers. |
| Vision carries the stakeholder's own go-live criteria | The four go-live conditions declared in `.iari/README.md` are acceptance criteria of this project, not restated as new ones. |
| Supplementary Specification is where cross-cutting mechanisms live | Authentication (Entra ID), CV-access authorisation, retention/erasure and the CV audit trail are NFR entries included by the use cases that depend on them — never use cases of their own. |
| No artifact templates are kept as repository files | Artifacts are persisted through the artifact tool in the canonical section skeleton; the repository holds deliverable documents and code, not blank templates. |

## Optional Artifact Triggers

All six OPTIONAL artifacts have their trigger **FIRED**. Each is a claim checked against the delivery facts:

| Optional artifact | Verdict | Trigger condition and why it holds |
|---|---|---|
| Glossary | FIRED | Specialist and regulated vocabulary requiring stakeholder-validated definitions: GDPR retention and erasure, DPO, data subject request, anonymisation, job order, pipeline, candidate, submission, hiring manager, consent. The Data Protection Officer must agree the meaning of "erased" and "anonymised". |
| Architectural Proof-of-Concept | FIRED | Elaboration phase, and at least one technical risk requiring empirical validation: a legacy internet-facing careers portal and CV upload, plus automated erasure across a relational schema with no migration framework that must be reversible-by-proof. Both are validated empirically, not argued. |
| Data Model | FIRED | Data-centric system, far beyond 10 entities, with data-migration in scope: `db/cats_schema.sql` plus `modules/install/scripts/` migrations, and a retention/erasure change that alters persisted data. |
| Deployment Model | FIRED | Elaboration phase, non-trivial multi-environment topology: Docker + nginx + MariaDB on the team's own Linux servers, a development/test stack distinct from production, EU-only residency, and a declared 2-hour clean-server restore requirement. |
| User-Interface Prototype | FIRED | UX-critical validation before implementation: roughly 60 hiring managers with low technical literacy must review a shortlist and leave feedback after a 15-minute walkthrough. That is a stakeholder-validated interaction design, not an implementation detail. |
| Test Plan | FIRED | Formal reporting obligations beyond per-iteration scope: GDPR erasure must be executed and verified by HR, the DPO approves how personal data is stored and erased, and there is a regulated restore test. This is auditable, contractual-style evidence, not iteration-local testing scope. |

No OPTIONAL artifact outside this list is produced. This set is re-evaluated every iteration; a Change Request can fire a new trigger, and no prior result is trusted without re-checking.

## Roles and Ownership

Primary ownership of every CORE and OPTIONAL artifact is the baseline's and is not changed.

**Roles outside this project's working set — three deltas:**

| Role | Status | Reason |
|---|---|---|
| BusinessProcessAnalyst | Not active | `business-process-led = false`. |
| BusinessReviewer | Not active | `business-process-led = false`: no business model exists for it to review. Inception, Elaboration and Construction milestone reviews run Reviewer → Management Reviewer → Review Coordinator. |
| CapsuleDesigner | Not active | `real-time-system = false`: no hard deadlines, no concurrent event-driven or reactive behaviour; the only asynchronous surface is the scheduled batch queue, which is design work, not capsule work. |

The remaining **23 roles** form the working set. The reviewer sequence of each phase follows the inherited process with the Business Reviewer stage omitted.

**Role-to-deliverable and role-to-tool relationships:**

```plantuml
@startuml
title OpenCATS — process configuration: roles, deliverables and tool references (Survey, iteration 1)
skinparam packageStyle rectangle
hide empty members
hide circle

package "Environment" {
  class "Process Engineer" as PE
  class "Development Case" as DC
  class "docs/CONTRIBUTING.md" as CG
}

package "Discovery — sprint zero" {
  class "Software Archaeologist" as SWA
  class "System Inventory" as SI
}

package "Requirements" {
  class "System Analyst" as SYSA
  class "Requirements Specifier" as RS
  class "Vision" as VIS
  class "Use-Case Model" as UCM
  class "Glossary" as GLO
  class "Supplementary Specification" as SUP
}

package "Analysis and Design" {
  class "Software Architect" as SA
  class "Designer" as DES
  class "Database Designer" as DBD
  class "User Interface Designer" as UID
  class "Software Architecture Document" as SAD
  class "Design Model" as DM
  class "Data Model" as DMODEL
  class "Architectural Proof-of-Concept" as POC
  class "User-Interface Prototype" as UIP
  class "Deployment Model" as DEPM
}

package "Implementation and Test" {
  class "Implementer" as IMPL
  class "Code Reviewer" as CRV
  class "Integrator" as INT
  class "Test Manager" as TM
  class "Test Designer" as TD
  class "Test Analyst" as TA
  class "Tester" as TESTER
  class "Implementation Model (in the SCM)" as IM
  class "Test Case" as TC
  class "Test Plan" as TP
  class "Test Evaluation Summary" as TES
}

package "Deployment" {
  class "Deployment Manager" as DEP
  class "Technical Writer" as TW
  class "Release Notes" as RN
  class "User Documentation" as UDOC
}

package "Project Management, CM and review" {
  class "Project Manager" as PM
  class "Configuration Manager" as CFM
  class "Change Control Manager" as CCM
  class "Reviewer" as REV
  class "Management Reviewer" as MREV
  class "Review Coordinator" as RC
  class "Iteration Plan" as IP
  class "Risk List" as RL
  class "Iteration Assessment" as IA
  class "Change Request" as CR
  class "Review Record" as RR
}

package "Tool references — path and owning role" {
  class ".github/workflows/ci.yml\n.github/workflows/pr-title-validation.yml" as T_CI
  class "phpunit.xml.dist\nsrc/OpenCATS/Tests/bootstrap.php" as T_UNIT
  class "test/behat.yml\ntest/features/" as T_BEHAT
  class "docker/docker-compose.yml\ndocker/docker-compose-test.yml\ndocker/php/Dockerfile" as T_DOCKER
  class ".editorconfig\ncomposer.json / composer.lock" as T_CONV
  class "db/cats_schema.sql\nmodules/install/scripts/" as T_SCHEMA
}

PE --> DC : produces
PE --> CG : produces

SWA --> SI : produces

SYSA --> VIS : produces
SYSA --> UCM : produces
SYSA --> GLO : produces
SYSA --> SUP : produces
RS --> SUP : produces
RS --> UIP : produces

SA --> SAD : produces
SA --> POC : produces
SA --> DEPM : produces
DES --> DM : produces
DBD --> DM : produces
DBD --> DMODEL : produces
UID --> DM : produces
UID --> UIP : produces
UID --> SUP : produces

IMPL --> IM : produces
CRV --> RR : produces
INT --> IM : produces

TM --> TES : produces
TM --> TP : produces
TD --> TC : produces
TA --> TC : produces
TESTER --> TC : produces

DEP --> DEPM : produces
DEP --> RN : produces
TW --> RN : produces
TW --> UDOC : produces

PM --> IP : produces
PM --> RL : produces
PM --> IA : produces
CCM --> CR : produces
REV --> RR : produces
MREV --> RR : produces

INT --> T_CI : owns
IMPL --> T_UNIT : owns
TD --> T_BEHAT : owns
DEP --> T_DOCKER : owns
IMPL --> T_CONV : owns
DBD --> T_SCHEMA : owns

note bottom of RC
  Review Coordinator: milestone gate only — no artifact.
end note

note bottom of CFM
  Configuration Manager: baselines held in the SCM — no artifact upsert.
end note

note right of T_CI
  Tool configurations are referenced by path
  and owning role. Their content and their state
  belong to the owning role, never to this document.
end note

note bottom of DMODEL
  Trigger-inactive roles — not in the working set:
  BusinessProcessAnalyst, BusinessReviewer, CapsuleDesigner
  (business-process-led = false, real-time-system = false)
end note

@enduml
```

**Collaboration obligations that keep the tailoring honest.** The DC states which artifacts are produced and by whom; the technical content of each discipline's guidelines belongs to the discipline's own expert and lives in `docs/CONTRIBUTING.md`, not here. Concretely: the Software Architect's mechanisms and the Design Model conventions are the Architect's and the Designer's to set; the DBA's migration and upgrade rules are the Database Designer's; the test conventions are the Test Designer's; the UI conventions are the UI Designer's. Where this DC and a discipline guideline disagree, the discipline expert's input is integrated into this DC rather than overridden by it.

## Guidelines and Procedures
### The project's contribution contract

The contract for how a change is requested, labelled, reviewed and merged in this repository is **`docs/CONTRIBUTING.md`**, published and kept by the Process Engineer. It is the single entry point for any role or person contributing here, and it holds over any other guide in the repository; its first line states that precedence.

The repository also carries the upstream contributor guide at its root, inherited with the fork. It is **evidence of how the system was worked on** — the upstream project's conventions, and the PHP versions and test tooling it targets — and it is not a rule in force for this project's roles. Where the two disagree, `docs/CONTRIBUTING.md` governs.

**Decision on the owner's guide, closed 2026-12-02.** Asked whether the upstream `CONTRIBUTING.md` at the repository root should stay exactly as written or gain a pointer to the project's contract, the stakeholder answered **"Yes"** to one line at its very top pointing contributors to `docs/CONTRIBUTING.md`, every word of the owner's own text unchanged beneath it. That decision stands: the root guide is never otherwise edited without the stakeholder's word, and this question is not asked again.

**What the contract covers, and what it does not.** Five parts: how a change is requested and the label set; where the branching and deployment rules are; test conventions; code conventions, each taken as written from the file that establishes it; and what a review checks. Discipline guideline content lives there, not in this document — the Software Architect's mechanisms, the Database Designer's migration rules, the Test Designer's test conventions and the UI Designer's conventions are those roles' to state, and this Development Case references their file rather than restating them.

### Tool references — path and owning role

These configurations are the owning roles' to write, configure and verify. This document records where they live and who owns them; their content and their state are not recorded here.

| Configuration | Path | Owning role |
|---|---|---|
| Continuous integration workflows | `.github/workflows/ci.yml`, `.github/workflows/pr-title-validation.yml` | Integrator |
| Unit and integration test runner | `phpunit.xml.dist`, `src/OpenCATS/Tests/bootstrap.php` | Implementer |
| Behavioural test suite | `test/behat.yml`, `test/features/`, `test/runAllTests.sh` | Test Designer |
| Local and test container stack | `docker/docker-compose.yml`, `docker/docker-compose-test.yml`, `docker/php/Dockerfile` | Deployment Manager |
| Editor and dependency conventions | `.editorconfig`, `composer.json`, `composer.lock` | Implementer |
| Schema and upgrade migrations | `db/cats_schema.sql`, `modules/install/scripts/` | Database Designer |

### Version policy

The enterprise version policy is anchored by the Software Architect in the Software Architecture Document and governs over the registry's latest release for every technical role.

| Target | Policy |
|---|---|
| PHP | 8.4.27 and 8.5.12 — new and changed code runs cleanly on both. Compatibility code for PHP 5.x, 7.x and older 8.x is not added and is removed where it is provably safe. |
| Deliberately pinned composer dependencies | A pinned dependency (`gregwar/captcha` at an exact version, `twbs/bootstrap`, `phpmailer/phpmailer`) is never bumped without first establishing why it is pinned. |
| MariaDB | Version to be resolved and recorded by the Software Architect against the production target; no version is invented by this document. |

### Measurement policy

Two quantities and only two are measured: **tokens consumed** and **elapsed time**, the latter kept apart as **agent time** and **time waiting for a human**. They are not added together, and no figure is converted into a human-team unit. This project's decisions on them:

| Quantity | Decision it enables | Read by |
|---|---|---|
| Tokens consumed per stage and per iteration | Whether the recovery surface is too wide — reading the same legacy modules repeatedly across phases is the dominant cost of a takeover, so a rising token spend at flat coverage means the perimeter is being re-read instead of recorded. Triggers narrowing the next iteration's recovery scope. | Process Engineer, Project Manager |
| Agent time per stage | Whether a discipline's stage is doing work the process does not need, which tailors the Development Case before the next iteration rather than after the phase. | Process Engineer, Project Manager |
| Human queue time at milestone gates | Whether a gate is waiting on a decision that is not worth a human's delay — an unanswered question escalates as a blocking process issue instead of accumulating silently. Ceiling of 14 days is a risk bound in the Risk List, never a plan estimate. | Project Manager, Review Coordinator |

No budget is declared for this project, so no budget box is imposed: measured spend is recorded, and scope is never cut or deferred to fit an estimate.

### Process support during the iteration

Process questions are answered within the iteration. A role blocked by an ambiguous guideline, a missing template or a malfunctioning tool escalates immediately rather than working around the process — a workaround adopted silently is a process defect that survives into the next phase.

### Process improvement loop

Every iteration closes with the Development Case re-examined against this iteration's evidence: findings from the Review Record, defects recorded as change requests, token and elapsed-time actuals, and what the roles reported as friction. Each change to this document traces to one of those, and an iteration with no such evidence leaves the Development Case as it stands — re-writing a process that is not failing is rework, not improvement.

