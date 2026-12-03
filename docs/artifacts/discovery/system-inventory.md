## Document Control
- **Phase:** Survey (sprint zero), Iteration 1, Cycle 1
- **Status:** Draft — every section recorded in this iteration: Documentation, Perimeter, Technology and Size, Persistent Data, History, Anomalies, Priorities and Coverage, with the two open questions of the previous turn closed by the stakeholder's answers of 2026-12-03. Awaiting review.
- **Milestone Target:** end-of-Survey milestone, not yet achieved
- **Decisions recorded in this artifact:** job-board feeds retained as they are (2026-12-02); version check and its payload retained, "Nothing is disabled" (2026-12-02); production runs nginx (2026-12-03); plain-text CV egress to the external parser stands as the stakeholder stated it (2026-12-03)

## Perimeter
OpenCATS is one PHP application with two faces: an authenticated back office for Cuba Corp's recruiters and hiring managers, and a public careers portal with job feeds for candidates and for whoever fetches the feed URL. Both faces run through the same front controllers and the same 41,415-line legacy library; no service boundary separates them. The boundary below is drawn from the files, not from the packaging.

```plantuml
@startuml
title OpenCATS as delivered — perimeter: parts, external systems and stores
skinparam componentStyle rectangle
skinparam defaultFontSize 10
skinparam packageStyle rectangle

actor "Back-office users\nrecruiters, hiring managers, admins" as USERS
actor "Candidates" as CAND
actor "IT Operations" as ITOPS
actor "Anonymous reader\njob board, aggregator, feed reader" as BOARD
actor "Cron / scheduler" as CRON

package "OpenCATS — delivered system boundary" {

  package "HTTP entry surfaces" {
    [Front controller\nindex.php] as FC
    [AJAX dispatcher\najax.php] as AJAXD
    [Module UI layer\n21 modules/*UI.php] as MODUI
    [Templates\nmodules/*/*.tpl] as TPL
    [Browser scripts\njs/ 39 files] as JS
  }

  package "Public surfaces" {
    [Careers portal\nmodules/careers/] as CAREERS
    [RSS feed\nmodules/rss/] as RSS
    [XML job feed\nmodules/xml/] as XMLF
  }

  package "Domain and data access (lib/ 74 classes)" {
    [Legacy library\npersistence, search, statistics] as LIB
    [Session, users, ACL] as AUTH
    [Presentation toolkit\nDataGrid, WebForm, Template, Hooks] as TOOLKIT
  }

  package "Supporting subsystems" {
    [Attachment store and\ntext extraction] as ATT
    [Search\nMySQL + optional Sphinx] as SEARCH
    [Mail composition] as MAIL
    [Reporting, statistics\nand charts] as REP
    [Import and export] as IMPEXP
    [Installer, schema and\nmigrations] as INST
    [Queue and scheduling\nQueueCLI.php] as QUEUE
  }

  database "MariaDB cats\n40+ InnoDB tables" as DB
  folder "upload/\nCVs, images, backups" as FILES
}

cloud "catsone.com\nversion check and telemetry" as CATSONE
cloud "Sphinx daemon\nport 3312 (dormant)" as SPHINX
cloud "soap.resfly.com/parse.php\nrésumé parser over plain HTTP" as PARSER
node "LDAP directory" as LDAP
node "SMTP relay / sendmail" as SMTP
artifact "antiword, pdftotext\nhtml2text, unrtf" as CONV
node "nginx" as NGINX

USERS --> NGINX
CAND --> NGINX
ITOPS --> NGINX
BOARD --> NGINX
CRON --> QUEUE

NGINX --> FC
FC --> MODUI
FC --> CAREERS
FC --> RSS
FC --> XMLF
FC --> AJAXD

MODUI --> TOOLKIT
MODUI --> LIB
CAREERS --> LIB
RSS --> LIB
XMLF --> LIB
AJAXD --> LIB

MODUI --> TPL
TPL --> JS
JS --> AJAXD

LIB --> AUTH
LIB --> ATT
LIB --> SEARCH
LIB --> MAIL
LIB --> REP
LIB --> IMPEXP
LIB --> INST

AUTH --> DB
LIB --> DB
SEARCH --> DB
SEARCH --> SPHINX
REP --> DB
IMPEXP --> DB
INST --> DB
QUEUE --> DB

ATT --> FILES
LIB --> CONV
MAIL --> SMTP
AUTH --> LDAP
INST --> CATSONE
CAREERS --> PARSER
IMPEXP --> PARSER
RSS --> DB
QUEUE --> IMPEXP
QUEUE --> MAIL

note right of LIB
  lib/ is 41,415 lines and 74 classes;
  every SQL statement in the system is
  built there or in modules/*/dataGrids.php.
end note

note bottom of SPHINX
  Present but switched off:
  ENABLE_SPHINX is false in config.php.
end note

note bottom of PARSER
  The whole CV text is posted as the
  contents part. The address is fixed in
  wsdl/parse.wsdl, not configured.
end note

note right of XMLF
  Inbound only. XmlTemplate::submitXMLFeeds()
  is a hook dispatch with no body and
  no caller: no outbound publication runs.
end note

note bottom of LDAP
  Reached only when AUTH_MODE is ldap;
  the shipped configuration is sql.
end note

@enduml
```

### External actors and systems

| External actor or system | Reached through | Anchor |
|---|---|---|
| Candidates (public, unauthenticated) | Service — HTTP to the careers portal, from `careers/index.php` and `index.php?m=careers` | `careers/index.php:11-19`; `modules/careers/CareersUI.php:45-55`; `.iari/README.md:11` |
| Recruiters, hiring managers and administrators (authenticated) | Service — HTTP to the front controller and the AJAX dispatcher | `index.php:100-260`; `ajax.php:20-190`; `modules/login/LoginUI.php:117-296` |
| IT Operations | File — command-line execution of the queue runner and shell scripts; no web surface | `QueueCLI.php:10-16`; `scripts/`; `.iari/README.md:10` |
| Anonymous feed readers — job boards, aggregators and anyone else holding the URL (Indeed and SimplyHired rows ship in `xml_feeds`) | Service — unauthenticated inbound HTTP GET of the RSS and XML feeds; the XML module sets `_authenticationRequired = false` and logs each fetch. No outbound submission to a board is implemented. | `modules/xml/XmlUI.php:29-36`; `modules/xml/XmlUI.php:79-295`; `modules/rss/RssUI.php:17-125`; `db/cats_schema.sql` (`xml_feeds`, `xml_feed_submits`) |
| **Anyone holding an `upload/` URL** — no session, no authorisation check, no referrer | File — direct HTTP GET of a CV or profile image under the web root. Production runs nginx, which does not read `upload/.htaccess`, so the directory's access rule does not apply and document-type files are served as-is. **Decided 2026-12-03.** | `lib/FileUtility.php:455-480`; `upload/.htaccess:1-10`; `docker/nginx-opencats.conf:9-11`; stakeholder answer 2026-12-03 |
| catsone.com update and telemetry service | Remote call — plain socket HTTP GET to `www.catsone.com:80` carrying version, UID, PHP version, server software, user agent, site name and active-user count | `lib/NewVersionCheck.php:174-200`; `lib/NewVersionCheck.php:58-100`; `db/cats_schema.sql` (`system`) |
| Sphinx full-text search daemon | Service — MySQL-protocol connection to `SPHINX_HOST:SPHINX_PORT` (3312); dormant because `ENABLE_SPHINX` is false | `config.php:78-85`; `lib/Search.php:1776-1970`; `config/sphinx/sphinx.conf` |
| External résumé-parsing SOAP service at `http://soap.resfly.com/parse.php` | Remote call — `SoapClient` bound to `wsdl/parse.wsdl`, whose `soap:address` fixes the host; the whole CV text is sent in plain text as the `contents` part. The host is not configurable and the connection is not secured. **Decided 2026-12-03.** Asked whether the service is live and whether production loads the SOAP extension, the stakeholder answered: **"If the SOAP extension is loaded in production, every CV that reaches either path leaves the EU in plain text today, whatever PARSING_ENABLED says."** No control in the tree restricts the call to one environment. | `wsdl/parse.wsdl` (`soap:address`); `lib/ParseUtility.php:30-43`; `lib/ParseUtility.php:67-118`; `wsdl/status.wsdl`; stakeholder answer 2026-12-03 |
| LDAP directory | Service — `ldap_connect`, bind and search; used only when `AUTH_MODE` is `ldap` | `lib/LDAP.php:38-107`; `config.php:18-21`; `config.php:186-193` |
| SMTP relay or sendmail | Messaging — PHPMailer over SMTP, or the `sendmail` binary | `lib/Mailer.php:166-247`; `config.php:145-170` |
| Text-conversion executables (antiword, pdftotext, html2text, unrtf) | File — shell execution of configured binaries against an uploaded document | `lib/DocumentToText.php:328-365`; `config.php:38-56`; `lib/InstallationTests.php:615-812` |
| MariaDB server | Data manager — a single MySQLi connection built from `config.php` constants | `lib/DatabaseConnection.php:88-124`; `config.php:14-17` |
| Upload filesystem (`upload/`) | File — attachments written to and read from hash-named directories under the application root | `lib/FileUtility.php:455-480`; `lib/Attachments.php:1239-1324`; `upload/.htaccess` |
| nginx web server | Service — the only process exposed to the network; terminates HTTP/HTTPS and forwards to PHP. Confirmed as the production server on 2026-12-03. | `docker/nginx-opencats.conf`; `docker/docker-compose.yml:4-12`; stakeholder answer 2026-12-03 |

### Entry points

| ID | Entry point | Kind | Initiated by | Anchor |
|---|---|---|---|---|
| EP-001 | Front controller: authenticated module screens selected by `m=` | Screen | Recruiters, hiring managers, administrators | `index.php:230-260`; `lib/ModuleUtility.php:30-59` |
| EP-002 | AJAX dispatcher: `ajax.php?f=<module>:<function>` | Service operation | Browser scripts of the back office | `ajax.php:120-190` |
| EP-003 | Login, logout and forgotten-password reset (`m=login`) | Screen | All back-office users | `modules/login/LoginUI.php:28-348` |
| EP-004 | Home dashboard, quick search and saved searches (`m=home`) | Screen | All back-office users | `modules/home/HomeUI.php:31-394` |
| EP-005 | Candidate list, show, add, edit, search, résumé view and duplicate merge (`m=candidates`) | Screen | Recruiters, hiring managers | `modules/candidates/CandidatesUI.php:63-424`; `:558-842`; `:2112-2407`; `:3825-3964` |
| EP-006 | Job order list, show, add, edit, pipeline and candidate consideration (`m=joborders`) | Screen | Recruiters | `modules/joborders/JobOrdersUI.php:76-346`; `:387-570`; `:1242-1365` |
| EP-007 | Company (department) list, show, add and edit (`m=companies`) | Screen | Recruiters | `modules/companies/CompaniesUI.php:50-184`; `:227-490` |
| EP-008 | Contact list, show, add, edit, cold-call list and vCard download (`m=contacts`) | Screen | Recruiters | `modules/contacts/ContactsUI.php:59-184`; `:1076-1087`; `:1175-1248` |
| EP-009 | Activity list, search, add and edit (`m=activity`) | Screen | Recruiters, hiring managers | `modules/activity/ActivityUI.php:41-251` |
| EP-010 | Saved lists and list membership (`m=lists`) | Screen | Recruiters, hiring managers | `modules/lists/ListsUI.php:51-370` |
| EP-011 | Calendar month, week and day views and event editing (`m=calendar`) | Screen | Recruiters, hiring managers | `modules/calendar/CalendarUI.php:35-77`; `:330-743` |
| EP-012 | Reports, graph view, job-order report, EEO report and PDF output (`m=reports`) | Report | Recruiters, administrators, EEO officer | `modules/reports/ReportsUI.php:34-108`; `:430-633` |
| EP-013 | CSV export of a data item type (`m=export`) | Report | Site administrators and above | `modules/export/ExportUI.php:29-120` |
| EP-014 | Attachment retrieval by ID and directory hash (`m=attachments`) | Service operation | Authenticated users with candidate access | `modules/attachments/AttachmentsUI.php:34-143` |
| EP-015 | Delimited-file and bulk-résumé import, error view and revert (`m=import`) | Screen | Recruiters, administrators | `modules/import/ImportUI.php:55-242`; `:1346-2167` |
| EP-016 | Settings and administration: users, site, mail, career portal, templates, tags, extra fields, backups, login activity, item history (`m=settings`) | Screen | Site administrators and above | `modules/settings/SettingsUI.php:204-890`; `:2347-2513` |
| EP-017 | Careers portal: vacancy list, vacancy detail and template selection (`m=careers`, `careers/index.php`) | Screen | Candidates (public) | `modules/careers/CareersUI.php:57-1085`; `careers/index.php:11-19` |
| EP-018 | Career portal candidate registration and login (`p=candidateLogin`) | Service operation | Candidates (public) | `modules/careers/CareersUI.php:1128-1157`; `:2059-2136` |
| EP-019 | Career portal application submission (`p=onApplyToJobOrder`) | Service operation | Candidates (public) | `modules/careers/CareersUI.php:1610-2001` |
| EP-020 | Career portal CAPTCHA image (`p=captcha`) | Service operation | Candidates (public) | `modules/careers/CareersUI.php:1167-1178` |
| EP-021 | Career portal profile view and update (`p=registeredCandidateProfile`, `p=onRegisteredCandidateProfile`) | Service operation | Registered candidates | `modules/careers/CareersUI.php:1000-1200` |
| EP-022 | RSS job feed (`rss/index.php`, `m=rss`) | Report | Anyone holding the URL (public, unauthenticated) | `rss/index.php:11-18`; `modules/rss/RssUI.php:31-124` |
| EP-023 | XML job feed with selectable template (`xml/index.php`, `m=xml`, `t=<template>`) | Report | Anyone holding the URL (public, unauthenticated) | `xml/index.php:11-18`; `modules/xml/XmlUI.php:38-295`; `modules/xml/XmlUI.php:29-36` |
| EP-024 | Submission of the XML feed to configured job boards — described by the shipped feed configuration and the `xml_feeds` rows, but **not performed**: `submitXMLFeeds()` is a single hook dispatch with no submission code, and no file calls it | Platform event | Nothing in the delivered code; the entry point has no implementation (AN-020) | `lib/XmlJobExport.php:85-88`; `lib/XmlJobExport.php:30-49`; `db/cats_schema.sql` (`xml_feeds`, `xml_feed_submits`) |
| EP-025 | Installation and upgrade wizard (`installwizard.php`) | Screen | IT Operations, first installation or upgrade | `installwizard.php:1-40`; `modules/install/ajax/ui.php:1010-1178` |
| EP-026 | Installer actions: system check, database connectivity, schema load, optional components, mail settings, maintenance (`ajax.php?f=install:*`) | Service operation | The installer wizard | `ajax.php:132-160`; `modules/install/ajax/ui.php`; `modules/install/ajax/maint.php:1-37` |
| EP-027 | Installation test page (`installtest.php`) | Screen | IT Operations, unauthenticated | `installtest.php:14-70` |
| EP-028 | Queue processor run, one task per invocation (`QueueCLI.php`) | Platform event | Cron or operator | `QueueCLI.php:40-66`; `lib/QueueProcessor.php:138-247` |
| EP-029 | Database backup creation and download | Platform event | Administrator action in settings | `modules/settings/SettingsUI.php:2157-2188`; `modules/settings/ajax/backup.php:1-317`; `modules/install/backupDB.php:50-208` |
| EP-030 | Version check and news retrieval against catsone.com | Platform event | Any dashboard load, at most once a day; also called on login and on a settings change | `lib/NewVersionCheck.php:34-163`; `lib/NewVersionCheck.php:141-163`; call sites `modules/home/` (`home`), `modules/settings/` (`administration`, `changeNewVersionCheck`, `changeSiteName`, `newInstallFinished`), `modules/login/` (`attemptLogin`) |
| EP-031 | Résumé parsing request to the external SOAP service at `http://soap.resfly.com/parse.php` over plain HTTP | Service operation | A candidate uploading a CV, a recruiter adding one, or a bulk résumé import | `lib/ParseUtility.php:67-118`; `lib/ParseUtility.php:30-43`; `wsdl/parse.wsdl` (`soap:address`); `modules/careers/CareersUI.php:586`; `modules/candidates/CandidatesUI.php:1096`; `modules/import/` (`massImportDocument`) |

### Components

| Component | Kind | Responsibility | Implemented by |
|---|---|---|---|
| Front controller and module router | Component | Single entry script: loads configuration, starts the session, rejects state-changing POSTs without a valid CSRF token, gates on pending schema migrations, then dispatches `m=` to one module UI class. Module discovery is a directory scan cached in the session. Every module's request path evaluates a hook string through `eval()`. | `index.php:25-260`; `lib/ModuleUtility.php:30-119`; `lib/ModuleUtility.php:172-291`; `lib/Hooks.php:31-51` |
| AJAX dispatcher | Component | Second entry script: resolves `f=module:function` to `modules/<module>/ajax/<function>.php` or `ajax/<function>.php`, validates the CSRF token for logged-in POSTs, and wraps output in the hook and whitespace filters. During installation only `install` actions pass. | `ajax.php:20-190` |
| Module UI layer | Subsystem | Twenty-one modules, each a `*UI.php` class extending `UserInterface`, holding request handling and page rendering together. `CandidatesUI` (3,987 lines) and `SettingsUI` (3,691 lines) are the largest. `CandidatesUI` was read in full: it declares 45 methods and gates 26 request actions on `getUserAccessLevel` plus a hidden-candidate check before any candidate is touched. | `modules/`: 75 PHP files, 33,685 lines; `modules/candidates/CandidatesUI.php:35-3985`; `modules/settings/SettingsUI.php:35-3689` |
| Template and presentation toolkit | Layer | Server-side template rendering, datagrid generation and paging, form building and validation, header/footer and tab composition, and the hook registry that every screen evaluates. Shared by every module. | `lib/Template.php:17-221`; `lib/DataGrid.php:21-3164`; `lib/WebForm.php:59-1552`; `lib/TemplateUtility.php:24-1493`; `lib/Pager.php:17-486`; `lib/Hooks.php:17-52` |
| Browser script layer | Layer | Client-side behaviour: datagrid filters, calendar rendering, rich-text editing (SunEditor), chart rendering (Chart.js), form validation, career-portal forms. | `js/`: 39 files, 11,500 lines; `js/chartjs/`; `js/suneditor/`; `js/charts.js` |
| Legacy domain and data-access library | Layer | The system's centre of gravity: entity persistence, search, statistics, export, import helpers, and the MySQLi wrapper every query passes through. | `lib/`: 74 PHP files, 41,415 lines, 1,296 definitions; `lib/DatabaseConnection.php:17-749` |
| Session, identity and access control | Component | Session establishment and CSRF tokens, password hashing with migration of legacy hashes, login history, force-logout, per-action ACL resolution over the access-level ladder, optional LDAP bind. | `lib/Session.php:20-1183`; `lib/Users.php:40-1245`; `lib/ACL.php:12-92`; `lib/LDAP.php:8-141`; `lib/HashUtility.php:17-129` |
| Candidate authorization | Component | The one centralised authorisation rule: a candidate record and its attachments are reachable only by the recorder/owner, administrators, and the hiring manager of a job order the candidate is in. | `lib/CandidateAuthorization.php:9-61`; `modules/attachments/AttachmentsUI.php:44-70` |
| Candidate, job order and pipeline management | Component | Create, edit, delete and search of candidates and job orders; pipeline membership; status transitions and status history; ratings; duplicate detection and merge. Status change to Placed decrements the job order's openings; moving off Placed increments it. | `lib/Candidates.php:25-1868`; `lib/JobOrders.php:35-856`; `lib/Pipelines.php:20-764`; `lib/JobOrderStatuses.php:40-169` |
| Company, department and contact management | Component | Companies (Cuba Corp's departments), their sub-departments, and the contacts attached to them. | `lib/Companies.php:30-731`; `lib/Contacts.php:23-878` |
| Activity and calendar | Component | Activity entries against any data item, the event calendar with reminders, and the scheduled reminder e-mail. | `lib/ActivityEntries.php:42-632`; `lib/Calendar.php:36-970`; `modules/calendar/tasks/Reminders.php:17-130` |
| Attachment store and text extraction | Component | Writes uploads into a hashed directory under `upload/` with mode `0777`, records MD5 and size, extracts plain text for indexing, de-duplicates by hash, streams a file back on retrieval, and removes attachment directories on delete. | `lib/Attachments.php:23-1341`; `lib/FileUtility.php:26-595`; `lib/DocumentToText.php:20-566`; `lib/FileCompressor.php:30-1551` |
| Résumé parsing client | Component | Posts the extracted text of a CV to a fixed third-party SOAP endpoint over plain HTTP and maps the returned fields onto candidate attributes. It gates only on whether the PHP SOAP extension is loaded. | `lib/ParseUtility.php:24-194`; `wsdl/parse.wsdl`; `wsdl/status.wsdl` |
| Search | Component | Keyword, name, phone, e-mail and résumé-text search over candidates, companies, contacts and job orders, with saved searches and an optional Sphinx path. | `lib/Search.php:26-2011`; `lib/DatabaseSearch.php:17-445`; `lib/SavedLists.php:17-598` |
| Mail composition and delivery | Component | Sends notification and status-change e-mail through PHP mail, sendmail or SMTP from configurable templates, and logs every message. | `lib/Mailer.php:39-356`; `lib/EmailTemplates.php:19-353` |
| Statistics, dashboards, reports and charts | Component | Counts, submissions, placements, EEO and job-order reports as HTML and PDF, dashboard pipeline data, and the server-side chart payload behind Chart.js. | `lib/Statistics.php:20-957`; `lib/Dashboard.php:19-240`; `lib/Charts.php:15-144`; `modules/reports/ReportsUI.php:18-634` |
| Import and export | Component | Delimited-file and bulk-résumé import with per-run error reporting and revert; CSV export of any data item type. Bulk résumé import is the second path that hands a CV to the outbound parser. | `modules/import/ImportUI.php:30-2168`; `lib/CandidatesImport.php:5-58`; `lib/CompaniesImport.php:5-57`; `lib/ContactsImport.php:5-55`; `lib/Export.php:22-153`; `modules/export/ExportUI.php:16-133` |
| Careers portal | Subsystem | The public, unauthenticated job board: vacancy list and detail rendered from a template held in the database, optional candidate registration and login with CAPTCHA, résumé upload and application submission into the pipeline. | `modules/careers/CareersUI.php:31-2164`; `careers/index.php:1-19`; `lib/CareerPortal.php:19-425`; `modules/careers/DefaultTemplate.php` |
| Job feeds (RSS and XML) | Component | Publishes every shared job order as RSS and as templated XML to any unauthenticated caller, replaces template placeholders from the `joborder` row, and records each feed fetch. It does not publish outward: the submission method is a hook dispatch with no body and no caller. | `modules/rss/RssUI.php:17-125`; `modules/xml/XmlUI.php:24-296`; `lib/XmlJobExport.php:17-199`; `modules/xml/xml_templates/` |
| Installer, schema and migrations | Subsystem | First-run installation (system check, database connectivity, schema load, optional components, mail, localization), upgrade of an existing installation, and per-module schema migration applied on demand. Database backup and restore run through the same module. | `installwizard.php:1-40`; `modules/install/Schema.php:13-2337`; `modules/install/ajax/ui.php:1010-1178`; `db/cats_schema.sql`; `lib/SchemaMigrationStatus.php:12-126`; `modules/install/scripts/` |
| Queue and scheduled tasks | Component | A database-backed task queue: a CLI runner takes the next ready task, sets a lock, records the response, and periodically cleans up errored and old queues. One task is registered as recurring. | `QueueCLI.php:1-90`; `lib/QueueProcessor.php:19-625`; `modules/queue/tasks.php:1-22`; `modules/queue/lib/Task.php:12-77`; `modules/queue/tasks/CleanExceptions.php:17-77` |
| Version check and telemetry client | Component | Once a day, and on login and settings changes, posts installation identity and usage counts to catsone.com over a plain socket and stores the returned version notice for the dashboard. | `lib/NewVersionCheck.php:20-201`; `lib/NewVersionCheck.php:34-134`; `lib/NewVersionCheck.php:174-200` |
| Modernised entity layer | Component | A partial namespaced rewrite: PSR-4 repositories for Company and JobOrder, and the quick-action menu objects. The only code autoloaded through Composer. | `src/OpenCATS/Entity/`: 6 files; `src/OpenCATS/UI/`: 3 files; `composer.json:26-30` |
| Automated test suites | Component | PHPUnit unit and integration suites, a Behat behavioural suite with a security profile, and the scripts that stand up the two-database test topology. | `src/OpenCATS/Tests/`: 48 files, 7,803 lines; `test/`: 24 files, 4,297 lines; `phpunit.xml.dist`; `test/behat.yml` |

## Technology and Size
One language stack, no application framework. Every area runs on the same PHP 8.4/8.5 runtime against MariaDB through hand-written SQL. Sizes are the measured outline of the tree at the commit read, not an estimate.

| Area | Language | Platform and frameworks, with version | Files | Anchor |
|---|---|---|---|---|
| Repository root (front controllers, configuration, version constants) | PHP | PHP 8.4.27 and 8.5.12; no framework | 8 PHP of 29 (1,819 lines) | `index.php`; `ajax.php`; `QueueCLI.php`; `installwizard.php`; `installtest.php`; `config.php`; `constants.php`; `composer.json:5-8`; `.github/workflows/ci.yml:18` |
| `lib/` — legacy domain and data-access library | PHP | PHP; MySQLi extension; no framework | 74 of 77 (41,415 lines, 1,296 definitions) | `lib/`; `lib/DatabaseConnection.php:88-124` |
| `modules/` — screens, AJAX handlers, public portal | PHP, JavaScript, `.tpl` templates | PHP; Bootstrap 5.3.8 assets for installer and careers; Gregwar CAPTCHA 2.1.1; FPDF 1.9 | 75 PHP of 218 (33,685 lines, 633 definitions) | `modules/`; `composer.json:5-13`; `db/cats_schema.sql` (`career_portal_template`) |
| `ajax/` — back-office AJAX handlers | PHP | PHP; no framework | 21 (1,591 lines) | `ajax/` |
| `js/` — browser scripts and bundled libraries | JavaScript | jQuery 1.3.2; Chart.js 4.5.1; SunEditor 3.3.3 | 39 of 50 (11,500 lines, 446 definitions) | `js/`; `js/chartjs/README.md:1-21`; `js/suneditor/README.md:1-26` |
| `src/OpenCATS/` — modernised entity layer and test suites | PHP | PHP; Composer PSR-4 autoload; PHPUnit 13.1.11; Behat 3.31 | 9 own + 48 test (8,690 lines) | `src/OpenCATS/`; `composer.json:17-26`; `phpunit.xml.dist` |
| `test/` — behavioural suite and fixtures | PHP, Gherkin | Behat 3.31, Mink 1.13 with BrowserKit and Selenium2 drivers | 24 of 54 (4,297 lines, 308 definitions) | `test/behat.yml`; `test/features/`; `test/data/` |
| `db/` — schema and seed data | SQL | MariaDB, InnoDB, `utf8mb4` / `utf8mb4_unicode_ci` | 3 | `db/cats_schema.sql`; `db/cats_demo_data.sql`; `db/upgrade-zipcodes.sql` |
| `docker/` — container stack | YAML, Dockerfile, nginx configuration | nginx (`prooph/nginx:www`); MariaDB; PHP base image `opencats/php-base:8.4.27`; phpMyAdmin | 5 | `docker/docker-compose.yml:1-40`; `docker/docker-compose-test.yml`; `docker/nginx-opencats.conf`; `docker/php/Dockerfile` |
| `.github/` — continuous integration | YAML | GitHub Actions; `shivammathur/setup-php`; matrix PHP 8.4.27 / 8.5.12 | 7 | `.github/workflows/ci.yml:1-30`; `.github/workflows/pr-title-validation.yml` |
| `config/` — Sphinx configuration | Sphinx configuration | Sphinx (version not stated in the tree) | 2 | `config/sphinx/sphinx.conf`; `config/sphinx/STOPWORDS` |
| `scripts/` — operational shell helpers | Shell, PHP | Bash; Sphinx indexer and searchd | 13 (341 lines of PHP) | `scripts/sphinx_reindex.sh`; `scripts/storeDeletedAttachments.sh`; `scripts/makeBackup.php` |
| `wsdl/` — résumé-parser contracts | XML (WSDL) | SOAP 1.1; PHP `SoapClient` | 2 | `wsdl/parse.wsdl`; `wsdl/status.wsdl` |
| `careers/`, `rss/`, `xml/` — public entry stubs | PHP | PHP | 3 (one each) | `careers/index.php`; `rss/index.php`; `xml/index.php` |
| `attachments/`, `upload/`, `temp/`, `reports/` — runtime directories with `.htaccess` access rules | `.htaccess`, placeholder | Apache `.htaccess` directives — which do not take effect under nginx, the production web server (stakeholder answer 2026-12-03) | 5 | `upload/.htaccess`; `attachments/.htaccess`; `temp/.htaccess`; `reports/index.html`; `docker/nginx-opencats.conf` |
| `images/` — static images | binary | n/a | 296 | `images/` |
| `docs/` — delivery and process documents | Markdown | n/a | 3 of 6 by this project's roles | `docs/`; `docs/CONTRIBUTING.md` |
| `optional-updates/` — optional Sphinx add-on | Markdown, PHP, configuration | Sphinx | 3 (224 lines) | `optional-updates/latest-sphinx-search/` |
| `.iari/` — owner's brief | Markdown | n/a | 1 | `.iari/README.md` |

Dependency manifest: `php ^8.4.1`, `ext-mbstring`, `gregwar/captcha 2.1.1`, `neutron/sphinxsearch-api ^2.0.8`, `phpmailer/phpmailer ^7.1.1`, `setasign/fpdf ^1.9.0`, `twbs/bootstrap ^5.3.8`; development: `behat/behat ^3.31.0`, `behat/mink ^1.13.0`, `friends-of-behat/mink-extension ^2.7.5`, `behat/mink-browserkit-driver ^2.3.0`, `lullabot/mink-selenium2-driver ^1.7.4`, `phpunit/phpunit ^13.1.11` (`composer.json:5-26`).

## Persistent Data
| Store | Kind | Data manager | Anchor |
|---|---|---|---|
| MariaDB database `cats` — 40 InnoDB tables covering candidates, job orders, pipelines, activities, attachments metadata, users, settings, career-portal templates, queue and system state | Relational schema | `lib/DatabaseConnection.php` (MySQLi, hand-built SQL, one connection) | `db/cats_schema.sql`; `lib/DatabaseConnection.php:88-124` (`candidate`, `joborder`, `candidate_joborder`, `attachment`, `user`, `settings`, `xml_feeds`, `xml_feed_submits`, `sph_counter`, `system`) |
| Uploaded files: CVs, profile images and attachment payloads in hash-named directories under `upload/`, written world-writable and, in production, served directly over HTTP — production runs nginx, which does not read `upload/.htaccess`, so the directory's access rule does not apply | Record file | `lib/Attachments.php`, `lib/FileUtility.php` | `lib/FileUtility.php:455-480`; `lib/FileUtility.php:491-539`; `lib/Attachments.php:1239-1324`; `upload/.htaccess:1-10`; `docker/nginx-opencats.conf:9-11`; stakeholder answer 2026-12-03 |
| Career-portal page templates and their per-section HTML, editable from the admin screens and read on every public page render | Relational schema | `lib/CareerPortal.php` | `lib/CareerPortal.php:51-191`; `db/cats_schema.sql` (`career_portal_template`, `career_portal_template_site`) |
| PHP session store holding the `CATS` session object, module registry, hooks, CSRF token and `careerPortalCandidateID` | Record file | `lib/Session.php` (session handler configured by PHP) | `lib/Session.php:20-1183`; `index.php:47-50`; `modules/careers/CareersUI.php:1450-1460` |
| `config.php` — database credentials, auth mode, mail, Sphinx and LDAP settings, time zones and countries, loaded by every entry script and rewritten in place by the application when a setting changes | Record file | included directly by each entry point; written by `lib/CATSUtility.php` | `config.php:1-251`; `lib/CATSUtility.php` (`changeConfigSetting`) |
| `modules.cache` — serialized module and hook registry, written when `CACHE_MODULES` is true (it is false as shipped) | Structured document | `lib/ModuleUtility.php` | `lib/ModuleUtility.php:196-210`; `config.php:176-180` |
| Queue status and cleanup marker files (`QUEUE_STATUS_FILE`, `QUEUE_CLEANUP_FILE`) recording last run and last cleanup | Record file | `QueueCLI.php` | `QueueCLI.php:52-60`; `modules/queue/constants.php:1-28` |
| Sphinx full-text index and delta counter, maintained by the shell scripts; dormant because `ENABLE_SPHINX` is false | Structured document | `scripts/sphinx_*.sh`, `config/sphinx/sphinx.conf` | `scripts/sphinx_reindex.sh`; `config/sphinx/sphinx.conf`; `config.php:78-85`; `db/cats_schema.sql` (`sph_counter`) |
| Database backup archives produced by the settings module and stored as attachments (`catsbackup` content type), denied to direct HTTP fetch by name in the nginx configuration | Record file | `modules/install/backupDB.php`, `lib/Attachments.php` | `modules/install/backupDB.php:50-208`; `lib/Attachments.php:398-402`; `modules/attachments/AttachmentsUI.php:80-96`; `docker/nginx-opencats.conf:9-11` |
| Uploaded-file staging directory `temp/`, used for text extraction and temporary files, and `upload/addcandidate/`, which holds a CV between upload and the candidate record being saved | Record file | `lib/FileUtility.php` | `lib/FileUtility.php:190-202`; `config.php:58-61`; `temp/.htaccess`; `modules/candidates/CandidatesUI.php` (`checkParsingFunctions`, `getUploadFileFromPost('addcandidate', ...)`) |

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
| `README.md` | Project identity; pointer to the external documentation site, forums and the modernisation roadmap; states that the fork targets PHP 8.4/8.5 | Current — its two PHP claims match the dependency manifest and the CI matrix | `README.md:1-39`; `composer.json:6`; `.github/workflows/ci.yml:18` |
| `CONTRIBUTING.md` | Upstream contributor guide, inherited with the fork: coding, database, frontend and test conventions, the pull-request title format, the review expectations. Its first line, added for this fork, points to `docs/CONTRIBUTING.md` | Current — the conventions it describes are the ones the code follows | `CONTRIBUTING.md:1-13`; `docs/CONTRIBUTING.md:1-5`; `.github/workflows/pr-title-validation.yml` |
| `LICENSE.md` | Dual licensing: OpenCATS code under MPL 2.0, original CATS code under CATS Public License 1.1a, whose Exhibit B requires the Cognizo copyright notice and the "Powered by CATS" link retained on every rendered page | Current — the notice obligation is carried in the code | `LICENSE.md:1-5`; `constants.php:23` (`COPYRIGHT_HTML`) |
| `Security.MD` | Vulnerability disclosure route (GitHub private advisory, CVE requested before publication) and the standing warning that Composer dependencies need periodic review | Current | `Security.MD:1-29` |
| `FEATURE_REQUESTS.md` | Features requested upstream and deliberately **not** planned — including Google SSO (#632) and hierarchical staff/manager permissions (#487), which bound what the delivered system does not have | Current — declares absence, and the absence matches the code: no SSO path exists beside `AUTH_MODE`'s `sql`/`ldap` | `FEATURE_REQUESTS.md:1-31`; `config.php:18-21` |
| `issue_template.md` | Upstream bug-report form | Outdated — asks "WAMP or LAMP?" and "What version of PHP and MySQL", with no field for the supported PHP 8.4.27/8.5.12 pair or MariaDB, and describes a deployment model the fork's own container stack replaces | `issue_template.md:1-13`; `.github/workflows/ci.yml:18`; `docker/docker-compose-test.yml:1-22` |
| `README-testing.md` | The test topology: `opencatsdb` on 3306 for functional and Behat work, `integrationtestdb` on 3307 dropped and rebuilt per run by `DatabaseTestCase`; how to run each suite locally; which PHP extensions and external tools the base image carries; how to publish a new base image | Current | `README-testing.md:1-71`; `docker/docker-compose-test.yml:1-64`; `docker/php/Dockerfile:1-60` |
| `CHANGELOG.MD` | The upstream release history down to `0.9.3-3` (2016-11-22), then the original CATS changelog by author initials back to 2006 — the only narrative of what upstream removed and reworked | Contradicted by the code — its newest entry is `0.9.3-3 (2016-11-22)` while the running code declares `CATS_VERSION` `0.12.0` | `CHANGELOG.MD:1-30`; `constants.php:20` |
| `optional-updates/latest-sphinx-search/README.MD` | How to add Sphinx full-text search after a normal install, plus the sample `sphinx.conf` it refers to | Outdated — it tells the reader to configure Sphinx *after* a normal installation and presents the sample files as things to install, while the code already carries the Sphinx path, ships the same configuration in `config/sphinx/`, and needs only `ENABLE_SPHINX` set to true; the README's own note that search "is already included in `lib/Search.php`" contradicts its install-afterwards instruction | `optional-updates/latest-sphinx-search/README.MD:1-6`; `config/sphinx/sphinx.conf`; `config.php:78-85`; `lib/Search.php:1776-1970` |
| `docs/CONTRIBUTING.md` | The fork's change contract: the change-request label set with who raises and who reads each label, the branching and deployment rules, test conventions, code conventions quoted from the file that establishes each, and the review checklist including the CV-authorisation and EU-residency checks | Current | `docs/CONTRIBUTING.md:1-140` |
| `docs/career-portal-authentication.md` | The candidate authentication contract of the public careers page: the `p=candidateLogin` endpoint on both `index.php` and `careers/index.php`, the router also accepting `p` in POST data, CAPTCHA consumed before the candidate lookup, session-ID rotation with only `careerPortalCandidateID` kept server-side, logout, no remember-me cookie, and the optional nginx throttling policy | Current | `docs/career-portal-authentication.md:1-40`; `modules/careers/CareersUI.php:76` (`$p` accepted from `$_GET` then `$_POST`), `:107` (`candidateLogin` branch), `:1128-1157` (CAPTCHA, then `session_regenerate_id`), `:1450-1460` (`$_SESSION['careerPortalCandidateID']`) |
| `docs/chart-migration.md` | The chart-rendering migration audit: which graph endpoints were live and which dead, the data contracts behind each (`Dashboard::getPipelineData`, `Statistics::getPipelineData`, `Statistics::getEEOReport`, `Statistics::getJobOrderReport`), the deletion manifest including all of `lib/artichow/` and `modules/graphs/`, and the Chart.js provenance | Current — the deleted paths are absent from the tree and the replacements are present | `docs/chart-migration.md:1-260`; `lib/Charts.php:15-144`; `js/charts.js`; `js/chartjs/README.md:1-21` |
| `docs/security/idor-assessment.md` | The authorization assessment and its fixes: tag administration, job-order attachment deletion, hidden candidates filtered out of pipelines, candidate email/phone lookups, administrator-only export, and parent authorization for rating and activity endpoints. Records the ACLs it judged — `pipelines.editRating`, `joborders.hidden`, `candidates.edit`/`.delete`, `contacts.editActivity` | Current — the guards it says it added are in the code | `docs/security/idor-assessment.md:1-160`; `modules/export/ExportUI.php:28-39`; `modules/lists/ajax/editListName.php:26-31` |
| `docs/artifacts/environment/development-case.md` | A committed markdown copy of the Development Case, held in the repository rather than only as a process artifact | Contradicted by itself — the copy is faithful to the governing Development Case and inherits that document's own unresolved inconsistency: the prose declares the Business Reviewer **not active** and the review sequence as Reviewer → Management Reviewer → Review Coordinator, while the workflow diagram in the same text still routes every phase through `Reviewer → Business Reviewer → Management Reviewer → Review Coordinator`. Two copies of one document also drift apart the moment either is edited | `docs/artifacts/environment/development-case.md` (Roles and Ownership table; the `@startuml` workflow diagram's final partition); cf. Development Case, Roles and Ownership |
| `js/chartjs/README.md` | Provenance of the bundled Chart.js 4.5.1: source tarball, SHA-512, MIT licence, the separate `@kurkle/color` notice, the no-CDN/no-npm rule, and the upgrade procedure | Current | `js/chartjs/README.md:1-21`; `js/chartjs/chart.umd.min.js`; `js/chartjs/COLOR-LICENSE.md` |
| `js/suneditor/README.md` | Provenance of the bundled SunEditor 3.3.3: source tarball, SHA-512, the three files copied, and the warning to re-check `../suneditor-manager.js` against the new API before upgrading | Current | `js/suneditor/README.md:1-26`; `js/suneditor/suneditor.min.js`; `js/suneditor-manager.js` |

**What the documents do not cover.** The delivery documents the careers portal, the charts, the authorization model, the test topology and the licensing. It has no document at all for four parts that the code carries: the scheduled queue (`QueueCLI.php`, `lib/QueueProcessor.php`, `modules/queue/tasks/`), the XML and RSS job feeds (`modules/xml/`, `modules/rss/`, `wsdl/`), the Sphinx full-text path (`lib/Search.php`, `config/sphinx/`, `scripts/sphinx_*.sh`), and the installer and upgrade machinery (`modules/install/`, `db/cats_schema.sql`, `modules/install/scripts/`). No user-facing documentation ships in the repository either: `README.md` sends the reader to an external documentation site, so the operating and installation instructions for the system as this fork runs it are not part of the delivery.

## History
| Area | Commits read and period | What was removed or reworked | Reading | Commits |
|---|---|---|---|---|
| Whole repository | 40 commits, 2026-10-02 to 2026-12-02; older history exists beyond them. Commits carrying the message `upsert System Inventory` are this process's own artifact writes and are excluded from every reading below — they are history of the record, not of the system. | — | Stable (as a baseline view of everything; the areas below differ sharply) | `896cd86`, `5ac7c92`, `27936aa`, `15060ec`, `31780fc`, `fd462bc`, `b10f4dc`, `a37909b`, `ed4555b`, `94f2aea`, `3509b17`, `30472b3` |
| `modules/` (all modules) | 30 commits, 2026-09-18 to 2026-12-02 | Artichow graphs replaced by Chart.js (`c992a6d`, `8a46a65`); CKEditor replaced by SunEditor (`3509b17`); every module converted to Bootstrap 5.3 (`44393d1`, `c4bf193`, `a57b087`, `4da341a`); multi-tenant site support removed (`20cc753`) | Unstable | `31780fc`, `b10f4dc`, `7f3a576`, `47dea18`, `ba1d578`, `94f2aea`, `3509b17`, `af90adb`, `1cf4fa3`, `c992a6d`, `4da341a`, `a57b087`, `c4bf193`, `44393d1` |
| `modules/careers/` — careers portal | 20 commits, 2026-03-04 to 2026-11-12 | XSS hardening across output surfaces (`56363da`, `81c630d`); CSRF protection for state-changing requests (`6223ab5`); CAPTCHA added to applications (`20fcaf1`); candidate authentication hardened and session rotation added (`1cf4fa3`); public-vacancy eligibility enforced (`7f3a576`); legacy licensing removed (`e422abf`) | Unstable | `7f3a576`, `1cf4fa3`, `a57b087`, `dcb46a8`, `8b0dd61`, `20fcaf1`, `5276ec0`, `e422abf`, `9db9d3f`, `34b2701`, `81c630d`, `56363da`, `6223ab5` |
| `lib/` — legacy library | 30 commits, 2026-07-09 to 2026-12-02 | Artichow removed from the tree (`c992a6d`); centralised candidate/attachment authorisation introduced (`972f81a`); utf8mb4 migration (`9c5653f`); multi-tenant site support removed (`20cc753`); licence headers and SVN remnants removed (`be93937`) | Unstable | `31780fc`, `fd462bc`, `b10f4dc`, `e8ce480`, `ba1d578`, `94f2aea`, `c992a6d`, `5b8ec28`, `9eba150`, `0f7d7c4`, `be93937`, `eeaa82f`, `972f81a`, `78cc21e`, `1f73423`, `b83a234`, `9c5653f` |
| `modules/install/` — installer, schema and migrations | 20 commits, 2026-07-08 to 2026-10-21 | Installer rebuilt for PHP 8.4.1/8.5 (`eeaa82f`); migrations reordered to run before installer questions (`fad9f71`); pending-migration gate added (`78cc21e`) then restricted to the install wizard (`1f73423`); schema snapshot formatting and nullable definitions normalised (`b41e7f1`); upgrade tests added (`5500bee`) | Unstable | `94f2aea`, `af90adb`, `4da341a`, `903c8c8`, `e9c5616`, `5500bee`, `07b45f6`, `eeaa82f`, `fdb8a30`, `9c5653f`, `fad9f71`, `b41e7f1` |
| `src/OpenCATS/` — entity layer and test suites | 30 commits, 2026-07-08 to 2026-12-02 | Selenium driver modernised for Chrome 153 (`91733be`); test coverage extended with the Bootstrap work (`9eba150`); entity-layer tests added alongside each authorisation fix | Consolidating — growth is additive (tests and entities), not rework of existing behaviour | `31780fc`, `fd462bc`, `b10f4dc`, `71469f0`, `7f3a576`, `ba1d578`, `6334ce9`, `91733be`, `af90adb`, `5500bee` |
| `modules/xml/` — XML job feed | 11 commits, 2011-02-21 to 2026-09-03 | Last functional change was a typo fix in `indeed.xtpl` (2024) and CDATA handling (2022); the 2026 commits are line-ending, licence-header and multi-tenant removal only. No commit adds or repairs an outbound submission: the method that would perform one has never had a body. | Stable — four substantive changes in fifteen years | `be93937`, `20cc753`, `31ab03c`, `e3f9d2e`, `e14d02e`, `fe4df3a`, `a43e70e`, `54333e0`, `0d12944`, `26e291d` |
| `modules/queue/` — queue and scheduled tasks | 6 commits, 2011-02-21 to 2026-09-03 | Dead ASP-era code removed from `tasks.php` (2017, `86b2a01`); `Sphinx.php` deleted with its dead reference (2017, `97a9303`); nothing functional added since the 2011 import | Stable — the queue is untouched machinery, not a place the team works | `be93937`, `20cc753`, `a85053e`, `86b2a01`, `97a9303`, `26e291d` |
| `upload/` — attachment storage guard | 3 commits, 2013-04-17 to 2023-10-06 | The directory's access control was **added** as this allow-list in 2013 (`bd7371d`, "add access control for upload directory") and has never been replaced by a deny. The list was later widened and synchronised with the uploader's own extension list (`86f2fcc`, "Sync lists of allowed formats in FileUtility.php and .htaccess files"), and one further security pass touched it (`8c82b8a`). Three commits in thirteen years: nobody has revisited whether document files should be web-readable at all. | Consolidating — the guard is settled, and it settles on publication | `bd7371d`, `86f2fcc`, `8c82b8a` |

## Anomalies
Each anomaly is a risk with its evidence; the Project Manager carries these into the Risk List.

| ID | Anomaly | Kind | Evidence | Likelihood | Impact |
|---|---|---|---|---|---|
| AN-001 | Four subsystems carry no documentation at all: the scheduled queue, the XML and RSS job feeds, the Sphinx search path, and the installer/upgrade machinery. Nobody taking over can learn from the delivery how they behave or when they run. | Missing from the delivery | `QueueCLI.php:1-90`; `lib/QueueProcessor.php:19-625`; `modules/xml/XmlUI.php:24-296`; `modules/rss/RssUI.php:17-125`; `lib/Search.php:1776-1970`; `modules/install/Schema.php:13-2337`; the Documentation section's list of documents | likely | high |
| AN-002 | No operating, installation or restore procedure ships in the repository. `README.md` points to an external site; the only restore path in the tree is the installer's backup-restore branch, and its use is undocumented. The stakeholder requires IT Operations to restore a full backup on a clean server in under two hours without a developer. | Missing from the delivery | `README.md:1-39`; `installwizard.php` (restore branch); `modules/install/backupDB.php:50-208`; `.iari/README.md:21` | likely | high |
| AN-003 | **Candidate CVs are retrievable directly over HTTP in production.** Uploads are written under the web root at `upload/<hashed dir>/<original filename>` and are reachable by URL with no session and no authorisation check, which bypasses `CandidateAuthorization` entirely. **Decided 2026-12-03.** Asked which web server answers in production, the stakeholder answered **"yes nginx"**. nginx does not read `.htaccess`, and the shipped nginx configuration denies only the backup archives, so the guard in `upload/.htaccess` — which in any case grants access to `pdf`, `doc`, `docx`, `rtf` and `odt` rather than denying it — does not apply at all. The hash-named directory makes a URL unguessable; it does not make the file private to anyone who has one, from browser history, a proxy log, a forwarded link or a former employee. The write path also creates the directory `0777` and chmods the file `0777`. | Short of the owner's brief | `upload/.htaccess:1-10`; `lib/FileUtility.php:455-480`; `lib/FileUtility.php:491-539`; `lib/Attachments.php:1239-1324`; `docker/nginx-opencats.conf:9-11`; `docker/docker-compose.yml:4-12`; stakeholder answer 2026-12-03; `.iari/README.md:27` | likely | high |
| AN-004 | The system contacts `www.catsone.com` over a plain socket on port 80 and sends the site name, an installation UID, PHP version, `SERVER_SOFTWARE`, the user agent and the active-user count, from ordinary dashboard use and again on login and on settings changes, at most once a day. **Decided 2026-12-02.** Asked whether it should be disabled for this installation, the stakeholder answered **"Nothing is disabled"**: the version check and its payload stay as they are. | Inferior quality | `lib/NewVersionCheck.php:174-200`; `lib/NewVersionCheck.php:58-100`; `lib/NewVersionCheck.php:141-163`; `db/cats_schema.sql` (`system`, `disable_version_check`) | likely | moderate |
| AN-005 | Résumé parsing sends the whole text of a candidate's CV in plain text to a third-party service at a fixed address baked into the WSDL — `http://soap.resfly.com/parse.php` — reachable from the public careers portal, the back-office candidate screen and bulk import. The gate that appears to control it, `PARSING_ENABLED`, is defined false in `config.php` but is never read by the parsing class, which gates only on whether the PHP SOAP extension is loaded; the flag therefore documents an intent the code does not implement. **Decided 2026-12-03.** Asked whether the service is still a live vendor relationship and whether production loads the SOAP extension, the stakeholder answered: **"If the SOAP extension is loaded in production, every CV that reaches either path leaves the EU in plain text today, whatever PARSING_ENABLED says."** The exposure is therefore recorded as this states it: plain-text candidate data crosses to the third-party host whenever the extension is present, regardless of the configuration flag, and no control in the tree restricts it to a particular environment. | Short of the owner's brief | `wsdl/parse.wsdl` (`soap:address location="http://soap.resfly.com/parse.php"`); `lib/ParseUtility.php:67-118` (CV contents sent as the `contents` part); `lib/ParseUtility.php:30-43`; `lib/ParseUtility.php:69-71`; `lib/CATSUtility.php:643-651` (`isSOAPEnabled`); `config.php:27` (`PARSING_ENABLED`, false); call sites `modules/careers/CareersUI.php:586`, `modules/candidates/CandidatesUI.php:1096`, `modules/import/` (`massImportDocument`); stakeholder answer 2026-12-03; `.iari/README.md:20` | likely | high |
| AN-006 | `CHANGELOG.MD` stops at `0.9.3-3 (2016-11-22)` while the code declares `CATS_VERSION` `0.12.0`. The only narrative of what upstream changed ends six years and several releases before the code in the tree. | Document contradicted by the code | `CHANGELOG.MD:1-30`; `constants.php:20` | likely | moderate |
| AN-007 | The Development Case exists twice: as the process artifact and as a committed copy at `docs/artifacts/environment/development-case.md`. The copy inherits the governing document's own contradiction — the Roles table declares the Business Reviewer inactive while the workflow diagram routes every phase through that reviewer. Two files edited separately will drift. | Document contradicted by the code | `docs/artifacts/environment/development-case.md`; Development Case, Roles and Ownership; the DC workflow diagram's final partition | likely | moderate |
| AN-008 | The Development Case cites a "942-entry tree"; the repository measures 948 entries at the commit read. Small in itself, but it is a stale count in the document the whole process is tailored by. | Document contradicted by the code | Development Case, Tailoring rationale table; the repository tree measurement of 948 entries | likely | low |
| AN-009 | The public careers portal builds whole pages by string concatenation: `careersPage()` alone is about 1,030 lines and issues several hundred `str_replace` calls against templates stored in the database. The code itself records that output escaping is inconsistent on this path. | Exceptional entity | `modules/careers/CareersUI.php:57-1085`; the inline note at the application handler (`onApplyToJobOrder`) about escaping attributes, textarea and title consistently | likely | moderate |
| AN-010 | `eval()` is the hook-dispatch mechanism in the request path: `Hooks::get()` returns a string assembled from `$_SESSION['hooks']` and every module, the front controller, the AJAX dispatcher, the library and the upload path evaluate it. When the session carries no hooks the class returns the literal `'return true;'`, so the same construct silently means two different things depending on session state. Field assignment in the career-portal profile update is likewise performed by building an `eval()` string from a POST field name. | Suspicious coding style | `lib/Hooks.php:31-51`; `index.php:232`; `ajax.php:180`; `lib/ModuleUtility.php:52`; `lib/FileUtility.php:455-480`; `modules/careers/CareersUI.php:1050-1070` | possible | high |
| AN-011 | The delivered application is large, monolithic and unbalanced: `lib/DataGrid.php` is 3,169 lines with 48 methods, `modules/candidates/CandidatesUI.php` 3,987 lines with 45 methods, `modules/settings/SettingsUI.php` 3,691 lines with 70 methods. Request handling, authorisation, SQL composition and HTML generation sit in the same class. | Exceptional entity | `lib/DataGrid.php:21-3164`; `modules/candidates/CandidatesUI.php:35-3985`; `modules/settings/SettingsUI.php:35-3689` | likely | moderate |
| AN-012 | The queue ships two near-identical `Task` base classes (`modules/queue/lib/Task.php` and `modules/queue/tasks/lib/Task.php`, 16 definitions each), two `tasks.php` registries, and two sample tasks, while the live registry registers only `CleanExceptions`. Dead scaffolding sits in the same directory as the one live task. | Suspicious coding style | `modules/queue/lib/Task.php:12-77`; `modules/queue/tasks/lib/Task.php:12-76`; `modules/queue/tasks/SampleTask.php:29-87`; `modules/queue/tasks/SampleRecurring.php:44-117`; `modules/queue/tasks.php:1-22`; `modules/queue/tasks/tasks.php:1-20` | likely | low |
| AN-013 | `FileUtility::recursivelyRemoveDirectory()` calls `recursivelyRemoveDirectory()` as a bare global function instead of `self::`, and no global function of that name exists in the tree. The recursion therefore aborts with a fatal error on the first nested subdirectory, while removal of top-level files succeeds — so attachment and temporary-directory cleanup fails silently by halves. Three call sites reach it: `FileUtility::_checkReadWrite`, `Attachments::delete` and `Attachments::deleteAll`. | Inferior quality | `lib/FileUtility.php:93-130` (bare call inside the `is_dir` branch); `lib/Attachments.php:319`; `lib/Attachments.php:378`; `src/OpenCATS/Tests/UnitTests/FileUtilityTest.php` (`tearDown`) | possible | moderate |
| AN-014 | `installtest.php` is an unauthenticated page that runs the installer's system checks, including a live database connection probe against the configured credentials, and nothing removes or blocks it after installation completes: the file carries no session or ACL check, and `docker/nginx-opencats.conf` denies only the backup archives. | Inferior quality | `installtest.php:11-40`; `installtest.php:143-155`; `lib/InstallationTests.php:26-119`; `lib/InstallationTests.php:346-601`; `docker/nginx-opencats.conf:9-11` | likely | moderate |
| AN-015 | `config.php` is committed with working defaults for the local stack: database user and password `dev`/`dev`, an SMTP user and password, and an LDAP bind DN with password `password`. The application also rewrites this same file at runtime when settings change, so production credentials live in a version-controlled file that the application edits in place. | Suspicious coding style | `config.php:14-17`; `config.php:145-170`; `config.php:186-193`; `lib/CATSUtility.php` (`changeConfigSetting`, rewrites `config.php` and invalidates OPcache); `docker/docker-compose.yml:22-32` | possible | moderate |
| AN-016 | The delivered system publishes job orders as public RSS and XML feeds, which any job board or aggregator can fetch: `modules/xml/XmlUI.php` renders every shared job order through a template named in the request for an unauthenticated caller (the module sets `_authenticationRequired = false`) and records each fetch. `xml_feeds` ships Indeed and SimplyHired rows, while the brief's out-of-scope line names job-board integration. **Decided 2026-12-02.** Asked which governs, the stakeholder answered **"Functionality is maintained"**: the existing XML and RSS feed stays exactly as it is. | Exceptional entity | `modules/xml/XmlUI.php:29-36`; `modules/xml/XmlUI.php:79-295`; `modules/rss/RssUI.php:17-125`; `db/cats_schema.sql` (`xml_feeds`, `xml_feed_submits`); `.iari/README.md:43` | likely | moderate |
| AN-017 | The Sphinx search path is complete and dormant: the client code, the configuration, four index-maintenance shell scripts and the delta counter table are all present, while `ENABLE_SPHINX` is false and `optional-updates/` documents it as an after-market add-on. Turning it on changes search behaviour that no test exercises. | Document contradicted by the code | `config.php:78-85`; `lib/Search.php:1776-1970`; `config/sphinx/sphinx.conf`; `scripts/sphinx_reindex.sh`; `scripts/sphinx_update_delta.sh`; `db/cats_schema.sql` (`sph_counter`); `optional-updates/latest-sphinx-search/README.MD:1-6` | possible | moderate |
| AN-018 | Test coverage does not reach the areas that carry the takeover risk. The suites cover authorisation, the career portal, charts, settings and install/upgrade, but the whole test tree contains no mention of the feed template class, the résumé-parsing class, the version-check class or the text-extraction class, and nothing tests the queue, the RSS and XML feeds, the résumé-parsing path, attachment text extraction or the mail composition path. | Missing from the delivery | `src/OpenCATS/Tests/UnitTests/`; `src/OpenCATS/Tests/IntegrationTests/`; `test/features/`; `modules/queue/`; `modules/rss/RssUI.php`; `modules/xml/XmlUI.php`; `lib/ParseUtility.php`; `lib/DocumentToText.php`; `lib/NewVersionCheck.php` | likely | high |
| AN-019 | The four external text-conversion binaries the résumé path depends on are configured as Windows-style placeholder paths (`\path\to\antiword`, `\path\to\pdftotext`, `\path\to\unrtf`) in the configuration shipped with the fork, and nothing in the repository records what production sets them to. Text extraction silently falls back to reading the raw file when conversion fails, so a misconfiguration stores binary garbage as résumé text instead of reporting itself. | Inferior quality | `config.php:38-56`; `lib/DocumentToText.php:328-365`; `modules/candidates/CandidatesUI.php` (`checkParsingFunctions`, `file_get_contents` fallback with `binaryData` set); `lib/InstallationTests.php:615-812` | likely | moderate |
| AN-020 | Outbound publication of the job feed to the boards exists only as a name. `submitXMLFeeds()` has a body of one hook dispatch and no code that opens a connection, and no file in the tree calls it; `XmlTemplate::getTemplates()` selects `post_url` and `success_string` from `xml_feeds`, and no caller reads either column — the only consumer of that query uses `xml_template_name`. The two seeded board rows therefore describe a publication path the delivered code does not perform, which leaves the boards fetching the public feed URL itself as the only route by which they receive job orders. | Missing from the delivery | `lib/XmlJobExport.php:85-88`; `lib/XmlJobExport.php:30-49`; `modules/xml/XmlUI.php:112-119`; `db/cats_schema.sql` (`xml_feeds`) | likely | moderate |
| AN-021 | Names in the feed area do not match what the files contain: `lib/XmlJobExport.php` declares only `class XmlTemplate`, there is no `XmlJobExport` class in the tree, and the class's own docblock describes it as "XML Job Export Library" while it renders templates and never exports. A reader following the filename finds nothing of the same name inside, and the class name suggests a renderer that the file's apparent purpose (submission) contradicts. | Suspicious coding style | `lib/XmlJobExport.php:17-199` (`class XmlTemplate` at `:17`); `lib/XmlJobExport.php:21-57`; `lib/XmlJobExport.php:85-88`; consumer `modules/xml/XmlUI.php:115-119` | likely | low |

## Priorities
Ordered by what the stakeholder declared matters and by where the code concentrates its weight.

| Order | Area | Why it comes first | Anchor |
|---|---|---|---|
| 1 | Careers portal (`modules/careers/`) with candidate authorization and the attachment path | The only internet-facing surface that accepts uploads. The stakeholder names a CV leak as the worst outcome, and this is where candidate data enters the system. It is also the area with the most commits in the last nine months. | `.iari/README.md:27`; `modules/careers/CareersUI.php:57-1085`; `lib/CandidateAuthorization.php:9-61`; `modules/attachments/AttachmentsUI.php:34-143`; commits `7f3a576`, `1cf4fa3`, `56363da`, `6223ab5` |
| 2 | Candidate, job order and pipeline core (`lib/Candidates.php`, `lib/JobOrders.php`, `lib/Pipelines.php`, `modules/candidates/`, `modules/joborders/`) | The primary users' daily path from posting to hire — the first go-live condition. The largest single file in the tree and the largest module both live here. `CandidatesUI` was read in full this iteration: every candidate action, its ACL gate and its hidden-candidate check sit in one 3,987-line class. | `.iari/README.md:19`; `lib/Candidates.php:25-1868`; `lib/Pipelines.php:20-764`; `modules/candidates/CandidatesUI.php:35-3985`; `modules/joborders/JobOrdersUI.php:36-2115` |
| 3 | Attachment storage and text extraction (`lib/Attachments.php`, `lib/FileUtility.php`, `lib/DocumentToText.php`) | CVs are the data the stakeholder is most exposed on, and the answer of 2026-12-03 settled how they are exposed: production serves `upload/` with nginx, which ignores `upload/.htaccess`, so a stored CV is retrievable by URL with no session and no authorisation check (AN-003). The recursive delete also aborts on nested directories (AN-013), so deletion does not reliably remove what it is asked to remove. | `lib/Attachments.php:23-1341`; `lib/FileUtility.php:455-539`; `lib/DocumentToText.php:20-566`; `lib/FileUtility.php:93-130`; `upload/.htaccess:1-10`; `docker/nginx-opencats.conf:9-11` |
| 4 | Résumé parsing and its outbound SOAP call (`lib/ParseUtility.php`, `wsdl/`) | Read this iteration and elevated from an ordering below reporting: the whole extracted CV text is posted in plain text to a third-party host fixed in the WSDL, reachable from the public portal. The answer of 2026-12-03 states the consequence directly — every CV that reaches either path leaves the EU in plain text today, whatever `PARSING_ENABLED` says (AN-005). It bears on the owner's residency rule and on the retention and erasure change. | `wsdl/parse.wsdl` (`soap:address`); `lib/ParseUtility.php:67-118`; `lib/ParseUtility.php:30-43`; `config.php:27`; `modules/careers/CareersUI.php:586`; stakeholder answer 2026-12-03; `.iari/README.md:20` |
| 5 | Persistence and data access (`lib/DatabaseConnection.php`, `db/cats_schema.sql`, schema migrations) | Every query and every table is reached through this one class; the retention/erasure change the stakeholder declared is a data-layer change, and no migration framework beyond numbered install scripts exists. | `lib/DatabaseConnection.php:17-749`; `db/cats_schema.sql`; `lib/SchemaMigrationStatus.php:12-92`; `modules/install/Schema.php:13-2337` |
| 6 | Identity, session and access control (`lib/Session.php`, `lib/Users.php`, `lib/ACL.php`, `modules/login/`) | The declared change to Microsoft Entra ID sign-in lands here, and the CV-access restriction is enforced through this ladder plus `CandidateAuthorization` — which, per order 3, is bypassed by the direct-file route. | `lib/Session.php:20-1183`; `lib/Users.php:40-1245`; `lib/ACL.php:12-92`; `.iari/README.md:31` |
| 7 | Reporting, statistics and charts (`lib/Statistics.php`, `lib/Dashboard.php`, `modules/reports/`) | Read by recruiters and the HR Director, recently reworked (Artichow to Chart.js), and the source of the EEO report — the report the Data Protection Officer and HR are most likely to need to trust. | `lib/Statistics.php:20-957`; `lib/Dashboard.php:19-240`; `modules/reports/ReportsUI.php:18-634`; commit `c992a6d` |
| 8 | Settings and administration (`modules/settings/`) | Where the site, the career-portal templates, the mail configuration and the backups are configured. It is the second-largest module and the entry point to the restore obligation. | `modules/settings/SettingsUI.php:35-3689`; `modules/settings/ajax/backup.php:1-317` |
| 9 | Installer and upgrade (`modules/install/`, `installwizard.php`, `installtest.php`) | The restore and upgrade path for IT Operations; heavily reworked for PHP 8.4/8.5 in the last six months, and the only route by which a clean server is brought up. Its test page stays unauthenticated after installation (AN-014). | `installwizard.php:1-40`; `modules/install/ajax/ui.php:1010-1178`; `modules/install/backupDB.php:50-208`; `installtest.php:11-40`; commits `eeaa82f`, `5500bee`, `07b45f6` |
| 10 | Search (`lib/Search.php`, `lib/DatabaseSearch.php`, `lib/SavedLists.php`) | Recruiters' main means of finding a candidate; carries a dormant second implementation (Sphinx) that changes behaviour if enabled. | `lib/Search.php:26-2011`; `lib/DatabaseSearch.php:17-445`; `lib/SavedLists.php:17-598`; `config.php:78-85` |
| 11 | Import and export (`modules/import/`, `lib/Export.php`) | The migration route for Cuba Corp's existing spreadsheets, and the subject of two recent security fixes. It is also the third caller that hands a CV to the outbound parser (order 4). | `modules/import/ImportUI.php:30-2168`; `lib/CandidatesImport.php:5-58`; `lib/Export.php:22-153`; commits `47dea18`, `ba1d578` |
| 12 | Mail composition and delivery (`lib/Mailer.php`, `lib/EmailTemplates.php`, `modules/settings/`) | Every notification to candidates and hiring managers passes through it; a misconfiguration silently loses application acknowledgements. | `lib/Mailer.php:39-356`; `lib/EmailTemplates.php:19-353`; `config.php:145-170` |
| 13 | Activity, calendar and reminders (`lib/ActivityEntries.php`, `lib/Calendar.php`, `modules/calendar/`) | The mechanism by which a hiring manager leaves shortlist feedback — the second go-live condition — and the only scheduled e-mail in the system. | `lib/Calendar.php:36-970`; `modules/calendar/tasks/Reminders.php:17-130`; `.iari/README.md:20` |
| 14 | Queue and scheduling (`QueueCLI.php`, `lib/QueueProcessor.php`) | Small, stable and undocumented, but it is the only asynchronous path and the reminder e-mail depends on it being scheduled at all. | `QueueCLI.php:1-90`; `lib/QueueProcessor.php:19-625`; `modules/queue/tasks.php:1-22` |
| 15 | Job feeds (`modules/rss/`, `modules/xml/`, `lib/XmlJobExport.php`) | Public and stable, and retained in full: the stakeholder decided on 2026-12-02 that "functionality is maintained". Read this iteration: the feed is served to any unauthenticated caller and logs each fetch, and the outbound submission to the boards is a hook dispatch with no implementation and no caller (AN-020). Read to know exactly what is published, to whom, and what is not. | `modules/xml/XmlUI.php:24-296`; `modules/rss/RssUI.php:17-125`; `lib/XmlJobExport.php:17-199`; `.iari/README.md:43` |
| 16 | Companies, departments and contacts (`lib/Companies.php`, `lib/Contacts.php`, `modules/companies/`, `modules/contacts/`) | Cuba Corp's "companies" are its own departments, so this area carries the in-house mapping; it is otherwise conventional CRUD. | `lib/Companies.php:30-731`; `lib/Contacts.php:23-878`; `modules/companies/CompaniesUI.php:26-1314` |
| 17 | Presentation toolkit (`lib/DataGrid.php`, `lib/WebForm.php`, `lib/Template.php`, `lib/TemplateUtility.php`, `lib/Hooks.php`) | Cross-cutting and heavy, but it renders rather than decides; changes here reach every screen, which is why it is read late rather than early. It also carries the `eval()` hook dispatch that every screen inherits (AN-010). | `lib/DataGrid.php:21-3164`; `lib/WebForm.php:59-1552`; `lib/Template.php:17-221`; `lib/Hooks.php:31-51` |
| 18 | Modernised entity layer and test suites (`src/OpenCATS/`) | The direction the fork is already moving (repositories, PHPUnit, Behat) and the evidence base for the recovered behaviour; read to know what is already verified, and what the suites do not reach (AN-018). | `src/OpenCATS/Entity/`; `src/OpenCATS/Tests/`; `test/features/` |
| 19 | Static assets and library bundles (`images/`, `js/chartjs/`, `js/suneditor/`, `css`) | Vendored or cosmetic; provenance is documented and no behaviour of the recruitment cycle depends on them. | `js/chartjs/README.md:1-21`; `js/suneditor/README.md:1-26`; `images/` |

## Coverage
Every top-level area of the tree, and whether this iteration read it, sampled it, or left it unread.

| Area | Files | Read | Unread and why |
|---|---|---|---|
| Repository root (`index.php`, `ajax.php`, `QueueCLI.php`, `installwizard.php`, `installtest.php`, `config.php`, `constants.php`) | 29 | Read — all four entry scripts, `installtest.php`, `config.php` (every constant) and `constants.php` (version, access ladder, pipeline statuses, feed directories) read in full | — |
| `lib/` | 77 | Sampled — every class listed with its lines and definitions; 26 classes read in full: the router, database, session, users, ACL, LDAP, identity, candidate/job-order/pipeline, search, attachments, file utility, document conversion, résumé parser, mail, statistics, chart, feed-export, version-check, hook registry and utility classes | The remaining 48 classes (DataGrid, WebForm, FileCompressor, TemplateUtility, AddressParser, StringUtility, ExtraFields, Questionnaire and others) are measured but not read; they are rendering and parsing helpers, ordered 17 and lower in Priorities. Reading them belongs to the Excavation iteration whose subject they are. |
| `modules/` | 218 | Sampled — all 21 UI classes listed with their methods; `CareersUI`, `CandidatesUI`, `XmlUI`, `ExportUI`, `AttachmentsUI` and every file under `modules/queue/` read in full; the `ModuleUtility`-registered module set and the `coreModules` order read | 142 non-PHP files (`.tpl` templates, CSS, JavaScript) are unread; `SettingsUI`, `JobOrdersUI`, `ImportUI`, `ReportsUI`, `CompaniesUI`, `ContactsUI`, `ActivityUI`, `ListsUI`, `CalendarUI`, `HomeUI`, `LoginUI`, `QueueUI` are measured and their request methods located but not read line by line. Ordered 6 to 16 in Priorities for the next iteration. |
| `modules/xml/`, `modules/rss/`, `wsdl/` | 7 | Read — the XML and RSS renderers, the feed template class (`lib/XmlJobExport.php`) and `parse.wsdl` in full; the file's own commit history listed | `status.wsdl` was located but not read; the `.xtpl` templates in `modules/xml/xml_templates/` were located, not read. |
| `ajax/` | 21 | Sampled — the dispatcher read in full, all 21 handler names read, and `showTemplate.php` and `replaceTemplateTags.php` read in full to settle whether they carry feed submission | The other 19 handler bodies are unread; each is a single AJAX action reached through EP-002. Ordered with the module it serves. |
| `modules/careers/` | 10 | Read — `CareersUI` read in full, including every public action, the CAPTCHA path, candidate registration, application submission and the upload-to-parse sequence | `DefaultTemplate.php` and the five `.tpl` files were located, not read; the templates are stored in the database at runtime, which is why the render logic, not the files, is the perimeter. |
| `modules/install/` | 20 | Sampled — the schema class and installer action endpoint located; `backupDB.php` read | The five migration scripts (`114.php`, `150.php`, `359.sql`, `372.php`, `385.php`), `CATSUI.php`, `OptionalComponents.php` and the four installer AJAX endpoints beyond `ui.php` are unread. Ordered 9. |
| `src/OpenCATS/` | 58 | Sampled — the entity layer and the test inventory listed with every test class name; the PSR-4 autoload mapping read; the whole test tree searched by name for the feed template class, the résumé parser, the version-check class, the text-extraction class and the outbound submission method, and none appears | The 48 test files' bodies are unread; the tests are the strongest available evidence of expected behaviour and are ordered 18 for the iteration that recovers use cases. |
| `test/` | 54 | Sampled — the Behat profile list, the 34 feature files by name, and the 11 helper scripts by name | Feature bodies and the two SQL fixtures are unread; the security profile's scope was inferred from the feature names only. |
| `db/` | 3 | Read — `cats_schema.sql` in full (every table, index and seed row, including the `xml_feeds` and `xml_feed_submits` rows) | `cats_demo_data.sql` and `upgrade-zipcodes.sql` were located, not read; demo data is not the delivered system's state. |
| `docker/`, `.github/` | 12 | Read — the production compose file, the nginx site configuration and the CI pipeline in full | `docker-compose-test.yml`, the PHP Dockerfile and the two community workflows were located, not read line by line; the test topology they encode is documented in `README-testing.md`. |
| `js/` | 50 | Sampled — file inventory and definition counts; the Chart.js and SunEditor provenance notes read | 39 script files unread apart from their measured size. Behaviour is recovered from the server side this iteration; client behaviour belongs to whichever recovered use case needs it. |
| `config/`, `optional-updates/` | 5 | Sampled — the Sphinx configuration's existence and the add-on README read | `sphinx.conf` body and `STOPWORDS` unread; the Sphinx path is dormant (AN-017). |
| `scripts/` | 13 | Sampled — the script names and the PHP helpers' definitions | The shell bodies are unread; they are operator conveniences for Sphinx and attachment cleanup, ordered with 14. |
| `upload/`, `attachments/`, `temp/`, `reports/` | 9 | Read — every directory guard file read in full (`upload/.htaccess`, `attachments/.htaccess`, `temp/.htaccess`) and each directory's runtime role established | — |
| `images/` | 296 | Counted, not examined | Binary assets; no behaviour depends on which image renders. |
| `docs/`, `.iari/` | 7 | Read — every document's currency checked against the code or configuration that could falsify it (see Documentation) | The full text of `docs/CONTRIBUTING.md` beyond its stated coverage, and `docs/chart-migration.md` and `docs/security/idor-assessment.md` beyond their claims, were not read line by line; each was tested against the code it describes. |

## Traceability
| Element | Traces From | Link Type | Traces To |
|---|---|---|---|
| EP-001 | — | — | — |
| EP-002 | — | — | — |
| EP-003 | — | — | — |
| EP-004 | — | — | — |
| EP-005 | — | — | — |
| EP-006 | — | — | — |
| EP-007 | — | — | — |
| EP-008 | — | — | — |
| EP-009 | — | — | — |
| EP-010 | — | — | — |
| EP-011 | — | — | — |
| EP-012 | — | — | — |
| EP-013 | — | — | — |
| EP-014 | — | — | — |
| EP-015 | — | — | — |
| EP-016 | — | — | — |
| EP-017 | — | — | — |
| EP-018 | — | — | — |
| EP-019 | — | — | — |
| EP-020 | — | — | — |
| EP-021 | — | — | — |
| EP-022 | — | — | — |
| EP-023 | — | — | — |
| EP-024 | — | — | — |
| EP-025 | — | — | — |
| EP-026 | — | — | — |
| EP-027 | — | — | — |
| EP-028 | — | — | — |
| EP-029 | — | — | — |
| EP-030 | — | — | — |
| EP-031 | — | — | — |
| AN-001 | — | — | EP-022, EP-023, EP-025, EP-026, EP-028 |
| AN-002 | — | — | EP-025, EP-029 |
| AN-003 | — | — | EP-014, EP-019 |
| AN-004 | — | — | EP-030 |
| AN-005 | — | — | EP-015, EP-019, EP-031 |
| AN-006 | — | — | — |
| AN-007 | — | — | — |
| AN-008 | — | — | — |
| AN-009 | — | — | EP-017, EP-019 |
| AN-010 | — | — | EP-001, EP-002, EP-019, EP-021 |
| AN-011 | — | — | EP-005, EP-016 |
| AN-012 | — | — | EP-028 |
| AN-013 | — | — | EP-014, EP-028 |
| AN-014 | — | — | EP-027 |
| AN-015 | — | — | — |
| AN-016 | — | — | EP-022, EP-023 |
| AN-017 | — | — | EP-005 |
| AN-018 | — | — | — |
| AN-019 | — | — | EP-015, EP-019 |
| AN-020 | — | — | EP-024 |
| AN-021 | — | — | EP-022, EP-023 |

