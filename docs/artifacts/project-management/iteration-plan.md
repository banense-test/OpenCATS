## Document Control
- **Phase:** Survey (sprint zero), Iteration 1, Cycle 1
- **Status:** Draft — coarse roadmap + this iteration's fine plan. No spend figure is quoted: no phase of this project has closed, so no actual has been measured.
- **Milestone Target:** end-of-Survey milestone (SBC), not yet achieved
- **Owner:** Project Manager
- **Planning inputs:** System Inventory (entry points EP-001–EP-031, anomalies AN-001–AN-021, Priorities, Coverage); Development Case (Intensity matrix, OPTIONAL triggers, measurement policy); build status of run `46951665464`

## Iteration Objectives

### The project, as the delivery and the owner's brief declare it

OpenCATS is a packaged PHP/MariaDB applicant tracking system that Cuba Corp has taken over as a fork and runs in production for its own in-house hiring: 8 recruiters, about 60 hiring managers, about 250 hires and about 12,000 applications a year, with the careers portal and CV uploads on the internet (`Source: .iari/README.md`; System Inventory — Documentation, row `.iari/README.md`, Current). The work is a takeover and evolution of a running system, so its first task is to read what exists.

The owner's brief declares four go-live conditions — the primary users' posting-to-hire path, hiring managers' shortlist feedback after a walkthrough, a 2-hour clean-server restore by IT Operations without a developer, and the Data Protection Officer's approval of how personal data is stored and erased — the rules it holds (candidate data never leaves the EU; erasure within 30 days; anonymisation at 24 months; CV access restricted to the recruiter and the job order's hiring manager), and an out-of-scope list (`Source: .iari/README.md:19-43`).

**The changes the stakeholder wants.** Each is recorded here as the owner's wish and is worked from Inception on; none is an objective, a work item or an exit criterion of this iteration or of any sprint-zero phase:

| Change the stakeholder ordered | Recorded at | Carried to |
|---|---|---|
| Automated retention and erasure: erasure within 30 days, anonymisation at 24 months | System Inventory — Priorities, order 5; `.iari/README.md:20` | Inception |
| Microsoft Entra ID sign-in for employees | System Inventory — Priorities, order 6; `.iari/README.md:31` | Inception |
| An audit trail of CV access | System Inventory — Priorities, order 3; `.iari/README.md:27` | Inception |

### This iteration's objective

The perimeter of the existing system read, prioritized and confirmed — with the sampled and the unread areas declared rather than implied. The reading itself is the Software Archaeologist's; this iteration plans it, carries what it found, and brings the stakeholder's confirmation of the perimeter to the SBC gate.

The reading has delivered: 31 entry points, 21 anomalies, a 19-level priority order and a coverage table that names what was read, what was sampled and what was left unread. Its two consequences for the plan are that the build of the delivered tree does not pass its own suite (`ci-run-46951665464`), and that 48 of 77 `lib/` classes, 142 module files and the bodies of 48 test files were not read (System Inventory — Coverage).

## Plan and Milestones

### Coarse roadmap — the milestone sequence across the whole project

```plantuml
@startgantt
title OpenCATS — iteration sequence and human gates (unanchored: no start date, no calendar date)
skinparam defaultFontSize 10

[Survey — SBC\nEnvironment, Discovery, Implementation, Project Management] lasts 1 day
[SBC gate\nhuman queue time] lasts 1 day
[Excavation — AR\nSAD, Design Model, Data Model recovered] lasts 1 day
[AR gate\nhuman queue time] lasts 1 day
[Consolidation — GHR\nUse-Case Model, Supplementary Specification closed] lasts 1 day
[GHR gate\nhuman queue time] lasts 1 day
[Inception — LCO\nscope agreed, candidate architecture] lasts 1 day
[LCO gate\nhuman queue time] lasts 1 day
[Elaboration — LCA\narchitecture baseline, proof-of-concept] lasts 1 day
[LCA gate\nhuman queue time] lasts 1 day
[Construction — IOC\nworking software, tested] lasts 1 day
[IOC gate\nhuman queue time] lasts 1 day
[Transition — PR\ndeployed, accepted] lasts 1 day
[PR gate\nhuman queue time] lasts 1 day

[SBC gate\nhuman queue time] starts at [Survey — SBC\nEnvironment, Discovery, Implementation, Project Management]'s end
[Excavation — AR\nSAD, Design Model, Data Model recovered] starts at [SBC gate\nhuman queue time]'s end
[AR gate\nhuman queue time] starts at [Excavation — AR\nSAD, Design Model, Data Model recovered]'s end
[Consolidation — GHR\nUse-Case Model, Supplementary Specification closed] starts at [AR gate\nhuman queue time]'s end
[GHR gate\nhuman queue time] starts at [Consolidation — GHR\nUse-Case Model, Supplementary Specification closed]'s end
[Inception — LCO\nscope agreed, candidate architecture] starts at [GHR gate\nhuman queue time]'s end
[LCO gate\nhuman queue time] starts at [Inception — LCO\nscope agreed, candidate architecture]'s end
[Elaboration — LCA\narchitecture baseline, proof-of-concept] starts at [LCO gate\nhuman queue time]'s end
[LCA gate\nhuman queue time] starts at [Elaboration — LCA\narchitecture baseline, proof-of-concept]'s end
[Construction — IOC\nworking software, tested] starts at [LCA gate\nhuman queue time]'s end
[IOC gate\nhuman queue time] starts at [Construction — IOC\nworking software, tested]'s end
[Transition — PR\ndeployed, accepted] starts at [IOC gate\nhuman queue time]'s end
[PR gate\nhuman queue time] starts at [Transition — PR\ndeployed, accepted]'s end

[SBC gate\nhuman queue time] is colored in Salmon
[AR gate\nhuman queue time] is colored in Salmon
[GHR gate\nhuman queue time] is colored in Salmon
[LCO gate\nhuman queue time] is colored in Salmon
[LCA gate\nhuman queue time] is colored in Salmon
[IOC gate\nhuman queue time] is colored in Salmon
[PR gate\nhuman queue time] is colored in Salmon

legend bottom
  Bar length carries no meaning and no duration is asserted:
  no agent stretch of this project has produced a measured elapsed time yet,
  so none is quoted. The content is the SEQUENCE and the gate positions.
  The plan carries no start date and no calendar date.
  Agent stretches are quoted in tokens and measured elapsed time once a phase
  has closed; human gates in days of queue time, bound at a ceiling of 14 days
  in the Risk List (R026) and never forecast here.
  Survey is iteration 1 of the sprint zero. Excavation and Consolidation are
  sprint zero phases that follow it; Inception to Transition are the RUP phases.
endlegend
@endgantt
```

| Order | Phase | Milestone | Reviewers, in order | Exit condition of the phase |
|---|---|---|---|---|
| 1 | Survey (sprint zero) | SBC — Stakeholder Baseline Commitment | Reviewer → Management Reviewer → Review Coordinator | The perimeter of the existing system is confirmed by the stakeholder at the milestone review and its priorities are ordered; the sampled and the unread areas are declared |
| 2 | Excavation (sprint zero) | AR — Architecture Review | Reviewer → Management Reviewer → Review Coordinator | The system's architecture, domain model and persistent data are recovered into the Software Architecture Document, Design Model and Data Model, with the System Inventory's anomalies, history and coverage deepened |
| 3 | Consolidation (sprint zero) | GHR — Gate: consolidated model reviewed | Reviewer → Management Reviewer → Review Coordinator | Every use case is recovered and the Supplementary Specification is closed; the System Inventory's coverage is closed |
| 4 | Inception | LCO — Lifecycle Objectives | Reviewer → Management Reviewer → Review Coordinator | Scope agreed against the declared changes, candidate architecture established, test and CM strategy set |
| 5 | Elaboration | LCA — Lifecycle Architecture | Reviewer → Management Reviewer → Review Coordinator | Architecture baseline built and validated by proof-of-concept |
| 6 | Construction | IOC — Initial Operational Capability | Reviewer → Management Reviewer → Review Coordinator | Working, tested software for the declared scope |
| 7 | Transition | PR — Product Release | Reviewer → Management Reviewer → Review Coordinator | Deployed and accepted against the owner's go-live conditions |

Survey is the first of three sprint-zero phases, one iteration each as this plan stands; a phase whose milestone review leaves findings open is re-planned from that Review Record, and that further iteration is the phase's next plan. The Business Reviewer stage is omitted from every review (Development Case — Roles and Ownership).

### Fine plan — this iteration

```plantuml
@startuml
title OpenCATS — Survey iteration 1: critical chain from iteration start to the SBC gate
skinparam defaultFontSize 10

|#EEEEEE|Human — stakeholder|
start
:answers the reading's questions\n(queue time not measured);
|Environment|
:Process Engineer — Development Case;
:Process Engineer — Contribution Guide (docs/CONTRIBUTING.md);
|Discovery|
:Software Archaeologist — System Inventory: Documentation;
:Software Archaeologist — System Inventory: Perimeter;
:Software Archaeologist — System Inventory: Anomalies and Priorities;
|#EEEEEE|Human — stakeholder|
:answers the CV egress, CV URL and feed questions\n(queue time not measured);
|Implementation|
:Integrator — build the existing system\nrun 46951665464, failure;
|Project Management|
:Project Manager — Risk List, 26 risks scored and classified;
:Project Manager — Iteration Plan;
|Milestone review|
:Reviewer;
:Management Reviewer;
:Review Coordinator — SBC verdict;
|#EEEEEE|Human — stakeholder|
:SBC gate: confirms the perimeter, sanctions or holds\n(human queue time, ceiling 14 days, then the process suspends);
stop

legend bottom
  Eight sequential agent stretches reach the gate: Environment 2,
  Discovery 3, Implementation 1, Project Management 2.
  No spend figure is quoted anywhere in this plan: no phase of this
  project has closed, so no actual has been measured and none is invented.
  The build is a work item of this iteration; its failure is recorded,
  not repaired — no stage of the sprint zero changes the system.
endlegend
@enduml
```

| Order | Discipline (intensity) | Work item — the stage as the Development Case runs it | Owner | Produces | Depends on |
|---|---|---|---|---|---|
| 1 | Environment (High) | Development Case | Process Engineer | Development Case | — |
| 2 | Environment (High) | Contribution Guide | Process Engineer | `docs/CONTRIBUTING.md` (in the repository, never upserted) | 1 |
| 3 | Discovery (Critical) | System Inventory — Documentation | Software Archaeologist | System Inventory | 1 |
| 4 | Discovery (Critical) | System Inventory — Perimeter | Software Archaeologist | System Inventory | 3 |
| 5 | Discovery (Critical) | System Inventory — Anomalies and Priorities | Software Archaeologist | System Inventory | 4 |
| 6 | Implementation (Low) | Build the Existing System | Integrator | — (a build in the SCM: run `46951665464`) | 4 |
| 7 | Project Management (Medium) | Risk List | Project Manager | Risk List | 5, 6 |
| 8 | Project Management (Medium) | Iteration Plan | Project Manager | Iteration Plan | 5, 6, 7 |
| 9 | Milestone review (SBC) | Reviewer · Management Reviewer · Review Coordinator | Reviewer, Management Reviewer, Review Coordinator | Review Record | 2, 5, 6, 8 |
| 10 | Human gate (SBC) | The stakeholder confirms the perimeter and sanctions or holds | Stakeholder | — | 9 |

**No work item carries a size.** This system measures two quantities and only two — tokens and elapsed time — and neither exists for this iteration until it closes. No token budget is declared for this project, so no box is imposed and nothing in this plan is deferred or cut to fit an estimate. The plan is ordered; its cost is recorded when measured, never forecast.

**The build outcome.** The Integrator's declared build is `.github/workflows/ci.yml`, run `46951665464` on commit `88a94807`, status failure: 192 of 193 Behat scenarios passed and `features/calendar-xss.feature:42` failed at `:58`. That failure is carried as risk R022; no work item of this iteration repairs it, because no stage of the sprint zero changes the system.

### The upcoming phase in detail — Excavation (AR)

The stages the Development Case runs in Excavation, over the areas in the order of the System Inventory's Priorities. Each stage names the opportunity it uses, by its Documentation row, or the HIGH or SIGNIFICANT risk it reduces, by identifier. The phases after Excavation are the milestone sequence above, no more.

| Order | Discipline (intensity) | Stage as the Development Case runs it | Owner | What the process says it produces | Areas (System Inventory — Priorities order) | Opportunity used, or risk reduced |
|---|---|---|---|---|---|---|
| 1 | Environment (Low) | Development Case | Process Engineer | Contribution Guide (`docs/CONTRIBUTING.md`), Development Case | — | Opportunity: Documentation row `docs/CONTRIBUTING.md` — Current; its CV-authorisation and EU-residency review checks are the contract the recovery is reviewed against |
| 2 | Requirements (High) | Vision | System Analyst | Vision | 1 careers portal; 2 candidate, job order and pipeline core | Opportunity: Documentation row `.iari/README.md` — Current; its named populations, volumes and four go-live conditions bound the Vision |
| 2 | Requirements (High) | Use-Case Model | System Analyst | Use-Case Model | 1, 2, 16, 11, 7 — the areas with entry points carrying recoverable behaviour | Reduces R024 (Significant): this is the stage the Risk List names as its avoid |
| 2 | Requirements (High) | Business Rules in the Use-Case Flows | System Analyst | Use-Case Model | 2, 6 — pipeline status transitions and the access ladder | Opportunity: Documentation row `docs/security/idor-assessment.md` — Current; it records the ACLs already judged (`pipelines.editRating`, `joborders.hidden`, `candidates.edit`/`.delete`, `contacts.editActivity`) |
| 3 | Analysis & Design (Critical) | Software Architecture Document — Components and Connectors | Software Architect | Software Architecture Document | 5 persistence; 17 presentation toolkit; 18 entity layer | Reduces R011 (High) — the structural weight that prices every change |
| 3 | Analysis & Design (Critical) | Software Architecture Document — Mechanisms, Technology and Deployment | Software Architect | Software Architecture Document | 1, 3, 6, 9 — the internet-facing and access surfaces | Reduces R003 (High) and R005 (High); opportunity: the stakeholder answers of 2026-12-03 recorded at System Inventory — Perimeter (nginx serves production; plain-text CV egress) |
| 3 | Analysis & Design (Critical) | Design Model — Domain Model | Designer | Design Model | 2, 5, 16 | Reduces R024 (Significant) |
| 3 | Analysis & Design (Critical) | Design Model — Packages and Classes | Designer | Design Model | 2, 5, 7, 10, 17 | Opportunity: Documentation row `docs/chart-migration.md` — Current; its deletion manifest and data contracts name the chart classes that survive |
| 3 | Analysis & Design (Critical) | Persistent Data — Entities, Keys and Associations | Database Designer | Data Model, Design Model | 5 persistence (`db/cats_schema.sql`, 40 tables) | Opportunity: Data Model trigger fired (Development Case); reduces R013 (Significant) — deletion does not reliably remove what it is asked to remove |
| 3 | Analysis & Design (Critical) | Persistent Data — Enforced Rules | Database Designer | Data Model, Design Model | 5, 13 | Reduces R003 (High) and R018 (High) — nothing currently tests what the schema enforces |
| 4 | Discovery (Critical) | System Inventory — Anomalies | Software Archaeologist | System Inventory | 1, 3, 4, 14, 15 | Reduces R001 (High) and R014 (High) |
| 4 | Discovery (Critical) | System Inventory — History and Coverage | Software Archaeologist | System Inventory | 12, 14, 15, 18, 19 | Reduces R001 (High) and R018 (High); opportunity: Documentation row `README-testing.md` — Current; it names the two-database test topology the coverage is measured against |
| 5 | Project Management (Medium) | Risk List | Project Manager | Risk List | — | Carries R022 (High, the failing build) and R025 (High, the unestablished SOAP-extension fact) into the strategy Inception gives them |
| 5 | Project Management (Medium) | Iteration Plan | Project Manager | Iteration Plan | — | Plans Consolidation as the milestone sequence above, in detail when Excavation closes |

## Resources
### Roles at work in this iteration

| Role | Discipline | Stage run this iteration | Artifact or output |
|---|---|---|---|
| Process Engineer | Environment | Development Case; Contribution Guide | Development Case; `docs/CONTRIBUTING.md` |
| Software Archaeologist | Discovery | System Inventory — Documentation, Perimeter, Anomalies and Priorities | System Inventory |
| Integrator | Implementation | Build the Existing System | The build in the SCM — run `46951665464` |
| Project Manager | Project Management | Risk List; Iteration Plan | Risk List; Iteration Plan |
| Reviewer, Management Reviewer, Review Coordinator | Milestone review | SBC review, in that order | Review Record; the milestone verdict |
| Stakeholder | Human gate | Confirms the perimeter at the SBC review | — |

Three roles of the 26-role baseline are outside this project's working set: BusinessProcessAnalyst and BusinessReviewer (Business Modeling inactive, `business-process-led = false`) and CapsuleDesigner (`real-time-system = false`) — Development Case, Roles and Ownership. No role is added or merged.

Twenty-three of the twenty-six risks of the Risk List have their cause in the existing system and carry `decided from Inception` in place of a strategy; the SBC review weighs them. One, R024, is avoided by the Excavation stages above; R023 and R026 are accepted inside the Project Manager's authority. The register requests no acceptance grant from the stakeholder this iteration.

### Opportunities — what the first contact found that helps

| Opportunity | What it gives the plan | Source row |
|---|---|---|
| `docs/CONTRIBUTING.md` — the fork's change contract, with its CV-authorisation and EU-residency review checks | The review criteria for every change from Inception on, already written and current | Documentation, row `docs/CONTRIBUTING.md` — Current |
| `docs/security/idor-assessment.md` — the authorization assessment and its fixes | The ACLs already judged and the guards already added, so access recovery starts from a written position | Documentation, row `docs/security/idor-assessment.md` — Current |
| `docs/career-portal-authentication.md` — the candidate authentication contract | The careers-portal login, CAPTCHA and session-rotation behaviour, verified against the code it describes | Documentation, row `docs/career-portal-authentication.md` — Current |
| `docs/chart-migration.md` — the chart migration audit with its deletion manifest and data contracts | Which chart endpoints are live and which are gone, and the contracts behind each | Documentation, row `docs/chart-migration.md` — Current |
| `README-testing.md` — the two-database test topology | A reproducible test environment, and the baseline against which coverage gaps are measured | Documentation, row `README-testing.md` — Current |
| `.iari/README.md` — the owner's brief | Its populations, volumes, four go-live conditions and declared rules bound what the recovery must record | Documentation, row `.iari/README.md` — Current |
| `src/OpenCATS/Tests/` and `test/features/` — 48 test files, 7,803 lines; 34 feature files | The strongest available evidence of expected behaviour where nothing is documented; 193 Behat scenarios run in CI | Documentation row `README-testing.md` (test topology); System Inventory — Coverage, row `src/OpenCATS/` |
| `src/OpenCATS/Entity/` — PSR-4 repositories for Company and JobOrder | Two entities already modelled in a modern style, a worked example for the recovered domain model | System Inventory — Components, row "Modernised entity layer" |
| `docker/` and `.github/workflows/ci.yml` — the container stack and CI pipeline | The delivered tree is buildable and its suite runs; the failure in `ci-run-46951665464` is the suite telling the truth | System Inventory — Technology and Size, rows `docker/` and `.github/` |
| The stakeholder's four answers of 2026-12-02 and 2026-12-03 | Four facts the code alone could not settle — nginx serves production, the feed is maintained, nothing is disabled, and the CV egress consequence | System Inventory — Anomalies, rows AN-003, AN-004, AN-005, AN-016 |

Every opportunity above is anchored to a row of the System Inventory; none is asserted without one.

## Use Cases and Scenarios Addressed

**None.** Survey carries no use case: the sprint zero records the existing system before RUP begins, and use cases are recovered from the entry points `EP-001`–`EP-031` in Excavation, then completed in Consolidation. No use case, scenario or requirement is claimed, refined or deferred by this iteration.

## Evaluation Criteria

This iteration's exit criteria for the SBC milestone, as the phase and the owner's brief set them. None is invented here; each is anchored.

| Criterion | Passes when | Anchor |
|---|---|---|
| Perimeter confirmed by the stakeholder | At the SBC milestone review the stakeholder confirms the perimeter recorded for the existing system — its entry points, external actors, components and stores. The milestone review asks it; this plan does not | Survey phase rule; Review Coordinator's milestone gate |
| Priorities ordered | The System Inventory carries a priority order across the areas of the tree that a later iteration can plan from | System Inventory — Priorities |
| Sampled and unread areas declared | The System Inventory names what was read, what was sampled and what was left unread, with the reason, and no area is silently absent | System Inventory — Coverage |
| Every anomaly carried as a risk | Each of AN-001 to AN-021 appears in the Risk List, scored on the IARI scale, with a magnitude and a strategy or `decided from Inception` | Risk List — Risk Register (R001–R021) |
| What the first contact did not do is on the register | The build status and the limits of a static reading are recorded as risks, not left implicit | Risk List — R022, R023, R024, R025 |
| The upcoming phase is planned in detail | Excavation's stages, owners, produced artifacts and areas are named, each with its opportunity or the risk it reduces | This document — Plan and Milestones, "The upcoming phase in detail" |
| The milestone review is held | Reviewer → Management Reviewer → Review Coordinator, in that order, and the verdict recorded | Development Case — Roles and Ownership |

The decision to continue past SBC is the milestone's, not this plan's. Nothing in this document marks the iteration, the phase or the milestone as complete.
