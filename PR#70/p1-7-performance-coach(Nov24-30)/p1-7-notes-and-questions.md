# P1-7 Performance coach (AL-645): notes and questions

Sources: [AL-645](https://paylocity.atlassian.net/browse/AL-645), [Agent 25 proposal](https://paylocity.atlassian.net/wiki/spaces/AL/pages/4244439266), [Agent Builder Playbook](https://paylocity.atlassian.net/wiki/spaces/AL/pages/4199678041), `ai-labs-bets/docs/AgentBuilder/mvp/spikes.md` (format and ground rules), and `ai-labs-bets/docs/AgentBuilder/mvp/research/AL-645/P1-7.md` (the write-up and data map). No real customer, employee, rating or journal data belongs in this file.

## 1. What this is, in one paragraph

A weekly agent that checks every employee in one company against a customer-defined "performance concern" rule, and sends each manager one task listing the reports who need attention, why, and a suggested next step. It only reads and reports. It never changes a review, goal, plan or training assignment. The spike (AL-645) answers go / no-go, not "build it".

## 2. Scope of the POC (simple meaning)

- **One company, one manager population:** one customer, and one group of managers (and their reports). Not all of Paylocity.
- **Every employee in that company:** within the scope, the agent checks everyone, no sampling. The managers chosen define who is in scope.
- **Two signals only:** an overdue or low-rated review, and overdue required training.
- **One Home task per manager.** Digest of counts, dates and labels. Dry run first.
- **Not in the proposal's POC scope:** the proposal's full design also uses a journal gap (no entry in 60 days while on a PIP) and optional attendance, but its POC scope list names only the two signals above. The proposal does not call them "later". They are simply left out of the POC list. The spike still tries the journal read and the PIP check.

## 3. The signals

**Overdue review.** The proposal never defines "overdue". The natural reading is: the review has a due date, its status is not completed, and today is past the due date. The customer's rule can add a grace period. Open: is it the manager's step or the employee's self-review that is late, and does the data show which step?

**Low-rated review.** The review is complete, but the rating label is below a threshold the customer picks. Only the label is read, never comments.

**Overdue required training.** Computed: a due date in the past and no completed date, for the courses the customer counts as required. The read has no overdue filter and no "required" flag, so the required-course list has to come from the customer's rule.

**Journal gap (not in the proposal's POC scope).** Journal = a manager's notes on an employee over time. The agent reads only count, latest date and titles, never the text. The signal is "on a PIP and no entry in 60 days".
- It measures manager behavior, not employee performance. A missing entry can be the manager's habit, a different tracking method, leave, or a new manager.
- So it is weak alone, in both directions (false alarms and missed concerns). Use it only as a supporting signal next to a PIP or a bad review, and word the task as a prompt to the manager, not a finding against the employee.
- It also depends on PIP status, which has no real source yet. This is my own reasoning for keeping it out of the POC. The proposal itself just lists two signals in its POC scope.

## 4. Data map, in agent-flow order

**How to read this.** The agent flow is: find employees in scope, read review status and ratings, read journal activity, read performance plan status, read training progress, apply the customer's concern definition, build a digest, task the manager, re-check next run. Each step needs one or more **facts**. Each fact comes from one or more **endpoints** (a real API route). Agent Builder does not call a route directly. It calls an **activity** (for example `coreHr.findPeople@1`), which is a registry tool (for example `coreHr-find_people`) that calls the route. So the chain is: fact, activity, tool, endpoint. The route behind a tool is in `plan.route[].call.operationId` in its JSON under `Registry/Tools/{domain}/`.

**"Read worked in Tin?" values:** Not tried, Tried: unsuccessful, Tried: successful. One value per endpoint. Dates are the day it was run. All runs so far used `conform`, reads only, as the default test admin (B6001, NexusAdmin01), one call each.

| Flow step | Fact needed (exactly) | Endpoint(s) behind it (via activity or tool) | Read worked in Tin? | Rights needed | Gaps and notes (status) |
|---|---|---|---|---|---|
| **1. Find employees in scope** | **Who the managers are.** Manager id, company, and number of direct reports, so the customer can pick the managers in scope | `GET /coreHR/v1/peopleAssociations/companies/{companyId}/employeeSupervisors` (PeopleAssociationApi). Activity `coreHr.findPeople@1`, `view=supervisors` | **Tried: successful**, 2026-12-03 (also 2026-12-02), 335 ms, `conform`, default user (B6001), 5 rows read. **Postman, client credentials: Tried: unsuccessful** (403, empty body, 2026-12-03) | Worked as the test admin user. The `IdP.Clients.PeopleAssociationApi` client credentials get a 403. A plain manager: not tried | **Seen live.** 355 managers in B6001. Paged: result has `paging.totalCount` and `paging.nextCursor` (an offset, send it back as `cursor`). Row fields: `coreHrEmployeeId`, `co`, `id`, `coId`, `title`, `empStatus`, `directReportCount` (integer), `supervisor{companyId, employeeId}`, `city`, `state`, `cc1-3`, `invalidCompanyRelationship`, `tags`. **No names**: `fName`, `lName` and `pName` empty in 5 of 5 rows. `title` filled in 4 of 5. `empType` and `wEmail` empty. Green |
| | **Each chosen manager's direct reports.** Employee id, title, status, and their own report count, for every report | `GET /coreHR/v1/peopleAssociations/companies/{companyId}/employee` (PeopleAssociationApi). Activity `coreHr.findPeople@1`, `view=hierarchy`, `direction=down`, `levels=1`, `employeeId` | **Tried: successful**, 2026-12-03, 1,287 ms, `conform`, default user, for a manager other than the caller (id taken from 1a). The 2026-12-02 pass was `direction=up` (the managers above the caller), not reports. **Postman, client credentials: Tried: unsuccessful** (403, empty body, 2026-12-03) | Worked as the test admin user for another manager's reports. Client credentials 403. A plain manager: not tried | **Seen live.** A manager with 2 reports returned 3 rows: the manager (the anchor, identified by its id equalling the input) plus the 2 reports, which carry `supervisor.employeeId` = that manager. Skip the anchor row. No paging fields. Row fields: `coreHrEmployeeId`, `co`, `id`, `coId`, `superCoId`, `title`, `empStatus`, `directReportCount`, `supervisor{companyId, employeeId}`, `invalidCompanyRelationship`, `tags`. **No name fields at all.** Green |
| | **Alternative route for the same reports:** filter by supervisor, returns names | `POST /corehr/v1/assignments/search` (CoreHRCompatibilityApi). `coreHr.findPeople@1`, `view=search`, `supervisorEmployeeId` | **Tried: successful as `recognitionAdmin` (company admin)**, 2026-12-03, 417 ms, `conform`. **Tried: unsuccessful as the default user** (NexusAdmin01): `authorization_denied`, 403, 377 ms | **Needs a company-admin-level identity.** The default test user is denied, `recognitionAdmin` is allowed. A plain manager: not tried | **Seen live.** A manager with 2 reports returned **2 rows**, the 2 reports only (the manager is not included). Row fields: `companyId`, `employeeId`, `firstName`, `lastName`, `preferredFirstName` (empty), `status`, `statusDescription`, `isNonEmployee`. **Has names**, which the two PeopleAssociation reads do not. No paging fields in the result, no supervisor field unless the `include` option is asked for. Both reports were active (`A`). **The id links up:** the manager id taken from the 1a `id` field worked as `employeeId` in `hierarchy` and as `supervisorEmployeeId` in `search`, and the 2 reports matched the manager's `directReportCount` of 2. (The roster's `assignmentId` and `personId` were not checked against this id.) The team's example agent (Manager Check-ins) uses this route, so it is the best candidate for step 1b. Green with the right identity |
| | **Names, status and ids from the company list** | `GET /coreHR/v3/companies/{companyId}/assignments` (CoreHRPlatformApi). `coreHr.findPeople@1`, `view=roster` | **Tried: successful**, 2026-12-03, 473 ms, `limit` 5. Also 2026-12-02 | Worked as the test admin user | **Seen live.** 34,511 records in B6001 on this run (34,429 on 2026-12-02). Paged with a next token. Row fields: `person{lastName, displayName}`, `assignmentId`, `personId`, `companyId`, `relationshipId`, `type`, `isPending`, `status{code, description}`, `statusType{code, description}`. Has names, but **no job title and no manager id**, so it cannot give reports. All 5 rows were active (`A`). Use it only to look up a name by id, not to find who is in scope |
| | **A name for a given id** (the managers from 1a have no names) **[Corrected 2026-12-04, see "Thorough re-test" below]** | Two tries. (1) `POST /corehr/v1/assignments/search` with `employeeIds` set to 2 manager ids from 1a. (2) `coreHr-get_person` (`GET /coreHR/v3/companies/{companyId}/assignments/{assignmentId}`, then the person route) with a manager id from 1a as `employeeId` | (1) **Tried: passed with no rows** (0 rows, a yellow "empty" result) as `recognitionAdmin`, 283 ms. (2) **Tried: unsuccessful as the default user** (`authorization_denied`, 337 ms), **passed as `recognitionAdmin`**, 762 ms, 2026-12-03 | Both need a company-admin identity | **No names by id yet.** (1) The `employeeIds` filter returned nothing for ids that `supervisorEmployeeId` accepts, so the filter needs a different input (possibly a name or other filter alongside it); not worked out. (2) `get_person` accepted the 1a `id` as the assignment id (so the ids match), but its `person` section had only `personId`, `relationshipId` and `status`, with **no first or last name** in the result; `employment` (hire date, status), `summary` (cost centers, status) and `assignment` came back. The `supervisor` section was empty for this manager. So today names come only from `search` with `supervisorEmployeeId` (reports of a manager) and from the `roster` list. Open: find a by-id name route, or accept that managers' names come from the roster. Amber |
| **2. Read review status and ratings** | **Reviews and their status, company-wide or per manager.** **[Corrected 2026-12-04, see "Thorough re-test" below]** For each review: employee, status, form status, cycle, and (the open question) a due date | **No tool.** Candidate routes in `PerformanceManagementApi` (registry, 2026-12-03): `POST /performanceManagement/v1/companies/{companyId}/reviewSearch/reviews` (a search by body: `employeeId`, `status`, `formStatusCode`, `cycleName`, `reviewFormName`, `searchText`, `selectedFilters`; paged), `POST .../employeeReviews` (same body), `POST .../reviewSearch/reviewCounts`, and `GET .../upcomingReviews` | `upcomingReviews`: **Tried: successful.** 2026-12-03, via a temporary local tool. As the default user: 0 rows (354 ms). As `rradmin` (company admin): **1 row, 1.6 s**. The two POST searches: Not tried | Needs a company-admin-level login: `rradmin` got a row, the default user got none (no error either way) | **Answered in part.** As `rradmin`, `upcomingReviews` returns a wrapper (`results[]`, `isSuccessful`, message lists) with a row per review schedule: `id`, `name`, `type`, `scheduleType`, `status`, `reviewFormId`, `reviewFormName`, **`reviewerDueDate`**, `participantCount`, `cycleLength`, `recurrenceInterval`, `daysBeforeAnniversary`, `companyId`. **Correction 2026-12-04:** in the one row seen, `status` was a code (1) and `reviewerDueDate` was **empty** (null), with 1 participant, so the field exists but no due date was seen. The row is per review schedule, not per employee. Per-employee status still needs the POST searches. The two POST routes are searches by body and read data, but the registry classes them as non-read by method: confirm with the owner before calling. Proposal says `v3`, the registry lists `v1`. Amber |
| | **A review's full record** (status, due dates if present) | `GET /performanceManagement/v1/companies/{companyId}/employees/{employeeId}/employeeReviews/{reviewId}` | Not tried | Unknown | Needs a `reviewId` from a list route above. Response shape not documented. Red |
| | **Per employee: the rating of completed reviews** (the rating and its label, never comments) **[Corrected 2026-12-04, see "Thorough re-test" below]** | `GET /performanceManagement/v1/companies/{companyId}/employees/{employeeId}/employeeReviews/ratings` (query `onlyComplete`) | **Tried: successful**, 2026-12-03, via a temporary local tool. Default user: caller's own id, 330 ms. `rradmin`: **another employee's id** (a report taken from step 1), 224 ms, 2 rows | Worked for the caller's own ratings, and for another employee as `rradmin` (company admin). A plain manager: not tried | **Seen live.** 3 rows for the caller, in a wrapper (`results[]`, `isSuccessful`, message lists). Row fields: `id`, `co`, `coEmpCode`, `rating` (a number), `maxRating` (an integer), `reviewDate`, `reviewFormName`, `ratingType`, `ratingDisplayType`, `reviewerRatingLabel` (null here), `overallReviewerRatingDescription` (text). So "low-rated" can be computed as `rating` against `maxRating` with a customer threshold, and a text description comes with it. **No status and no due date** in these rows, so this read cannot tell "overdue". Amber |
| | **What the rating labels mean** (the company's rating scales) | `GET /performanceManagement/v1/companies/{companyId}/ratingScales` | **Tried: successful**, 2026-12-03, default user (via a temporary local tool). The first call took about 6 s | Worked as the default user | **Seen live.** 60 scales in B6001, no paging, a large body (about 120 KB). Fields: `id`, `name`, `active`, `unableToRate`, `ratingScaleDetails[]` (`title`, `description`, `order`, `ratingScaleId`), plus who last changed it. The customer's "low" threshold would refer to a scale's `order` or `title`. Green |
| **3. Read journal activity** | **Per employee: count of entries, latest entry date, titles** (never the text) **[Corrected 2026-12-04, see "Thorough re-test" below]** | `GET /performanceManagement/v1/journalV2/journals/companies/{companyId}/employees/{employeeId}/snippets`. Tool `performanceManagement-get_journals`, `view=latest` (and `view=list`) | **Tried: successful**, 2026-12-03, for one report taken from step 1. `default` (test admin): `latestEntry` (`createdDate`, `journalId`, `title`, `snippetLabel`) and `totalCount` 1, 0.9 s; list 1 entry, 0.8 s. `rradmin` (company admin): `totalCount` 0, no `latestEntry`, 1.1 s; list empty, 2.3 s | Worked as both logins with no error, but they see **different entries** for the same employee: 1 vs 0. A plain manager: not tried | **Seen live.** Tool returns date, title and label only, never text; no author record. The 1 vs 0 split means journal visibility depends on who is logged in (for example, entries visible only to their author or a private flag), so a missing entry may mean "this login cannot see it", not "there is none". That weakens the journal-gap signal further. Not in the proposal's POC signals. Amber |
| | **Entries in the last 60 days** | Same route, `view=list` | Not tried | Unknown | No date filter. Compute the gap from the latest date |
| **4. Read performance plan (PIP) status** | **Per employee: is there an active PIP, and since when** **[Corrected 2026-12-04, see "Thorough re-test" below]** | `performance.getPipStatus` is a stub. Real candidates: `GET /performanceManagement/journalV2/v1/companies/{companyId}/templates` and `GET /performanceManagement/v1/journalV2/journals/companies/{companyId}/employees/{employeeId}/filters` | **Tried: successful**, 2026-12-03, as `default` and as `rradmin`, through a temporary local tool (not committed). `templates`: 68 and 70 rows (1.7 s and 1.2 s). `filters` for one report: 6 and 5 rows (0.4 s and 0.5 s) | Worked for both logins. The PIP template is `purviewOnly`, so a plain manager may not see it: not tried | **Seen live. A PIP is a journal template.** `templates` includes "Performance Improvement Plan (PIP)" (`templateTypeId` 3, active, shared with the supervisor, `purviewOnly` true), "Disciplinary Notice - Misconduct" and "Final Written Warning - Misconduct" (each listed twice). The employee `filters` rows carry `name`, `type`, `journalCount` and `journalTemplateId`, so "has a PIP" = the PIP filter with `journalCount` above 0, one cheap call per employee, no text. Not seen above 0 yet: the one report tested has no PIP entry. The logins disagree again (the test admin lists a "Note" template with 1 entry, `rradmin` does not). Ask the expert whether customers record a PIP with that template. Amber |
| **5. Read training progress** | **Per employee: assignments with status, due date, completed date** (to compute "overdue") **[Corrected 2026-12-04, see "Thorough re-test" below]** | `GET /learningManagementApi/v1/companies/{companyId}/employees/{employeeId}/assignments`. Tool `learning-get_training_assignments`, `scope=employee` | **Tried: successful**, 2026-12-01, own assignments, 100 records. **2026-12-03, with a report's id: successful but wrong person.** `default` and `rradmin` each got their **own** assignments (100 and 64 records); `default` with the id `1` got the same 100 | Worked for the test admin and for the user's own assignments. **Another employee: the route ignores the id**, so it is not proven for a manager's reports | Seen live: status values `Not Started`, `Overdue`, `In Progress` (no `Completed` in these logins' lists); `dueDate` present on about 40% of rows; `completedDate` absent; `progress` 0; paging by `NextToken` with a `TotalCount`. No "required" flag and no overdue filter. Whether a manager login gets the report's list is untested. Amber |
| | **Same, but by course** | `GET /learningManagementApi/learningmanagement/v1/{companyId}/registrations/results/{courseId}/employees`. Same tool, `scope=course` | **Tried: successful as `rradmin`**, 2026-12-03 (4.4 s). Unsuccessful in AL-200 (403, service account). `default`: 0 rows with a warning | Worked as `rradmin` (company admin); `default` got nothing | **Seen live.** One course returned 2858 assignments across employees, truncated to 510 by the size cap. Row fields: `employeeId`, `status` (`Not Started`, `In Progress`, `Completed`), `statusId`, `assignedOn`, `assignerId`, `assignmentTypeId`, `trainingType`, `content`. **No `dueDate`, no `completedDate`.** This is the only route proven to show other employees' training, but it is per course and cannot say "overdue". Amber |
| **6. Apply the customer's concern definition** | **The rule itself:** which signals count, thresholds (rating below X, grace days, which courses are required) | No endpoint. It is an input to the agent (rule pack) | Not applicable | A named customer or expert owner | The rule has no owner yet. Without it, "required course" cannot be decided |
| **7. Build a structured digest** | Nothing new to read. Counts, dates and labels per employee, per manager | No endpoint. Done by the agent's logic | Not applicable | None | The Activity List wants summaries, which may need a model step. Open question |
| **8. Task to the manager** | **A Home task for each manager** with the digest | `todos.createTodo` | Not tried, and not to be tried in the spike (it writes) | Unknown | A write. Needs the manager's id from step 1. "Needs to be scoped out more fully" |
| | Notification (optional) | `notifications.send` | Not tried | Unknown | **Stub** |
| **9. Re-check next run** | **Last run's digest**, to avoid repeating a task | Run history (platform, ring 1). No Paylocity endpoint | Not applicable | None | Platform capability, not a data read |
| **Optional** | Attendance | `time-get_time_exceptions`, `time-get_missed_punches` | Not tried | Unknown | To confirm. Not in the POC |

**What exactly does "Employees and managers" need?** Two facts, both from CoreHR: (a) the list of managers, so a person can pick the ones in scope, and (b) each chosen manager's direct reports. Everything after step 1 is read per employee, using the employee id from step 1. In Agent Builder this is two activities: `coreHr.findPeople@1` with `view=supervisors`, then `coreHr.findPeople@1` with `view=hierarchy`, `direction=down`. **Both were read live in Tin on 2026-12-03 as the test admin user** (355 managers; a manager with 2 reports returned 3 rows, the anchor plus the 2 reports). Two things the agent still has to handle: **neither route returns names**, so a second read is needed to get a name by id (roster, or `search`, which returns the names of a manager's reports directly), and **the Postman client credentials get a 403** on both, so which identity the agent runs as is open (question for Scott). `search` works only as a company admin (`recognitionAdmin`), not as the default user. Still not tried: a plain manager's rights.

**Who is logged in (identity), in simple terms.** Every call carries a token, like a badge that says who is asking. The gateway checks the badge and answers or returns 403. The same question can get different answers with different badges.

| Badge | Who it is | How it was made | Result on the step-1 reads |
|---|---|---|---|
| Test admin user (default test user, B6001) | A person who is an admin | `conform` logs in with a username and password (password grant) | Worked for `supervisors`, `hierarchy`, `roster`. `search` denied (403) |
| Company-admin user (`recognitionAdmin`, B6001) | A person with more rights | Same, a different login | Worked for `search` too |
| Service client (`IdP.Clients.PeopleAssociationApi`) | A program, not a person | Postman, client credentials, token from the identity provider | Token issued, but 403 with an empty body on `supervisors` and `hierarchy` |
| Plain manager | A normal manager | No login available yet | Not tried |

The agent will need one of three badges every week: a **service badge** (runs on its own, but was refused in this test, so it needs a role or another client), an **admin person's badge** (works, but gives the agent an admin's power), or the **manager's own badge** (safest, because each run sees only that manager's team, but untried). Which one is the main open question for step 1, and it is for the platform team to answer.

**Where the real responses are.** `conform` saves a response body under `Api/AiLabsBetsApi/Features/McpPoc/Registry/.artifacts/conformance/{domain}/bodies/{case}.json` only for a warning or failure. A local, uncommitted edit (a `WriteBody` call in the pass branch of `Conform/ConformCommand.cs`) makes passing cases save theirs too. Those files hold real employee data: keep them out of documents and chat, and record only field names, counts and statuses.

**Re-run as `rradmin` (company admin), 2026-12-03.** The user was switched from the default test admin to `rradmin` (`--identity recognitionAdmin`). Step 1: supervisors (5 rows), hierarchy down (3 rows), search by supervisor (1 report, with first and last name) and roster (5 rows) all pass. Names by id are still not solved: the supervisors rows have name fields, but they are empty; hierarchy filled a name for 1 of 3 rows. Step 2: `ratingScales` (60 scales), another employee's `ratings` (2 rows) and `upcomingReviews` (1 row with `status` and `reviewerDueDate`) all pass. The same identity question stays open: the agent may not run as a company admin.

**Thorough re-test and corrections (2026-12-04).** Test company B6001, reads only, as `rradmin` (company admin) and `default` (NexusAdmin01). Nothing was written, created or changed in Tin. About 290 calls: the next 20 managers (supervisors offset 5, 20 rows), each manager's reports, 30 of those reports across four reads and both logins, 12 review searches by name, and the review searches and counts. All passed (green) with no errors. Temporary local tools and case files were used (not committed); the extra case files were deleted afterwards.

*Corrections to earlier findings*
- **The per-employee reads ignore the employee id and return the caller's own data.** Journals (`latest`), ratings, journal filters, and the training `employee` scope returned the same result for 30 different report ids, for another login's id, and for the nonsense id `1`: `rradmin` always got its own (journals 0, ratings 2 rows, no PIP row), `default` always got its own (journals 1, ratings 3 rows, one "Note" template entry). So these earlier claims are wrong and withdrawn: "another employee's ratings worked as `rradmin` (2 rows)" (it was `rradmin`'s own), "the same employee shows 1 journal entry to one login and 0 to another" (each login's own journal), and "the one report tested has no PIP entry" (that never tested the report). Journals, PIP and a report's ratings are therefore **not yet proven for another employee**. It is untested whether a real manager login gets a report's data; both test users are admins, not those reports' managers.
- **Names by id are solved for reports.** `hierarchy` (down) as `rradmin` returned first and last names for 172 of the 175 reports of the 20 managers. The manager rows from `supervisors` still have no names (1 of 20 filled). Earlier "no names" came from the manager rows and from a smaller sample.
- **"Overdue review" is answerable.** See the next block.

*New findings*
- **Review search works and gives per-review status and due dates.** `POST .../reviewSearch/reviews` and `POST .../employeeReviews` passed as both logins (reads only: the POST just carries the filter). Row fields: `employeeId`, `reviewId`, `formStatusCode` (seen: `COMPLETE`, `REVAPPPENDING`, `REVSIGPENDING`, `EMPSELFAPPPENDING`), `statusDescription`, `reviewerDueDate` and `employeeDueDate` (text `MM/DD/YYYY 00:00:00`), `reviewerRating` (number as text, `0.00` while incomplete; 3 and 4 seen on completed), `reviewerRatingLabel` (empty), `cycleName`, `reviewFormName`, `reviewerId`. The registry flags these POSTs as non-read, so a local, uncommitted override (`mcp-read-operation`) was needed to call them through the tool.
- **Review counts give "overdue" directly.** `POST .../reviewSearch/reviewCounts`: `rradmin` saw `all` 35,401, `appraisalPending` 35,089, `approvalPending` 22, `signaturePending` 115, `complete` 175, `overdue` 35,208. `default` saw 42, all pending and all overdue. A working definition holds: not `COMPLETE` and `reviewerDueDate` before today. The B6001 numbers are inflated by old test data (due dates back to 2018), so counts are for shape, not for judging real overdue volume.
- **The body `employeeId` filter does not pick another employee.** With a report's id the search returned the caller's own reviews (`rradmin`: 2 rows, all its own; `default`: 0). Searching by `firstName` and `lastName` from the hierarchy names worked: of 12 reports, 8 had a review matched by employee id (18 rows, all `EMPSELFAPPPENDING`, all overdue, 4 review forms, due dates 2018 to 2026-05). Name search can also match other people with the same name, so match on the returned `employeeId`.
- **No completed review with a low rating seen yet.** Ratings on completed rows seen so far are 3 and 4; the rating label field is empty, so a label comes from the rating scale.
- **Scale of step 1.** The next 20 managers (supervisors offset 5) have 1 to 109 reports each, 175 reports in total. `hierarchy` down passed for all 20. Report status: 171 active (`A`), 3 terminated (`T`), 1 on leave (`L`), so the agent should filter to active.
- **Not tested:** a plain manager login (none available), a real PIP entry, a manager's own reads of their report's journal, ratings and training.

## 5. Words to remember

- **Deferred:** the endpoint exists, but the team chose not to wrap it as a safe, tested agent tool yet (outside the S1 slice, AL-198). Fix: curate it, or make a raw REST call.
- **Stub:** a placeholder name with nothing real behind it. Fix: find where the data lives, then build it.
- **PIP:** performance improvement plan, a formal improvement program for an employee.
- **Curation:** wrapping a raw API endpoint as a tested agent tool.
- **No tool, but an endpoint:** call it through a temporary local tool (or a raw REST call) to try it, and note it is amber. The real fix is curation by the owning team. POST searches wait for the owner's OK.
- **No endpoint:** a stub means look for where the data really lives (the PIP became a journal template). A rule, a digest or run history is not an API read, so the row says none. If the data exists nowhere, it is a gap: a finding that feeds the verdict, with what would unblock it.
- **Endpoint not in the registry:** the API must be onboarded first (a platform need).

## 6. What I can test now, and what I can't

**Done:** overdue training with `scope=employee` (2026-12-01) and the people and manager reads `roster`, `supervisors`, `hierarchy` (down, for a manager other than the caller) and `search` (as a company admin) (2026-12-02 and 2026-12-03, response bodies seen). On 2026-12-03 every step of the flow was tried live, as the test admin (`default`) and as `rradmin` (company admin): step 2 ratings, rating scales and upcoming reviews, step 3 journals, step 4 PIP via journal templates and filters, step 5 training for another employee and per course. See sections 4 and 10.

**Can test next:** another employee's training, a plain-manager login, the review POST searches, and a PIP entry with a count above 0 (needs an employee who has one). Step 1 is open only on identity: a plain manager login, and which client or role the agent runs as.

**Can't test yet:** per-employee review status (the POST search routes need the owner's OK), a PIP entry with a count above 0 (no employee tested has one), a plain manager's rights (no such login), a report's training with the per-employee route (it ignores the employee id), attendance (to confirm), notifications (stub).

**Don't test:** `todos.createTodo`. The spike is read-only, with no writes against any environment.

**Suggested order:**
1. Get a plain manager login (or the Performance owner's answer on rights) and repeat steps 1 to 5 as that identity, since `rradmin` is a company admin and the agent may not be.
2. Ask the Performance owner whether the POST review searches (`reviewSearch/reviews`, `employeeReviews`) may be called, and call them: they should give per-employee status and due date.
3. Ask the LMS owner how to read a report's training (the per-employee route returns the caller's own list whatever the id).
4. Find an employee with a PIP entry and a completed review, to see those values.
5. Record results in the "Read worked in Tin?" column.

Helpers in the repo: `mcp-conform-domain-tools` (used for the training read) and `mcp-determine-user-permissions` (not run yet).

## 7. What the test company needs

- Managers with direct reports.
- Reviews: some overdue, some completed, at least one with a low rating.
- Rating labels, including a low one.
- Journals: some recent, some none, some older than 60 days.
- Assigned required training: some overdue, some completed, some not yet due.
- A PIP example, if one exists (ask the expert how it is recorded).
- A login that can see it all (manager or performance admin).
- Both kinds of employee: should be flagged, and should not be flagged.

A handful of employees under two or three managers is enough.

## 8. My questions (refined)

**Definition**

1. What exactly is a "performance concern"?
2. Which signals, thresholds and windows define it?
3. Who owns the definition? (Per the Playbook, customer-specific rule values live in a versioned rule pack with a named owner and effective dates, and each run records the version it used. Acceptance needs a named owner.)
4. What does "overdue" mean for a review (past the due date)?
5. When a review is overdue, whose step is late: employee, manager or peers?
6. Is "overdue" itself a concern, or only when the manager's step is late?
7. What is a low rating, and which rating labels count?

**Evaluation**

8. How do we evaluate an employee's progress?
9. Once we have evaluated the progress, how do we decide it is a performance concern?
10. Is one signal enough ("any"), or are several combined?
11. What does a "good result" look like? (Example: one short weekly task per manager, listing the reports who need attention, the evidence (counts, dates, labels) and a suggested next step, so HR sees fewer concerns surfacing for the first time at review time.)

**Data and reliability**

12. Can we get reliable PIP status for an employee?
13. Is PIP status only a convention in reviews or journals?
14. Is a journal gap a reliable signal, or does it only measure manager habits?
15. Which review and rating reads exist (`v1` vs `v3`)?
16. What rights does the run identity need for the review reads?
17. Can overdue training be read per employee without LMS admin rights?
18. How do you mark training as required, and where is that stored? (The assignments read has no "required" flag. Fallback: the customer supplies a list of required course ids.)
19. What does `assignmentTypeId` mean on a training assignment?
19a. Is the "Disciplinary Notice" journal (from Christine's activity list) how a PIP is recorded?
19b. The activity list's review output has status and rating but no due date. How do we tell a review is overdue?
19c. (New 2026-12-03) Which route gives a per-employee review status and due date? **Answered 2026-12-04:** the review search `POST .../reviewSearch/reviews` (rows with `formStatusCode`, `reviewerDueDate`, `employeeDueDate`) and `POST .../reviewSearch/reviewCounts` (an `overdue` count). `upcomingReviews` is per review schedule only.
19d. (New 2026-12-03) Why does the same employee show 1 journal entry to one login and 0 to another? **Answered 2026-12-04:** it was not the same employee. The journal, ratings, journal-filter and training routes ignore the employee id and return the caller's own data (see "Thorough re-test"). Open: does a real manager login get a report's data?
19e. (New 2026-12-03) Is the "Performance Improvement Plan (PIP)" journal template how customers record a PIP?
19f. (New 2026-12-03) How does a manager read a report's training? The per-employee route ignores the employee id, and the per-course route has no due date.

**Output**

20. How do we summarize performance documentation per employee?
21. Does a structured digest (counts, dates, labels) meet the need, or does it need a model step in the run? (The Playbook's design rule is that the run never calls a model, so this leans towards the digest. The spike must still give a recommendation.)
22. What follow-up tasks should the managers get?
23. How are the tasks assigned? (One task per manager, with all their employees in that one task and a suggested next step for each.)
24. How often do tasks go out?
25. How do we avoid repeat tasks on the next run?
26. Does the Performance product already send overlapping reminders?


## 9. Open items and next steps

- Confirm the test company (asked Jill on Nov 24). Antonio is requesting one. B6001 (default `conform` identity) works for the training read, but whether it holds the performance data is not confirmed.
- Book the Performance expert (Antonio is asking Christine Pellini).
- Done 2026-12-03: all five read steps tried live (see section 10). Still to do: a plain manager login, the POST review searches (needs the owner's OK), a report's training, and a PIP entry with a count above 0.
- Keep the write-up in `docs/AgentBuilder/mvp/research/AL-645/P1-7.md` in the spikes.md template format (spikes.md says `spikes/P1-n.md`: confirm the location with Jill).
- Name an owner for the concern definition. Acceptance needs a named owner to review it.
- Final deliverables: findings table, concern definition for one customer, proposed POC, go / no-go, and a digest-vs-model-step recommendation.

## 10. Findings so far (2026-12-01)

**The overdue-training read works.**
- Command: `conform --domain learning --tool learning-get_training_assignments --case employee`. Use the full tool name with the `learning-` prefix, because `--tool get_training_assignments` matches nothing for this domain.
- Result: 1 case, pass. Signed in as the `default` Tin test user (company B6001), 1 backing call, 460 ms, reads only.
- Behind the tool: `GET /learningManagementApi/v1/companies/{companyId}/employees/{employeeId}/assignments` with `include=Training`.
- The login had 100 records, so the agent has to page with `limit` and `cursor`.
- Playbook coverage: amber. The read exists, but "overdue" and "required" are not in the data.

**What conform does and doesn't do.** It proves the sign-in, the route and the call work, and that the response matches the expected shape. For a pass it saves no response body: `bodies/` is only written for failing or yellow cases. So the real values (status words, `assignmentTypeId`) are not recorded yet.

**The employee and manager reads work (2026-12-02).**
- Commands: `conform --domain coreHr --tool coreHr-find_people --case roster` (and `supervisors`, `hierarchy`). The full tool name is needed here too.
- Results, all pass, `default` Tin test user (B6001), reads only, one backing call each: `roster` 314 ms, `supervisors` 530 ms, `hierarchy` 231 ms.
- Size of B6001: 34,429 records on the roster, and 355 people with direct reports. It is a big company, so paging is needed (`limit` with `nextToken` or `cursor`).
- Design consequence: the agent should take a chosen list of managers (the "one manager population") and read each one's reports with `hierarchy`, or `search` with `supervisorEmployeeId`. It should not read all 34,429 people.
- `hierarchy` ran for the caller's own id (no input), so it showed that login's own chain. Another manager's reports were not tried.
- Not known yet: rights for a plain manager (this was the test admin), and the row fields (a pass saves no body).

**Christine Pellini's Agent Activity List (read 2026-12-02).** A one-sheet wishlist of activities per agent. Nine rows are for the Performance Coach. Its "Does API Exist" and "Does Activity Exist" columns are empty, so our data map answers them.
- **Reviews:** "Get Performance Review List" returns status and rating but **no due date**. "Overdue" has to be worked out from status and date range.
- **Journals:** "Get Journal Activity" matches our journal read.
- **PIP:** no PIP row. "Get Disciplinary Journal Activity" (template type "Disciplinary Notice") may be the stand-in. Ask the expert.
- **Training:** "Get List of Assigned Trainings" lists assigned date, completed date and status, **no due date**. The real route returns `dueDate`, so the live read is richer than the wishlist. Still no "required" flag.
- **Also listed:** Get List of Company Trainings, Assign a Training (a write), Get Attendance Point Balance (extra signal, not in POC scope), Get Employee List (manager to reports), and Create Task on Home (note: "needs to be scoped out more fully").
- **New questions:** is the Disciplinary Notice journal how a PIP is recorded; how to tell a review is overdue without a due date; are attendance and assigning wanted in the POC.

**The whole flow, tried live (2026-12-03).** Test company B6001, reads only, as `default` (NexusAdmin01) and `rradmin` (company admin). Steps 2 to 4 used a temporary local tool, not committed.
- **Step 1:** `supervisors`, `hierarchy` down, `search` by supervisor and `roster` pass as `rradmin`; names by id still unsolved.
- **Step 2:** `ratingScales` 60 scales; another employee's `ratings` 2 rows (as `rradmin`); `upcomingReviews` 1 row as `rradmin` with `status` and `reviewerDueDate`, 0 rows as `default`. It is per review schedule, not per employee.
- **Step 3:** journals pass as both, but the same report shows 1 entry to `default` and 0 to `rradmin`.
- **Step 4:** a PIP is a journal template ("Performance Improvement Plan (PIP)", `purviewOnly`); the employee's journal filters carry a `journalCount` per template. No PIP entry seen yet.
- **Step 5:** the per-employee training route ignores the employee id (returns the caller's own list, statuses `Not Started`, `Overdue`, `In Progress`); the per-course route works as `rradmin` (510 of 2858 rows) but has no due date or completed date.
- **Still open:** which identity the agent runs as, and a plain manager's rights.

**Setup that was needed.** The registry build needs the `apip-krakend-provisioning` repo on its `provisioning` branch (the default `main` branch has only scripts), cloned to `C:\Paylocity\apip-krakend-provisioning`.

**Playbook rules that apply to P1-7.**
- Reads and writes are separate. The first POC is read-only or dry run.
- Customer-specific values live in a versioned rule pack with a named owner and effective dates. Each run records the version it used.
- The run never calls a model. Drafting rules or intake that needs a model is an assistant step with a person approving.
- Sensitive values stay inside the action that reads them, so the task carries counts, dates and labels only.
- Shared work: the training read is shared with Agent 4 (AL-542), so ask for their findings.
- Risks for every agent: stub authorization, rights that a service account must be granted, `preview` tools with no per-route conformance, and no PII masking yet.
