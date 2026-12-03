## Document Control
- **Phase:** Survey (sprint zero), Iteration 1, Cycle 1
- **Status:** Draft — 26 risks recorded, scored and classified; every anomaly of the System Inventory is carried (R001–R021), plus what the first contact did not do (R022–R024), the fact the answers leave unestablished (R025) and the first human gate (R026). Awaiting review.
- **Milestone Target:** end-of-Survey milestone, not yet achieved
- **Owner:** Project Manager — curator of this register from Survey on

## Risk Classification
Every risk is scored on the IARI risk scale (Development Case §9.10): probability 1–5 and impact 1–5, each defined below; the magnitude is the band its exposure falls in and is never chosen. This register defines no scale of its own.

```plantuml
@startuml
title Risk List — risk classification structure: probability x impact = magnitude
skinparam defaultFontSize 10
skinparam classAttributeIconSize 0
skinparam packageStyle rectangle

class "Probability (IARI scale)" as PROB {
  P1 — very low, 10 % or less
  P2 — low, 11 % to 30 %
  P3 — medium, 31 % to 50 %
  P4 — high, 51 % to 70 %
  P5 — very high, more than 70 %
}

class "Impact (IARI scale)" as IMP {
  I1 — no deviation worth recording
  I2 — extra work in the iteration, objectives still met
  I3 — objective slips to an iteration the phase plans
  I4 — milestone needs an iteration it did not plan
  I5 — a declared requirement or constraint cannot be met
}

class "Magnitude (band of exposure)" as MAG {
  High — exposure 15 to 25
  Significant — exposure 9 to 12
  Moderate — exposure 5 to 8
  Minor — exposure 3 to 4
  Low — exposure 1 to 2
}

class "Strategy" as STR {
  avoid — names the stage that removes the cause
  transfer — names who bears the risk instead
  accept — mitigation and contingency, grant is the stakeholder's
  decided from Inception — sprint zero, cause in the existing system
}

class "RNNN risk entry" as RISK {
  description
  evidence — file and lines, or AN-NNN
  probability
  impact
  exposure
  magnitude
  strategy
  mitigation
  contingency
  owner
}

PROB "1" --> "0..*" RISK : scores probability
IMP "1" --> "0..*" RISK : scores impact
RISK ..> MAG : classified as
RISK --> STR : takes

note right of RISK
  exposure = probability x impact.
  The magnitude is the band the exposure
  falls in, never a band chosen.
end note

note bottom of STR
  In Survey, Excavation and Consolidation a risk whose cause
  is in the existing system, or that threatens work decided
  from Inception, takes "decided from Inception": no stage
  avoids it and its acceptance is not asked. The milestone
  review weighs it; Inception gives it its strategy.
end note
@enduml
```

| Magnitude | Exposure | Risks | Count | Acceptance is the stakeholder's to grant |
|---|---|---|---|---|
| High | 15 to 25 | R001, R002, R003, R005, R007, R009, R010, R011, R014, R015, R018, R022, R025 | 13 | yes — all thirteen carry `decided from Inception` in Survey |
| Significant | 9 to 12 | R004, R006, R013, R016, R019, R021, R024 | 7 | yes — R024 is avoided, the other six carry `decided from Inception` |
| Moderate | 5 to 8 | R008, R012, R017, R020, R023, R026 | 6 | no — R023 and R026 are accepted inside the Project Manager's authority |
| Minor | 3 to 4 | — | 0 | no |
| Low | 1 to 2 | — | 0 | no |

**Strategy count over the twenty-six entries:** twenty-three `decided from Inception` (the twenty-one anomaly risks R001–R021, plus R022 the failing build and R025 the unestablished SOAP-extension fact), one `avoid` (R024, by the Excavation stages named under Risk Mitigation and Contingency), two `accept` (R023 and R026). No entry is unclassified and none is retired.

**No acceptance grant is requested this iteration, and none is self-granted.** No risk here whose cause lies in the existing system could be retired by any stage of the sprint zero, because no stage of Survey, Excavation or Consolidation changes the system: each carries `decided from Inception` in place of a strategy, which is the classification the sprint zero prescribes, and the SBC milestone review weighs all twenty-three. The only risks this register accepts (R023, R026) are Moderate, where acceptance is the Project Manager's. The register therefore holds no accepted High or Significant risk without the stakeholder's own grant.

## Risk Register

| ID | Risk | Evidence | P | I | Exp | Magnitude | Strategy | Owner |
|---|---|---|---|---|---|---|---|---|
| R001 | Four subsystems ship with no documentation at all — the scheduled queue, the XML and RSS job feeds, the Sphinx search path and the installer/upgrade machinery. Nobody taking over can learn from the delivery how they behave or when they run. | AN-001; `QueueCLI.php:1-90`; `lib/QueueProcessor.php:19-625`; `modules/xml/XmlUI.php:24-296`; `modules/rss/RssUI.php:17-125`; `lib/Search.php:1776-1970`; `modules/install/Schema.php:13-2337` | 5 | 4 | 20 | High | decided from Inception | Software Archaeologist |
| R002 | No operating, installation or restore procedure ships in the repository. The declared go-live condition — IT Operations restores a full backup on a clean server in under two hours without a developer — has no documented route; the only restore path in the tree is the installer's backup-restore branch. | AN-002; `README.md:1-39`; `modules/install/backupDB.php:50-208`; `.iari/README.md:21` | 4 | 5 | 20 | High | decided from Inception | Technical Writer |
| R003 | Candidate CVs are retrievable directly over HTTP in production with no session and no authorisation check. Uploads are written under the web root and production runs nginx, which ignores `upload/.htaccess`; the shipped nginx configuration denies only the backup archives, so `CandidateAuthorization` is bypassed entirely and the hash-named directory protects nothing from anyone holding a URL. The write path also creates directories and files mode 0777. | AN-003; `upload/.htaccess:1-10`; `lib/FileUtility.php:455-480`, `:491-539`; `lib/Attachments.php:1239-1324`; `docker/nginx-opencats.conf:9-11`; stakeholder answer 2026-12-03; `.iari/README.md:27` | 5 | 5 | 25 | High | decided from Inception | Software Architect |
| R004 | Ordinary dashboard use, login and settings changes send the site name, an installation UID, PHP version, `SERVER_SOFTWARE`, the user agent and the active-user count to `www.catsone.com` over a plain socket on port 80. The stakeholder decided nothing is disabled, so this stands as a recorded outbound data flow for the Data Protection Officer to weigh. No candidate personal data is in the payload. | AN-004; `lib/NewVersionCheck.php:174-200`, `:58-100`, `:141-163`; stakeholder answer 2026-12-02 | 3 | 3 | 9 | Significant | decided from Inception | Software Architect |
| R005 | The whole text of a candidate's CV is posted in plain text to `http://soap.resfly.com/parse.php`, a host fixed in the WSDL with no configuration point. The flag that appears to gate it, `PARSING_ENABLED`, is defined false and never read by the parsing class, which gates only on whether the PHP SOAP extension is loaded — so no configuration in the tree keeps CVs in the EU. Reachable from the public careers portal, the back-office candidate screen and bulk import. | AN-005; `wsdl/parse.wsdl` (`soap:address`); `lib/ParseUtility.php:67-118`, `:30-43`; `config.php:27`; `modules/careers/CareersUI.php:586`; stakeholder answer 2026-12-03; `.iari/README.md:20` | 5 | 5 | 25 | High | decided from Inception | Software Architect |
| R006 | `CHANGELOG.MD` stops at `0.9.3-3` (2016-11-22) while the code declares `CATS_VERSION` `0.12.0`. The only narrative of what upstream changed ends six years and several releases before the code in the tree, so change history must be re-derived from commits. | AN-006; `CHANGELOG.MD:1-30`; `constants.php:20` | 5 | 2 | 10 | Significant | decided from Inception | Process Engineer |
| R007 | The Development Case exists twice, and the committed copy carries the governing document's own contradiction: the Roles table declares the Business Reviewer inactive while the workflow diagram in the same text routes every phase through that reviewer. A reviewer following the diagram runs a review sequence this project does not use, and two copies edited apart drift. | AN-007; `docs/artifacts/environment/development-case.md`; Development Case, Roles and Ownership | 4 | 4 | 16 | High | decided from Inception | Process Engineer |
| R008 | The Development Case cites a 942-entry tree; the repository measures 948 entries at the commit read — a stale count in the document the whole process is tailored by. | AN-008; Development Case, Tailoring rationale table | 5 | 1 | 5 | Moderate | decided from Inception | Process Engineer |
| R009 | The public careers portal builds whole pages by string concatenation: `careersPage()` alone is about 1,030 lines with several hundred `str_replace` calls against database-stored templates, and the code itself records that output escaping is inconsistent on this path. | AN-009; `modules/careers/CareersUI.php:57-1085` | 4 | 4 | 16 | High | decided from Inception | Software Architect |
| R010 | `eval()` is the hook-dispatch mechanism in the request path: a string assembled from `$_SESSION['hooks']` is evaluated by every module, both front controllers, the library and the upload path. Career-portal profile update likewise builds an `eval()` string from a POST field name. When the session carries no hooks the same construct returns the literal `'return true;'`, so one construct means two things depending on session state. | AN-010; `lib/Hooks.php:31-51`; `index.php:232`; `ajax.php:180`; `lib/FileUtility.php:455-480`; `modules/careers/CareersUI.php:1050-1070` | 3 | 5 | 15 | High | decided from Inception | Software Architect |
| R011 | The application is large, monolithic and unbalanced: `lib/DataGrid.php` 3,169 lines, `modules/candidates/CandidatesUI.php` 3,987, `modules/settings/SettingsUI.php` 3,691, each holding request handling, authorisation, SQL composition and HTML generation in one class. Any change in these areas is priced by their size. | AN-011 | 5 | 3 | 15 | High | decided from Inception | Designer |
| R012 | The queue ships two near-identical `Task` base classes, two `tasks.php` registries and two sample tasks, while the live registry registers only `CleanExceptions`. Dead scaffolding sits beside the one live task. | AN-012; `modules/queue/lib/Task.php:12-77`; `modules/queue/tasks/lib/Task.php:12-76`; `modules/queue/tasks.php:1-22` | 5 | 1 | 5 | Moderate | decided from Inception | Software Architect |
| R013 | `FileUtility::recursivelyRemoveDirectory()` calls `recursivelyRemoveDirectory()` as a bare global function that exists nowhere in the tree, so recursion aborts with a fatal error on the first nested subdirectory while top-level files are removed. Attachment and temporary-directory cleanup therefore fails silently by halves from three call sites, and deletion does not reliably remove what it is asked to remove. | AN-013; `lib/FileUtility.php:93-130`; `lib/Attachments.php:319`, `:378` | 3 | 4 | 12 | Significant | decided from Inception | Designer |
| R014 | `installtest.php` is an unauthenticated page running the installer's system checks, including a live database connection probe against the configured credentials, and nothing removes or blocks it after installation; the nginx configuration denies only the backup archives. | AN-014; `installtest.php:11-40`, `:143-155`; `lib/InstallationTests.php:26-601`; `docker/nginx-opencats.conf:9-11` | 5 | 3 | 15 | High | decided from Inception | Integrator |
| R015 | `config.php` is committed with working credentials for the local stack — database `dev`/`dev`, an SMTP user and password, an LDAP bind DN with password `password` — and the application rewrites the same file in place when settings change, so production credentials live in a version-controlled file the running application edits. | AN-015; `config.php:14-17`, `:145-170`, `:186-193`; `lib/CATSUtility.php` (`changeConfigSetting`); `docker/docker-compose.yml:22-32` | 4 | 4 | 16 | High | decided from Inception | Integrator |
| R016 | The system publishes every shared job order as public RSS and as templated XML to any unauthenticated caller, recording each fetch. The stakeholder decided on 2026-12-02 that functionality is maintained, so the exposure stands as it is; because outbound submission is unimplemented (R020), the boards receive job orders only by fetching the public feed URL themselves. | AN-016; `modules/xml/XmlUI.php:29-36`, `:79-295`; `modules/rss/RssUI.php:17-125`; `.iari/README.md:43`; stakeholder answer 2026-12-02 | 5 | 2 | 10 | Significant | decided from Inception | System Analyst |
| R017 | The Sphinx full-text path is complete and dormant — client code, configuration, four index-maintenance scripts and the delta counter table are all present while `ENABLE_SPHINX` is false, and the add-on README documents it as an after-market install. Enabling it changes search behaviour that no test exercises. | AN-017; `config.php:78-85`; `lib/Search.php:1776-1970`; `config/sphinx/sphinx.conf`; `scripts/sphinx_reindex.sh`; `optional-updates/latest-sphinx-search/README.MD:1-6` | 2 | 3 | 6 | Moderate | decided from Inception | Software Architect |
| R018 | Test coverage does not reach the areas that carry the takeover risk. The suites cover authorisation, the career portal, charts, settings and install/upgrade, but nothing tests the queue, the RSS and XML feeds, the résumé-parsing path, attachment text extraction or mail composition — the test tree contains no mention of the feed template class, the parsing class, the version-check class or the text-extraction class. | AN-018; `src/OpenCATS/Tests/`; `test/features/`; `modules/queue/`; `modules/rss/RssUI.php`; `modules/xml/XmlUI.php`; `lib/ParseUtility.php`; `lib/DocumentToText.php`; `lib/NewVersionCheck.php` | 5 | 4 | 20 | High | decided from Inception | Test Manager |
| R019 | The four external text-conversion binaries are configured as Windows-style placeholder paths and nothing in the repository records what production sets them to. Text extraction silently falls back to reading the raw file when conversion fails, so a misconfiguration stores binary garbage as résumé text instead of reporting itself. | AN-019; `config.php:38-56`; `lib/DocumentToText.php:328-365`; `lib/InstallationTests.php:615-812` | 4 | 3 | 12 | Significant | decided from Inception | Integrator |
| R020 | Outbound publication of the job feed to the boards exists only as a name. `submitXMLFeeds()` has a body of one hook dispatch with no connection code and no caller, and no code reads `post_url` or `success_string` from `xml_feeds`. The two seeded board rows describe a publication path the delivered code does not perform. | AN-020; `lib/XmlJobExport.php:85-88`, `:30-49`; `modules/xml/XmlUI.php:112-119`; `db/cats_schema.sql` (`xml_feeds`, `xml_feed_submits`) | 4 | 2 | 8 | Moderate | decided from Inception | System Analyst |
| R021 | Names in the feed area do not match what the files contain: `lib/XmlJobExport.php` declares only `class XmlTemplate`, no `XmlJobExport` class exists in the tree, and the docblock calls it an export library while it renders templates and never exports. A reader following the filename finds nothing of that name inside. | AN-021; `lib/XmlJobExport.php:17-199`, `:21-57`, `:85-88` | 5 | 2 | 10 | Significant | decided from Inception | Software Archaeologist |
| R022 | The delivered tree does not build green. CI run `46951665464` on commit `88a94807` failed: 192 of 193 Behat scenarios passed and `features/calendar-xss.feature:42` failed at `:58` — "Edit Event" appears on a page where it should not. The suite's own XSS-hardening claim for the calendar output is falsified on one path. | `ci-run-46951665464`; `features/calendar-xss.feature:42`, `:58` | 5 | 3 | 15 | High | decided from Inception | Integrator |
| R023 | The behaviours recorded in the System Inventory were read, not observed. The only dynamic evidence of the system running is the CI Behat run — 193 scenarios over the paths that suite covers — so the areas with no test (R018) have never been seen running, and a behaviour recorded from reading may differ from the behaviour in use. | System Inventory — Coverage; `ci-run-46951665464` | 3 | 2 | 6 | Moderate | accept | Project Manager |
| R024 | The reading is partial by design: 48 of 77 `lib/` classes are measured but not read, 142 non-PHP module files are unread, 17 UI classes are located but not read line by line, and the 48 test files' bodies are unread. Unrecovered behaviour sits in the areas the System Inventory orders 6 to 17. | System Inventory — Coverage | 4 | 3 | 12 | Significant | avoid | Project Manager |
| R025 | Whether the production PHP build loads the SOAP extension is not established. The stakeholder's answer of 2026-12-03 states the consequence conditionally — "if the SOAP extension is loaded in production, every CV … leaves the EU in plain text today" — and no control in the tree restricts the call to one environment, so the trigger of R005 stays unknown at this milestone. The fact is recorded as unestablished, not as either of its two values. | stakeholder answer 2026-12-03; `lib/ParseUtility.php:30-43`; `lib/CATSUtility.php` (`isSOAPEnabled`) | 3 | 5 | 15 | High | decided from Inception | Software Architect |
| R026 | The SBC milestone review is the project's first human gate and its queue time is unmeasured. The Development Case bounds it at 14 days, after which the process suspends and nothing is auto-filled; a gate that waits past that stops the project rather than merely delaying an iteration. | Development Case — Measurement policy | 3 | 2 | 6 | Moderate | accept | Project Manager |

## Risk Mitigation and Contingency
### Accepted risks — mitigation and contingency

| ID | Magnitude | Mitigation | Contingency | Grant |
|---|---|---|---|---|
| R023 | Moderate | Every behaviour recorded in the System Inventory carries the anchor it was read from, so a mis-recording is falsifiable against the same code when the Design Model is recovered in Excavation. Coverage of the unexercised paths is carried separately as R018, so the gap is visible rather than assumed away. | A behaviour found to differ from its record is corrected on the System Inventory inside the Excavation iteration that found it, the recovered element is re-derived from the corrected record, and the correction is raised as a finding — never as a change to the system. | Project Manager's: Moderate |
| R026 | Moderate | Every question this iteration holds for the stakeholder is batched into one questionnaire, so the gate is asked once rather than in a series of round-trips; the gate's queue time is measured and reported apart from agent time, never added to it. | At 14 days the process suspends and no artifact is auto-filled; the Review Coordinator reports the measured queue time alongside the milestone verdict, and the phase cannot close on a verdict that was never given. | Project Manager's: Moderate |

### Avoided risk — the stage whose work removes the cause

| ID | Magnitude | Stage that removes the cause | What it produces |
|---|---|---|---|
| R024 | Significant | **Excavation** — Analysis & Design: Software Architect (`Software Architecture Document — Components and Connectors`; `— Mechanisms, Technology and Deployment`), Designer (`Design Model — Domain Model`; `— Packages and Classes`), Database Designer (`Persistent Data — Entities, Keys and Associations`; `— Enforced Rules`); Discovery: Software Archaeologist (`System Inventory — Anomalies`; `— History and Coverage`) — applied over the areas in the order of the System Inventory's Priorities. | Software Architecture Document, Design Model, Data Model, System Inventory. The areas neither Excavation nor Consolidation reads in full remain a known gap that the GHR milestone review weighs; nothing in this register claims they are read. |

### Risks recorded but not classified to a strategy: `decided from Inception`

Twenty-three of the twenty-six risks have their cause in the existing system, or threaten work the stakeholder decided from Inception on, and no stage of the sprint zero removes such a cause — no stage of Survey, Excavation or Consolidation changes the system. Each carries `decided from Inception`; its acceptance is not asked here, and the SBC milestone review weighs it. Inception gives each one its strategy. The remaining three are R024 (avoided — see above) and R023 and R026 (accepted, Moderate).

| Group | Risks | What the SBC milestone review weighs them against |
|---|---|---|
| Candidate data leaving the EU, and CV access bypassing authorisation | R003, R005, R025 | The owner's rules that candidate data never leaves the EU and that CV access is restricted to the recruiter and the job order's hiring manager (`.iari/README.md:20`, `:27`); the recorded stakeholder answers of 2026-12-02 and 2026-12-03 |
| An installation that cannot be restored, and an unauthenticated surface after installation | R002, R014, R015 | The declared go-live condition of a clean-server restore in under two hours without a developer (`.iari/README.md:21`) |
| Behaviour that no test reaches, and a build that is not green | R018, R022 | The declared go-live conditions; the system cannot be declared understood while its own suite fails and its riskiest paths are unexercised |
| Documentation that is missing, duplicated or stale | R001, R006, R007, R008 | The takeover premise: the delivery is the only record the team inherits |
| Structural weight in the code that prices every future change | R009, R010, R011, R013 | The declared changes — retention and erasure, Entra ID sign-in, the CV access audit trail — all land in these classes |
| Exposures the stakeholder decided to keep as they are | R004, R016, R020 | The recorded decisions of 2026-12-02 and 2026-12-03; recorded so the DPO and the business see them, not to reopen them |
| Dormant, unread or mis-named machinery | R012, R017, R019, R021 | The completeness of the delivered record and the reliability of résumé text extraction |

The Risk Register's strategy column therefore reads: 21 risks from the anomalies, plus R022 and R025, as `decided from Inception`; R024 as `avoid`; R023 and R026 as `accept`. No risk is unclassified and none is retired.

## Traceability

| Element | Traces From | Link Type | Traces To |
|---|---|---|---|
| R001 | AN-001 | Refines | — |
| R002 | AN-002 | Refines | — |
| R003 | AN-003 | Refines | — |
| R004 | AN-004 | Refines | — |
| R005 | AN-005 | Refines | — |
| R006 | AN-006 | Refines | — |
| R007 | AN-007 | Refines | — |
| R008 | AN-008 | Refines | — |
| R009 | AN-009 | Refines | — |
| R010 | AN-010 | Refines | — |
| R011 | AN-011 | Refines | — |
| R012 | AN-012 | Refines | — |
| R013 | AN-013 | Refines | — |
| R014 | AN-014 | Refines | — |
| R015 | AN-015 | Refines | — |
| R016 | AN-016 | Refines | — |
| R017 | AN-017 | Refines | — |
| R018 | AN-018 | Refines | — |
| R019 | AN-019 | Refines | — |
| R020 | AN-020 | Refines | — |
| R021 | AN-021 | Refines | — |
| R022 | — | — | — |
| R023 | — | — | — |
| R024 | — | — | — |
| R025 | — | — | — |
| R026 | — | — | — |
