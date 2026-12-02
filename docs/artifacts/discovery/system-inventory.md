## Document Control
- **Phase:** Survey (sprint zero), Iteration 1, Cycle 1
- **Status:** Draft — Perimeter, Technology and Size, Persistent Data, Documentation, History, Anomalies, Priorities, Coverage and Traceability recorded; not yet reviewed
- **Milestone Target:** end-of-Survey milestone, not yet achieved

## Documentation

Seventeen documents ship with the delivery: one written by the owner, nine inherited with the fork, five written for this fork, two bundled-library provenance notes. Each row below is the document's currency checked against the code or configuration that would falsify it — not against the document's own claim about itself.

```plantuml
@startuml
title OpenCATS — delivered documents against the system they describe
skinparam componentStyle rectangle
skinparam defaultFontSize 11

package "Owner's brief" {
  [.iari/README.md\nusers · volumes · GDPR rules · declared changes] as IARI
}

package "Inherited with the fork (upstream OpenCATS)" {
  [README.md] as RDM
  [CONTRIBUTING.md\nupstream contributor guide] as CTRB
  [CHANGELOG.MD] as CHG
  [LICENSE.md] as LIC
  [Security.MD] as SEC
  [FEATURE_REQUESTS.md] as FTR
  [issue_template.md] as ITP
  [README-testing.md] as RDT
  [optional-updates/latest-sphinx-search/README.MD] as SPH
}

package "Written for this fork" {
  [docs/CONTRIBUTING.md\nchange contract] as DCG
  [docs/career-portal-authentication.md] as CPA
  [docs/chart-migration.md] as CHM
  [docs/security/idor-assessment.md] as IDOR
  [docs/artifacts/environment/development-case.md\ncommitted copy of the DC] as DCC
}

package "Bundled library provenance" {
  [js/chartjs/README.md\nChart.js 4.5.1] as CJS
  [js/suneditor/README.md\nSunEditor 3.3.3] as SUE
}

package "Code and configuration they describe" {
  [lib/ — 77 legacy classes] as LIB
  [modules/ — screens, AJAX, careers portal] as MOD
  [src/OpenCATS/ — Entity, Tests] as SRC
  [db/cats_schema.sql · modules/install/scripts/] as DBS
  [docker/ · .github/workflows/] as OPS
  [constants.php · CATS_VERSION] as CONST
}

IARI --> MOD : who uses it, what must change
RDM --> MOD : project identity, external documentation
CTRB --> LIB : conventions the code already follows
CTRB --> MOD
LIC --> MOD : Exhibit B: retained notice on every page
SEC --> OPS : disclosure route, dependency policy
FTR --> MOD : requested and deliberately not planned
ITP ..> MOD : outdated — asks WAMP/LAMP, no 8.x field
RDT --> OPS : two-database test topology
SPH ..> MOD : outdated — install-afterwards, but config already shipped
DCG --> CTRB : governs over it
DCG --> MOD : review checks on CV and EU residency
CPA --> MOD : candidate login, CAPTCHA, session rotation
CHM --> MOD : which chart endpoints survive
CHM --> LIB : Dashboard, Statistics contracts
IDOR --> LIB : CandidateAuthorization, ActivityEntries
IDOR --> MOD : per-action ACLs, admin-only export
CJS --> MOD : renderer behind lib/Charts.php
SUE --> MOD : editor behind suneditor-manager.js
CHG ..> CONST : outdated — newest entry 0.9.3-3 (2016), code is 0.12.0
DCC ..> DCC : duplicate — carries the DC's own internal inconsistency

note bottom of IARI
  Solid line: the document agrees with the code or
  configuration it was checked against.
  Dashed line: the check falsified it.
end note

note right of MOD
  Nothing in the tree documents:
  the queue tasks, the XML/RSS feeds,
  the Sphinx search path, or the
  install/upgrade scripts' behaviour.
end note

@enduml
```

| Document | Useful for | How up to date | Anchor |
|---|---|---|---|
| `.iari/README.md` | The owner's brief: named user populations and volumes (8 recruiters, ~60 hiring managers, ~250 hires, ~12,000 applications a year), the four go-live conditions, the GDPR rules (24-month anonymisation, erasure in 30 days, CV access restricted to the recruiter and the job order's hiring manager, EU-only residency), the three declared changes and the explicit out-of-scope list | Current | `.iari/README.md:1-43` |
| `README.md` | Project identity; pointer to the external documentation site, forums and the modernisation roadmap; states that the fork targets PHP 8.4/8.5 | Current — its two PHP claims match the dependency manifest and the CI matrix | `README.md:1-39`; `composer.json:7`; `.github/workflows/ci.yml:18` |
| `CONTRIBUTING.md` | Upstream contributor guide, inherited with the fork: coding, database, frontend and test conventions, the pull-request title format, the review expectations. Its first line, added for this fork, points to `docs/CONTRIBUTING.md` | Current — the conventions it describes are the ones the code follows | `CONTRIBUTING.md:1-13`; `docs/CONTRIBUTING.md:1-5`; `.github/workflows/pr-title-validation.yml` |
| `LICENSE.md` | Dual licensing: OpenCATS code under MPL 2.0, original CATS code under CATS Public License 1.1a, whose Exhibit B requires the Cognizo copyright notice and the "Powered by CATS" link retained on every rendered page | Current — the notice obligation is carried in the code | `LICENSE.md:1-5`; `constants.php:23` (`COPYRIGHT_HTML`) |
| `Security.MD` | Vulnerability disclosure route (GitHub private advisory, CVE requested before publication) and the standing warning that Composer dependencies need periodic review | Current | `Security.MD:1-29` |
| `FEATURE_REQUESTS.md` | Features requested upstream and deliberately **not** planned — including Google SSO (#632) and hierarchical staff/manager permissions (#487), which bound what the delivered system does not have | Current — declares absence, and the absence matches the code: no SSO path exists beside `AUTH_MODE`'s `sql`/`ldap` | `FEATURE_REQUESTS.md:1-31`; `config.php:18-21` |
| `issue_template.md` | Upstream bug-report form | Outdated — asks "WAMP or LAMP?" and "What version of PHP and MySQL", with no field for the supported PHP 8.4.27/8.5.12 pair or MariaDB, and describes a deployment model the fork's own container stack replaces | `issue_template.md:1-13`; `.github/workflows/ci.yml:18`; `docker/docker-compose-test.yml:1-22` |
| `README-testing.md` | The test topology: `opencatsdb` on 3306 for functional and Behat work, `integrationtestdb` on 3307 dropped and rebuilt per run by `DatabaseTestCase`; how to run each suite locally; which PHP extensions and external tools the base image carries; how to publish a new base image | Current | `README-testing.md:1-71`; `docker/docker-compose-test.yml:1-64`; `docker/php/Dockerfile:1-60` |
| `CHANGELOG.MD` | The upstream release history down to `0.9.3-3` (2016-11-22), then the original CATS changelog by author initials back to 2006 — the only narrative of what upstream removed and reworked | Contradicted by the code — its newest entry is `0.9.3-3 (2016-11-22)` while the running code declares `CATS_VERSION` `0.12.0` | `CHANGELOG.MD:1-30`; `constants.php:20` |
| `optional-updates/latest-sphinx-search/README.MD` | How to add Sphinx full-text search after a normal install, plus the sample `sphinx.conf` it refers to | Outdated — it tells the reader to configure Sphinx *after* a normal installation and presents the sample files as things to install, while the code already carries the Sphinx path, ships the same configuration in `config/sphinx/`, and needs only `ENABLE_SPHINX` set to true; the README's own note that search "is already included in `lib/Search.php`" contradicts its install-afterwards instruction | `optional-updates/latest-sphinx-search/README.MD:1-6`; `config/sphinx/sphinx.conf`; `config.php:81-85`; `lib/Search.php` |
| `docs/CONTRIBUTING.md` | The fork's change contract: the change-request label set with who raises and who reads each label, the branching and deployment rules, test conventions, code conventions quoted from the file that establishes each, and the review checklist including the CV-authorisation and EU-residency checks | Current | `docs/CONTRIBUTING.md:1-140` |
| `docs/career-portal-authentication.md` | The candidate authentication contract of the public careers page: the `p=candidateLogin` endpoint on both `index.php` and `careers/index.php`, the router also accepting `p` in POST data, CAPTCHA consumed before the candidate lookup, session-ID rotation with only `careerPortalCandidateID` kept server-side, logout, no remember-me cookie, and the optional nginx throttling policy | Current | `docs/career-portal-authentication.md:1-40`; `modules/careers/CareersUI.php:76` (`$p` accepted from `$_GET` then `$_POST`), `:107` (`candidateLogin` branch), `:1440-1446` (CAPTCHA consumed, then `session_regenerate_id`), `:1461` (`$_SESSION['careerPortalCandidateID']`) |
| `docs/chart-migration.md` | The chart-rendering migration audit: which graph endpoints were live and which dead, the data contracts behind each (`Dashboard::getPipelineData`, `Statistics::getPipelineData`, `Statistics::getEEOReport`, `Statistics::getJobOrderReport`), the deletion manifest including all of `lib/artichow/` and `modules/graphs/`, and the Chart.js provenance | Current — the deleted paths are absent from the tree and the replacements are present | `docs/chart-migration.md:1-260`; `lib/Charts.php`; `js/charts.js`; `js/chartjs/README.md:1-21` (no `lib/artichow/`, no `modules/graphs/` in the tree) |
| `docs/security/idor-assessment.md` | The authorization assessment and its fixes: tag administration, job-order attachment deletion, hidden candidates filtered out of pipelines, candidate email/phone lookups, administrator-only export, and parent authorization for rating and activity endpoints. Records the ACLs it judged — `pipelines.editRating`, `joborders.hidden`, `candidates.edit`/`.delete`, `contacts.editActivity` | Current — the guards it says it added are in the code | `docs/security/idor-assessment.md:1-160`; `modules/export/ExportUI.php:28-39`; `modules/lists/ajax/editListName.php:26-31` |
| `docs/artifacts/environment/development-case.md` | A committed markdown copy of the Development Case, held in the repository rather than only as a process artifact | Contradicted by itself — the copy is faithful to the governing Development Case and inherits that document's own unresolved inconsistency: the prose declares the Business Reviewer **not active** and the review sequence as Reviewer → Management Reviewer → Review Coordinator, while the workflow diagram in the same text still routes every phase through `Reviewer → Business Reviewer → Management Reviewer → Review Coordinator`. Two copies of one document also drift apart the moment either is edited | `docs/artifacts/environment/development-case.md` (Roles and Ownership table; the `@startuml` workflow diagram's final partition); cf. Development Case, Roles and Ownership |
| `js/chartjs/README.md` | Provenance of the bundled Chart.js 4.5.1: source tarball, SHA-512, MIT licence, the separate `@kurkle/color` notice, the no-CDN/no-npm rule, and the upgrade procedure | Current | `js/chartjs/README.md:1-21`; `js/chartjs/chart.umd.min.js`; `js/chartjs/COLOR-LICENSE.md` |
| `js/suneditor/README.md` | Provenance of the bundled SunEditor 3.3.3: source tarball, SHA-512, the three files copied, and the warning to re-check `../suneditor-manager.js` against the new API before upgrading | Current | `js/suneditor/README.md:1-26`; `js/suneditor/suneditor.min.js`; `js/suneditor-manager.js` |

**What the documents do not cover.** The delivery documents the careers portal, the charts, the authorization model, the test topology and the licensing. It has no document at all for four parts that the code carries: the scheduled queue (`QueueCLI.php`, `lib/QueueProcessor.php`, `modules/queue/tasks/`), the XML and RSS job feeds (`modules/xml/`, `modules/rss/`, `wsdl/`), the Sphinx full-text path (`lib/Search.php`, `config/sphinx/`, `scripts/sphinx_*.sh`), and the installer and upgrade machinery (`modules/install/`, `db/cats_schema.sql`, `modules/install/scripts/`). No user-facing documentation ships in the repository either: `README.md` sends the reader to an external documentation site, so the operating and installation instructions for the system as this fork runs it are not part of the delivery.

**Two Development Case claims checked against the tree.** The Development Case's organization assessment cites "942-entry tree"; `scm_get_repo_tree` measures 946 entries. And the review-sequence inconsistency described in the committed-copy row is inside the governing document, not only inside the copy: its diagram routes every phase through the Business Reviewer while its Roles table declares that role inactive. Both are carried into Anomalies.

## Traceability

| Element | Traces From | Link Type | Traces To |
|---|---|---|---|
