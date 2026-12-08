# P1-7: Performance management coach

Lead: Dhairya. Reviewer: Jill. Dates: Nov 30 to Dec 4 (planned). Verdict: TBD

Jira: [AL-645](https://paylocity.atlassian.net/browse/AL-645). Proposal: [Agent 25](https://paylocity.atlassian.net/wiki/spaces/AL/pages/4244439266).

## Scenario

The deck's "performance management coach" use case: find employees with performance concerns, evaluate their training progress, summarize performance documentation, and assign follow-up tasks to their managers. Test company used is B6001, users were NexusAdmin01 and rradmin according to the situation. Performance concerns build up quietly across screens (a review goes overdue, journal entries stop, required training slips), and HR often sees the pattern late. A good result is one short weekly task per manager, listing the reports who need attention, why, and the suggested next step, with HR seeing fewer concerns surface for the first time at review time.

## What the agent does

- **Trigger:** weekly scheduled run, plus on demand.
- **Population:** for this proof of concept (POC), one company and one group of managers.
  - **Coverage:** the agent checks every employee in scope. It does not use sampling.
  - **Scope:** the managers you select decide who is included. Each selected manager's employees are in scope, and everyone else is out.
  - **Example:** a company has 1,000 employees. You select 3 managers whose teams total 40 people. The agent checks all 40 of them and none of the other 960.
- **Performs flow:** Find employees in scope → Read review status and ratings → Read journal activity → Read performance plan status → Read training progress → Apply the customer's concern definition → Build a structured digest per employee → Task to the manager → Re-check next run.
  1. **Find employees in scope:** read the managers, then each chosen manager's reports. No sampling.
  2. **Read review status and ratings:** per employee. *Overdue* = the review has a due date, is not completed, and today is past it (optional grace days from the customer's rule); whose step is late is open. *Low-rated* = a completed review whose rating label is below the customer's threshold. Label only, never comments.
  3. **Read journal activity:** count and latest entry date only, never the text.
  4. **Read performance plan (PIP) status:** whether an active PIP exists.
  5. **Read training progress:** assignments with status, due date and completed date. *Overdue required training* = due date past and not completed, for the courses the customer counts as required (there is no "required" flag in the data, so the list comes from the rule).
  6. **Apply the customer's concern definition:** evaluate the signals against the versioned rule pack (see Rules). Flag the employee when any signal fires.
  7. **Build a structured digest per employee:** counts, dates and labels, grouped by manager. No journal text, no review comments.
  8. **Task to the manager:** one Home task per manager per run.
  9. **Re-check next run:** compare with the last run so the same task is not sent twice.
- **Output:** a structured digest per employee (counts, dates, labels), grouped by manager. No journal text, no review comments.

**Not in scope**
- The investigation is read-only: no writes against any environment and no changes to source repos.
- The agent never changes a review, goal, performance plan or training assignment.
- Model-written summaries are not built here.
- Building the POC itself is out of scope.

## Data map

**How to read this table.** Each block is one step of the agent's run, in order (the "Fact needed" column). A step can use several API calls, so it has one row per call. Each row says which agent activity makes the call, which version of it (scope), and the REST endpoint behind it. Everything was tried live on the Tin test company B6001, reads only, as the test admin (`default`) or the company admin (`rradmin`).

- **Read worked in Tin?** is one of: Not tried, Tried and successful, Tried and unsuccessful. "Successful" means the call returned data without an error. The notes say how useful the data is.
- **Rights needed?** is **Yes** when an ordinary employee is not enough (a manager, HR or an admin login is needed, or it was only proven with one). **No** means an employee can read it for themselves. **n/a** means there is no call.
- **Not tried yet, for every row:** a plain manager login. The agent may not run as an admin, so every "Yes" is still to be checked with a manager.
- Rows marked *(temporary tool)* have no curated tool: they were called through a local tool that is not committed.
- Step 1 rows all use the existing curated tool `coreHr-find_people`. Only the case inputs and the `plainManager` login were local edits, not committed. Checked 2026-12-04 as a plain manager (`plainManager`): `supervisors` and `hierarchy` passed.

<table>
<thead>
<tr><th rowspan="2">Fact needed (step of the run)</th><th colspan="5">Source</th><th rowspan="2">Read worked in Tin?</th><th rowspan="2">Rights needed?</th><th rowspan="2">Gap or note</th></tr>
<tr><th>What it is for</th><th>Why we need it</th><th>API endpoint</th><th>Scope</th><th>Activity</th></tr>
</thead>
<tbody>
<tr><td rowspan="3" valign="middle"><b>1. Find who is in scope</b>: the managers, and each manager's reports</td><td valign="top">Lists the managers (people who have direct reports).</td><td valign="top">Step 1 needs the managers first, so we do not read all 34,500 people.</td><td valign="top"><code>GET /coreHR/v1/peopleAssociations/companies/{companyId}/employeeSupervisors</code></td><td valign="top"><code>supervisors</code>: list the managers</td><td valign="top"><code>coreHr-find_people</code></td><td valign="top">Tried and successful</td><td valign="top">Yes</td><td valign="top">Lists people who have reports: 355 in B6001, read 5 at a time. Gives id, title, status and <code>directReportCount</code>. Name fields come back empty. The service client used in Postman was refused (403); the test admin and company admin worked</td></tr>
<tr><td valign="top">Lists one manager's reports.</td><td valign="top">Gives the employees to check under each manager.</td><td valign="top"><code>GET /coreHR/v1/peopleAssociations/companies/{companyId}/employee</code></td><td valign="top"><code>hierarchy</code> (direction down): one manager's reports</td><td valign="top"><code>coreHr-find_people</code></td><td valign="top">Tried and successful</td><td valign="top">Yes</td><td valign="top">Returns the manager plus the reports, so skip the manager's own row. Ids and titles, mostly no names. The id from <code>supervisors</code> works as <code>employeeId</code> here</td></tr>
<tr><td valign="top">Lists every person in the company, with names.</td><td valign="top">A way to get names. Too big to use for everyone.</td><td valign="top"><code>GET /coreHR/v3/companies/{companyId}/assignments</code></td><td valign="top"><code>roster</code>: everyone</td><td valign="top"><code>coreHr-find_people</code></td><td valign="top">Tried and successful</td><td valign="top">Yes</td><td valign="top">Has names but no job title and no manager id, and about 34,500 rows, so too big to read for everyone. <b>Still unsolved:</b> getting a name for a given id (<code>get_person</code> has no name)</td></tr>
<tr><td rowspan="4" valign="middle"><b>2. Read review status and ratings</b>: is a review overdue, and is a rating low</td><td valign="top">Searches reviews by employee, status or cycle.</td><td valign="top">Most likely gives each employee's review status and due date.</td><td valign="top"><code>POST /performanceManagement/v1/companies/{companyId}/reviewSearch/reviews</code></td><td valign="top">search reviews</td><td valign="top">none, no curated tool <i>(temporary tool)</i></td><td valign="top">Tried and successful</td><td valign="top">Yes</td><td valign="top"><b>Local tool:</b> called through the uncommitted temporary tool <code>performanceManagement-get_review_search</code> (case marked "TEMP spike"), not a curated tool. One row per review with <code>employeeId</code>, <code>formStatusCode</code> / <code>statusDescription</code> (the current step), and both <code>employeeDueDate</code> and <code>reviewerDueDate</code>. First page of 10 (42 total): all 10 are "Employee Self Appraisal Pending" with due dates in May 2026, so none is completed and all look overdue. <code>reviewerRatingLabel</code> was empty. Which login was used and a plain manager are not checked. It is a POST, which the registry labels non-read, so the Performance owner should still agree</td></tr>
<tr><td valign="top">Searches one employee's reviews.</td><td valign="top">Another way to get one employee's review status.</td><td valign="top"><code>POST /performanceManagement/v1/companies/{companyId}/employeeReviews</code></td><td valign="top">search an employee's reviews</td><td valign="top">none, no curated tool <i>(temporary tool)</i></td><td valign="top">Tried and successful</td><td valign="top">Yes</td><td valign="top"><b>Local tool:</b> called through the uncommitted temporary tool <code>performanceManagement-get_review_search</code>. Returns one row per review with <code>employeeId</code>, the status text, both due dates and <code>reviewerRatingLabel</code> (it showed "Not Rated"). First page of 10 (42 total), all "Employee Self Appraisal Pending". It gave the same total as the company-wide search, so it is not yet shown to narrow to one employee. It is a POST, so the Performance owner should still agree</td></tr>
<tr><td valign="top">Gets one employee's review ratings.</td><td valign="top">Shows whether a completed review was rated low.</td><td valign="top"><code>GET /performanceManagement/v1/companies/{companyId}/employees/{employeeId}/employeeReviews/ratings</code></td><td valign="top">one employee's ratings</td><td valign="top">none, no curated tool <i>(temporary tool)</i></td><td valign="top">Tried and successful</td><td valign="top">Yes</td><td valign="top">Gives <code>rating</code>, <code>maxRating</code>, <code>reviewDate</code>, form name and a text description, but <b>no status and no due date</b>. Worked for the caller and, as company admin, for another employee (2 rows). "Low-rated" = rating below a customer threshold of <code>maxRating</code></td></tr>
<tr><td valign="top">Lists the rating scales and what each label means.</td><td valign="top">Turns a rating number into a label such as "Meets".</td><td valign="top"><code>GET /performanceManagement/v1/companies/{companyId}/ratingScales</code></td><td valign="top">rating scales (what the labels mean)</td><td valign="top">none, no curated tool <i>(temporary tool)</i></td><td valign="top">Tried and successful</td><td valign="top">Yes</td><td valign="top">60 scales, each with <code>title</code>, <code>description</code>, <code>order</code>. Proven only as an admin login. Same "Deferred" status as the other review routes (AL-198). The proposal says <code>v3</code>, the registry lists <code>v1</code></td></tr>
<tr><td rowspan="1" valign="middle"><b>3. Read journal activity</b>: count and latest date of a manager's notes about an employee</td><td valign="top">Gets the newest journal entry and the number of entries about an employee.</td><td valign="top">Shows whether the manager's notes have stopped (the journal gap).</td><td valign="top"><code>GET /performanceManagement/v1/journalV2/journals/companies/{companyId}/employees/{employeeId}/snippets</code></td><td valign="top"><code>latest</code>: newest entry and total count</td><td valign="top"><code>performanceManagement-get_journals</code></td><td valign="top">Tried and successful</td><td valign="top">Yes</td><td valign="top">Returns date, title, label and count only, never the text. For one report the test admin saw 1 entry and the company admin saw 0, so "no entry" may mean "this login cannot see it". Not in the proposal's POC signals</td></tr>
<tr><td rowspan="3" valign="middle"><b>4. Read performance plan (PIP) status</b></td><td valign="top">Was meant to say whether an employee has a PIP, but nothing is behind the name.</td><td valign="top">The journal gap only matters for someone on a PIP.</td><td valign="top">none, both are stubs</td><td valign="top">PIP status</td><td valign="top"><code>performance.getPipStatus</code> and <code>get_pip_status</code></td><td valign="top">Not tried</td><td valign="top">n/a</td><td valign="top">Placeholder names with nothing behind them</td></tr>
<tr><td valign="top">Lists the company's journal templates, including the PIP template.</td><td valign="top">Shows how a PIP is recorded in Tin.</td><td valign="top"><code>GET /performanceManagement/journalV2/v1/companies/{companyId}/templates</code></td><td valign="top">journal templates</td><td valign="top">none, no curated tool <i>(temporary tool)</i></td><td valign="top">Tried and successful</td><td valign="top">Yes</td><td valign="top"><b>A PIP is a journal template.</b> The list holds "Performance Improvement Plan (PIP)" (type 3, active, shared with the supervisor, <code>purviewOnly</code>), plus "Disciplinary Notice - Misconduct" and "Final Written Warning - Misconduct". Needs the expert to confirm customers record a PIP this way</td></tr>
<tr><td valign="top">Lists an employee's journal folders and how many entries each holds.</td><td valign="top">Tells us whether an employee has a PIP entry, with no text.</td><td valign="top"><code>GET /performanceManagement/v1/journalV2/journals/companies/{companyId}/employees/{employeeId}/filters</code></td><td valign="top">one employee's journal filters</td><td valign="top">none, no curated tool <i>(temporary tool)</i></td><td valign="top">Tried and successful</td><td valign="top">Yes</td><td valign="top">One row per template with a <code>journalCount</code>, so "has a PIP" = the PIP row has a count above 0. One call per employee, no text. No PIP entry seen yet, and the two logins see different counts</td></tr>
<tr><td rowspan="2" valign="middle"><b>5. Read training progress</b>: overdue required training</td><td valign="top">Lists one person's assigned training with status and due date.</td><td valign="top">Shows overdue training: due date passed, not completed.</td><td valign="top"><code>GET /learningManagementApi/v1/companies/{companyId}/employees/{employeeId}/assignments</code></td><td valign="top"><code>employee</code>: one person's assignments</td><td valign="top"><code>learning-get_training_assignments</code></td><td valign="top">Tried and successful</td><td valign="top">Yes</td><td valign="top">The caller's own list works (100 records for the test admin; statuses <code>Not Started</code>, <code>Overdue</code>, <code>In Progress</code>; <code>dueDate</code> on about 40%; no <code>completedDate</code>). <b>Given another employee's id it still returned the caller's own list</b>, so a report's training cannot be read this way. No "required" flag, so required courses must come from the customer. <b>Finding required training is still not tried:</b> the meaning of <code>assignmentTypeId</code> is unknown, and the training list route (<code>POST .../relationships/{relationshipId}/trainings</code>) has a <code>Compliance</code> filter that might help, but it has not been called</td></tr>
<tr><td valign="top">Lists everyone assigned one course, with their status.</td><td valign="top">The only route seen that shows other employees' training.</td><td valign="top"><code>GET /learningManagementApi/learningmanagement/v1/{companyId}/registrations/results/{courseId}/employees</code></td><td valign="top"><code>course</code>: one course across employees</td><td valign="top"><code>learning-get_training_assignments</code></td><td valign="top">Tried and successful</td><td valign="top">Yes</td><td valign="top">As company admin: 510 of 2,858 rows, 509 employees, with <code>employeeId</code> and <code>status</code> but <b>no due date and no completed date</b>. The test admin got 0 rows (the service account got a 403 in AL-200). Needs a list of courses first</td></tr>
<tr><td rowspan="1" valign="middle"><b>6. Apply the customer's concern definition</b></td><td valign="top">The customer's rule for what counts as a performance concern.</td><td valign="top">Without it the agent cannot decide who is a concern.</td><td valign="top">none, an input to the agent</td><td valign="top">the customer's rule</td><td valign="top"><code>rules.loadRulePack</code></td><td valign="top">Not tried</td><td valign="top">No</td><td valign="top">No endpoint. A strawman is in the Rules section below. No named owner yet, so "required course" and "low rating" cannot be decided</td></tr>
<tr><td rowspan="1" valign="middle"><b>7. Build a digest per employee</b></td><td valign="top">Turns the findings into a short summary per employee.</td><td valign="top">This is what the manager receives.</td><td valign="top">none, the agent computes it</td><td valign="top">counts, dates and labels, grouped by manager</td><td valign="top"><code>rules.evaluateAgainstPolicy</code></td><td valign="top">Not tried</td><td valign="top">No</td><td valign="top">Built from steps 1 to 5. No journal text and no review comments</td></tr>
<tr><td rowspan="1" valign="middle"><b>8. Send a task to the manager</b></td><td valign="top">Puts one to-do on each manager's Home page.</td><td valign="top">How the manager is told and can act.</td><td valign="top">Home ToDos service (a write)</td><td valign="top">one Home task per manager</td><td valign="top"><code>todos.createTodo</code></td><td valign="top">Not tried</td><td valign="top">Yes</td><td valign="top">A write, so not called in this read-only spike. <code>notifications.send</code> is a stub. The Agent Activity List says the Home task "needs to be scoped out more fully"</td></tr>
<tr><td rowspan="1" valign="middle"><b>9. Re-check on the next run</b></td><td valign="top">Remembers what was flagged last run, to avoid repeat tasks.</td><td valign="top">Stops the same task being sent again.</td><td valign="top">platform capability, no endpoint</td><td valign="top">what was flagged last time</td><td valign="top">run history and state (<code>findRuns</code>, <code>getState</code>, <code>putState</code>)</td><td valign="top">Not tried</td><td valign="top">No</td><td valign="top">Needed to avoid repeat tasks. Not part of this spike's reads</td></tr>
<tr><td rowspan="1" valign="middle"><i>Optional:</i> attendance signals</td><td valign="top">Optional: attendance exceptions and missed punches.</td><td valign="top">An optional extra signal.</td><td valign="top">to confirm</td><td valign="top">to confirm</td><td valign="top"><code>time-get_time_exceptions</code>, <code>time-get_missed_punches</code></td><td valign="top">Not tried</td><td valign="top">Yes</td><td valign="top">Only if the customer's definition uses attendance. Not in the proposal's POC scope</td></tr>
</tbody>
</table>

**No tool or no endpoint: what the table means.**
- **Endpoint exists, no curated tool** (marked *no curated tool*): the registry holds the route but nobody has wrapped and tested it. We called it through a temporary local tool (not committed). The real fix is for the owning team to curate it. This is amber on the Playbook scale.
- **POST searches:** the registry labels POST as non-read even when it only searches, so they stay Not tried until the owner agrees.
- **Stub, no endpoint:** a name with nothing behind it (for example the PIP status). We looked for where the data really lives and used that endpoint instead, with the stub named in the note.
- **No endpoint by design:** the rule, the digest and run history are not API reads, so the row says none and Read worked stays Not tried.
- **Data exists nowhere:** a gap, which is a finding and not a failure. Write what would unblock it. It feeds the verdict and the reduced version (red on the Playbook scale).
- **Endpoint not in the registry:** the API must be onboarded first, which is a platform need, not a spike fix. No row here hit this.

**Next live checks, in order:** a plain manager login for every "Yes" row, and which login the agent runs as (a question for the platform team); the review searches in step 2 (needs the Performance owner's OK); a way to read a report's training; and an employee who has a PIP entry and a completed review. Rights gaps and missing APIs are findings, not blockers.

## Rules

Strawman only. Nothing here is a customer's real definition, and the thresholds are placeholders to give the expert something to react to. Per the Playbook, rule values that vary by customer live in a versioned rule pack (loaded with `rules.loadRulePack`) with a named owner and effective dates, not in the agent, and each run records the version it used.

```json
{
  "ruleName": "performanceConcern",
  "version": "draft-0",
  "signals": [
    { "id": "review", "type": "reviewOverdueOrLowRated", "overdueDays": 0, "lowRatingLabels": ["TBD"] },
    { "id": "training", "type": "requiredTrainingOverdue", "overdueDays": 0, "requiredCourses": "TBD" }
  ],
  "optionalSignals": [
    { "id": "journalGap", "type": "noJournalEntryWhileOnPip", "windowDays": 60 }
  ],
  "flagWhen": "any",
  "output": { "groupBy": "manager", "fields": ["employeeRef", "signalId", "valueDays", "label"] }
}
```

Owner: TBD (named owner needed for acceptance). Reviewed by owner: no.

## Sample

Used so far: the Tin test company B6001, through two `conform` identities: `default` (NexusAdmin01, a test admin) and `rradmin` (a company admin). Covered: the roster and its managers (355 people with direct reports), a manager's reports, 60 rating scales, a report's ratings (2 rows), one upcoming-review schedule, journals for one report (1 entry seen by one login, 0 by the other), the PIP journal template and one report's journal filters (no PIP entry), the caller's own training (100 and 64 assignments) and one course's results across employees (2858 assignments). Not covered: a PIP entry, an overdue review, a completed review with a low rating, a plain manager login. B6001 does hold performance data (rating scales, ratings, a review schedule, journals), but it has not shown the flagged-versus-not-flagged cases the spike needs. Needed: one company with managers and their reports, plus:

- reviews: some overdue, some completed, at least one low rating label
- journals: some recent, some none, some older than 60 days
- assigned required training: some overdue, some completed, some not yet due
- a PIP example, if one exists (ask the expert how it is recorded)
- a login that can see it all (manager or performance admin), with both employees who should be flagged and employees who should not

A handful of employees under two or three managers is enough. Requested via Antonio (task 3 in `spikes.md`). The verdict still cannot rest on live evidence for the cases above that were not seen. No customer names, employee data, ratings or journal text go in this file.

## Platform needs

Capabilities from `agents.md` section 5:

- **Ring 0:** scheduled run, structured rule input, Home task, real notifications (`notifications.send` is a stub today).
- **Review and rating reads:** no curated tool. Needs curation of `ratings`, `ratingScales`, `upcomingReviews` and the `employeeReviews` searches, owner: Performance API owner (TBD).
- **PIP status:** the stub names have no source, but a PIP appears to be a journal template, readable as a journal count per employee. Needs a curated tool, and the Performance expert's confirmation that customers record a PIP that way.
- **Training reads:** the per-employee route ignores the employee id and the per-course route has no due date, so reading a report's training needs an answer from the LMS owner.
- **Identity:** which login the agent runs as (a service client was refused in Postman; a company admin works; a plain manager is untested). Owner: platform team.
- **Ring 3, only if needed:** a model step in the run, if a digest is judged not enough (PR-25, decided by this spike). The Playbook's design rule is that the run never calls a model, and that a model drafts rules or handles intake in an assistant step with a person approving, so this leans towards a structured digest.
- **Shared actions:** `rules.loadRulePack` and `rules.evaluateAgainstPolicy` (audit and report shape), and the training read shared with Agent 4 (AL-542).
- **Risks that apply to every agent (Playbook):** the PoC authorization is a stub, many reads need manager or admin rights that a run's service account would have to be granted, MCP tools are `preview` with no per-route conformance, and the PII masking layer is a no-op today. Learning is registered in operations mode and performance in mixed mode, and how that affects activity import is unconfirmed.

## Reduced version (if Go reduced)

Likely shape: review (overdue or low rating) and training only, one Home task per manager, digest of counts, dates and labels, dry run. Cut (this draft's proposal, not stated in Agent 25): the PIP and journal-gap signals until a PIP entry is seen and the expert confirms the journal template is how a PIP is recorded, attendance, and any model-written summary. The Agent 25 POC scope itself lists only the two signals above and a structured digest, and says the agent never changes records.

## Size and top risk

Size: TBD (sizing guess in `agents.md` is 3 person-days). Top risk so far: identity and rights. Every read passes as a test admin or company admin, and the same employee shows different journal entries to the two logins, so it is unknown what a plain manager or the agent's own identity can see. Next: per-employee review status needs a POST search nobody has called, and a report's training cannot be read with the per-employee route (it returns the caller's own list). "Overdue" works for the caller's own training, and "low-rated" works from `rating` against `maxRating`; "required" and "overdue review" are still open.

## Decisions and questions raised

- Answers or feeds PR-25 (model step in a run) and the "Likely" versus "Uncertain" split in `agents.md` section 2 (finding and tasking likely, summaries uncertain). Also feeds DN-11 (owner of the rule values).
- Open questions for the Performance expert:
  1. What counts as a "performance concern", with which signals, thresholds and windows, and who owns them? Is one signal enough ("any"), or are several combined?
  2. What does "overdue" mean for a review? When a review is overdue, who is it usually waiting on (employee self-review, manager, peers), and does the data show which step is late? Is "overdue" itself a concern, or only when the manager's step is late? Which rating labels count as low?
  3. Is PIP status real data somewhere readable? Tin shows a journal template named "Performance Improvement Plan (PIP)": is that how customers record a PIP?
  4. Is a journal gap a reliable signal, or does it only measure manager habits?
  5. Which manager should receive which task (one task per manager, all their reports in it, each with a suggested next step), how often, and how do we avoid repeat tasks next run? Does the Performance product already send overlapping reminders?
  6. What does a good result look like to the customer, and who owns the definition?
  7. How do you mark training as required, and where is that stored? The assignments read has no "required" flag, so the fallback is a customer-supplied list of required course ids. What does `assignmentTypeId` mean?
  8. Who is the named owner who signs off the rule values and each new version of the rule pack?
  9. Your Agent Activity List has "Get Disciplinary Journal Activity" (template type "Disciplinary Notice"). Is that how a PIP is recorded, or is a PIP something else?
  10. The activity list's review output has status and rating but no due date. How do we tell a review is overdue?
  11. The list also names attendance point balance and "Assign a Training" for this agent. Are they wanted in the POC, or later? (Assigning is a write.)
- Open technical questions: which route gives a per-employee review status and due date (`upcomingReviews` has a due-date field per review schedule but it was empty in the one row seen; the POST searches are untried), and under which rights (the proposal says `v3`, the registry lists `v1`)? Why does the same employee show 1 journal entry to one login and 0 to another? Which login does the agent run as? How does a manager read a report's training (the per-employee route returns the caller's own list; the per-course route has no due date)? Does the review status field show the current step, or only one overall status? Does a structured digest meet the "summarize performance documentation" need, or is a model step needed?
