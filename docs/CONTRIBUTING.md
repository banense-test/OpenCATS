# Contributing to OpenCATS (Cuba Corp fork)

This repository is maintained by Cuba Corp as its in-house applicant tracking system.

## Working with IARI

For how a change is requested, labelled and reviewed in this repository, this file holds over any other guide in it.

### 1. How a change is requested, and with which labels

Every change to this repository — a defect, an enhancement, a refactoring, a new feature — is a **change request**, raised as an issue. No change is implemented before the change request is approved; the approval names the role or person that executes it.

A change request is classified on four independent axes, each as an issue label. Severity is declared by whoever raises the issue, from the consequence. Priority is assigned when the change request is triaged, from urgency — never copied from the severity. Nature and impact describe what the change is and how far it reaches; an architecturally impactful change is decided by the Software Architect before it is approved.

| Label | Means | Raised by | Read by |
|---|---|---|---|
| `change-request` | The issue is a change request. Every change request carries it. | Change Control Manager, Tester | Capsule Designer, Database Designer, Designer, Implementer, Process Engineer, Reviewer, Test Manager, Tester, Change Control Manager, Software Architect |
| `cr:new` | State of a change request: new. | Change Control Manager | nobody |
| `cr:logged` | State of a change request: logged, waiting for triage and for the decision. | Change Control Manager, Tester | Change Control Manager |
| `cr:approved` | State of a change request: approved. The role its `assigned:` label names executes it. | Change Control Manager | Capsule Designer, Database Designer, Designer, Implementer, Process Engineer, Change Control Manager |
| `cr:assigned` | State of a change request: assigned. | Change Control Manager | nobody |
| `cr:complete` | State of a change request: complete. The correction is verified and the issue is closed. | Change Control Manager | nobody |
| `cr:rejected` | State of a change request: rejected. The issue is closed. | Change Control Manager | nobody |
| `cr:hold` | State of a change request: on hold. | Change Control Manager | nobody |
| `cr:deferred-next-iteration` | State of a change request: deferred to the next iteration. | Change Control Manager | nobody |
| `cr:deferred-next-release` | State of a change request: deferred to the next release. The issue is closed. | Change Control Manager | nobody |
| `assigned:<role-kebab>` | The role that executes an approved change request, its name in kebab-case. | Change Control Manager | Capsule Designer, Database Designer, Designer, Implementer, Process Engineer |
| `severity:blocker` | Fatal: the product, its build or its integration cannot be used. | Tester, Configuration Manager, Integrator, Change Control Manager | Configuration Manager, Integrator |
| `severity:major` | A major function is not performed. | Tester, Change Control Manager | nobody |
| `severity:minor` | The function works; a minor annoyance. | Tester, Configuration Manager, Change Control Manager | nobody |
| `severity:trivial` | Cosmetic: no function is affected. | Tester, Change Control Manager | nobody |
| `priority:critical` | Urgent (resolve immediately). Holds the release. | Change Control Manager | Change Control Manager, Reviewer, Tester |
| `priority:high` | High. Holds the release. | Change Control Manager | Change Control Manager, Reviewer, Tester |
| `priority:medium` | Normal. Does not hold the release. | Change Control Manager | Change Control Manager |
| `priority:low` | Low. Does not hold the release. | Change Control Manager | Change Control Manager |
| `nature:defect` | Nature of the change: a defect. | Tester, Configuration Manager, Integrator, Change Control Manager, IARI | Reviewer, Test Manager, Tester, Implementer |
| `nature:enhancement` | Nature of the change: an enhancement. | Integrator, Change Control Manager | nobody |
| `nature:new-feature` | Nature of the change: a new feature. | Change Control Manager | nobody |
| `nature:refactoring` | Nature of the change: a refactoring. | Change Control Manager | nobody |
| `impact:architectural` | Impact of the change: architectural. The Software Architect decides on it before it is approved. | Change Control Manager | Change Control Manager |
| `impact:local` | Impact of the change: local. | Change Control Manager | nobody |
| `impact:cross-cutting` | Impact of the change: cross-cutting. | Change Control Manager | nobody |
| `needs-architect-review` | The change request is parked until the Software Architect decides on it. | Change Control Manager | Software Architect, Change Control Manager |
| `architect:concurs` | The Software Architect concurs with the change request parked for its decision. | Software Architect | Change Control Manager |
| `architect:rejects` | The Software Architect rejects the change request parked for its decision. | Software Architect | Change Control Manager |
| `ready-for-review` | On a branch: its work is handed off for code review. | Implementer | Code Reviewer, Integrator, Reviewer |
| `handoff:release-notes` | The issue is the release summary of an iteration, handed off for the Release Notes and the release tag. | Integrator | Configuration Manager |
| `iteration-close` | The issue is the closing summary of an iteration. | Integrator | nobody |
| `missing-approval` | Gate failure: the review has not approved. | Configuration Manager | nobody |
| `ci-broken-on-main` | Gate failure: the pipeline is red on the default branch. | Configuration Manager | nobody |
| `release-blocker` | The gate failure blocks the release baseline. | Configuration Manager | nobody |
| `naming-violation` | A branch name breaks the naming convention. | Configuration Manager | nobody |
| `integration-regression` | A merge left the integration line or the default branch red. | Integrator | nobody |
| `integration-blocked` | A pull request the Integrator could not merge. | Integrator | nobody |
| `missing-dependency` | An artifact the integration depends on is missing. | Integrator | nobody |
| `production-break` | A merged hotfix broke the default branch after the merge. | Integrator | nobody |
| `self-audit` | IARI's self-audit found that a role broke a process invariant. | IARI | IARI |
| `process-defect` | A defect of the process: a role broke one of its invariants. | IARI | nobody |

### 2. Branching and deployment

The branching strategy and the deployment strategy are not decided by this file: they are the Software Architecture Document's deployment view together with the configuration baselines the Configuration Manager holds, and the deployment procedure the Deployment Manager runs.

What every contributor needs from them:

- Work happens on a branch, never directly on the default branch; the Integrator merges reviewed work.
- The CI pipeline gate and the review approval gate both hold over a merge; a red pipeline on the default branch is the configuration gate's failure and blocks the release baseline.
- This system has a live production instance. Production deploys from a release baseline, never from an unreviewed branch.

### 3. Test conventions

The system carries two suites and both are used as the inherited guides specify:

- **PHPUnit** for isolated/unit behaviour, and integration tests for database/application integration — `phpunit.xml.dist` defines the `UnitTests` and `IntegrationTests` suites; run with `./vendor/bin/phpunit --testsuite UnitTests`.
- **Behat** for user-visible workflows — `test/behat.yml` with `test/features/`.
- A contribution includes an appropriate regression test where practical: "Do not create a large test framework for a small bug. A focused regression test which demonstrates the behaviour is preferable." (`CONTRIBUTING.md`)
- Install development dependencies with `composer install` (`CONTRIBUTING.md`; `composer.json`).

Behavioural coverage is expected for workflow changes to candidate, company, contact, job-order, pipeline, activity, careers-portal and questionnaire screens (`CONTRIBUTING.md`).

### 4. Code conventions

These are the conventions the code in this repository already follows. They are recorded here as they stand, from the file each comes from.

**PHP version.** `CONTRIBUTING.md`: "OpenCATS currently targets PHP 8.4.27 and PHP 8.5.12. New code should work cleanly on both supported versions." This matches `composer.json` (`"php": "^8.4.1"`) and `docker/docker-compose.yml` (`opencats/php-base:${PHP_VERSION:-8.4.27}`). Compatibility code for PHP 5.x, 7.x and older 8.x is not added, and legacy compatibility branches are removed where it is provably safe (`CONTRIBUTING.md`).

**Working with the existing code.** `CONTRIBUTING.md`: follow existing OpenCATS coding conventions; reuse existing OpenCATS functions and utilities; reuse the existing OpenCATS database abstraction; reuse existing business logic rather than duplicating it; keep changes as small and reviewable as practical; preserve backwards compatibility unless the change explicitly requires otherwise; avoid introducing new frameworks or architectural layers without a clear benefit; remove obsolete code where it is clearly safe.

**PHP changes.** `CONTRIBUTING.md`: prefer existing OpenCATS helper classes/functions; do not introduce direct database access where the OpenCATS database layer already provides the functionality; do not suppress PHP warnings or deprecations simply to make them disappear; handle `null`, `false` and unexpected return values deliberately; avoid adding dynamic properties.

**Database changes.** `CONTRIBUTING.md`: reuse the existing OpenCATS database abstraction; avoid introducing an ORM or second database layer; preserve existing permission/filter behaviour; consider performance on large datasets; avoid unnecessary full-table scans; avoid retrieving columns which are not required; justify new indexes using actual query patterns; provide migration/upgrade handling for schema changes; ensure existing installations can upgrade without manual database edits. Schema and upgrade scripts live in `db/cats_schema.sql` and `modules/install/scripts/`.

**JavaScript and frontend.** `CONTRIBUTING.md`: use modern browser JavaScript for new straightforward functionality; avoid adding new jQuery dependencies; do not rewrite complex working jQuery code solely for stylistic reasons; reuse existing OpenCATS UI functionality; maintain Bootstrap compatibility where the relevant screen uses Bootstrap (`composer.json` carries `twbs/bootstrap` `^5.3.8`); consider responsive behaviour and accessibility; avoid adding a large frontend framework for a small feature.

**Dependencies.** `CONTRIBUTING.md`: avoid adding new dependencies unless they provide a clear benefit which cannot reasonably be achieved using existing OpenCATS or PHP functionality; explain why a dependency is required in the pull request; do not update deliberately pinned dependencies without checking why they are pinned. See `composer.json` and `composer.lock`.

**Files.** `.editorconfig`: `end_of_line = lf`, `insert_final_newline = true`, `charset = utf-8`.

### 5. What a review checks

A review verifies, at minimum:

- That the change is one logical change, and that the change request it executes is the one it implements.
- Backwards compatibility, and that existing OpenCATS conventions were followed rather than paralleled.
- PHP 8.4.27 and 8.5.12 correctness, with no suppressed warnings or deprecations standing in for a fix.
- That database access goes through the existing database layer, that schema changes carry upgrade handling, and that permission and filter behaviour is preserved.
- That duplicated functionality was not introduced, and that complexity did not increase while solving the issue.
- That a focused regression test covers the behaviour where practical.
- For this system specifically: that candidate personal data is handled within the retention and erasure rules, that CV and attachment access stays inside its authorisation rule, and that nothing sends candidate data outside the EU.

The reviewer records defects as findings against the artifact or the change under review; a change does not merge while an open finding of blocking severity stands against it.
