# P1-7 Performance coach (AL-645): notes and questions

Sources: [AL-645](https://paylocity.atlassian.net/browse/AL-645), [Agent 25 proposal](https://paylocity.atlassian.net/wiki/spaces/AL/pages/4244439266), and `ai-labs-bets/docs/AgentBuilder/mvp/spikes/P1-7.md` (data map). No real customer, employee, rating or journal data belongs in this file.

## 1. What this is, in one paragraph

A weekly agent that checks every employee in one company against a customer-defined "performance concern" rule, and sends each manager one task listing the reports who need attention, why, and a suggested next step. It only reads and reports. It never changes a review, goal, plan or training assignment. The spike (AL-645) answers go / no-go, not "build it".

## 2. Scope of the POC (simple meaning)

- **One company, one manager population:** one customer, and one group of managers (and their reports). Not all of Paylocity.
- **Every employee in that company:** within the scope, the agent checks everyone, no sampling. The managers chosen define who is in scope.
- **Two signals only:** an overdue or low-rated review, and overdue required training.
- **One Home task per manager.** Digest of counts, dates and labels. Dry run first.
- **Later signals (out of POC):** no journal entry in 60 days while on a PIP, and attendance.

## 3. The signals

**Overdue review.** The proposal never defines "overdue". The natural reading is: the review has a due date, its status is not completed, and today is past the due date. The customer's rule can add a grace period. Open: is it the manager's step or the employee's self-review that is late, and does the data show which step?

**Low-rated review.** The review is complete, but the rating label is below a threshold the customer picks. Only the label is read, never comments.

**Overdue required training.** Computed from due date and completed date, because the read has no overdue filter.

**Journal gap (later signal).** Journal = a manager's notes on an employee over time. The agent reads only count, latest date and titles, never the text. The signal is "on a PIP and no entry in 60 days".
- It measures manager behavior, not employee performance. A missing entry can be the manager's habit, a different tracking method, leave, or a new manager.
- So it is weak alone, in both directions (false alarms and missed concerns). Use it only as a supporting signal next to a PIP or a bad review, and word the task as a prompt to the manager, not a finding against the employee.
- It also depends on PIP status, which has no real source yet. This is why it is out of the POC.

## 4. Data map, simple version

| Fact | Source | Status |
|---|---|---|
| Employees and managers | `coreHr-find_people`, `coreHr-get_person` | Tool exists. "To confirm". Not tried |
| Journal count and latest date | `performanceManagement-get_journals` (`view=latest`) | Tool exists. Returns date and title only. Not tried |
| Journal entries in last 60 days | Same tool, `view=list` | No date filter. Compute the gap from the latest date |
| Overdue training per employee | `learning-get_training_assignments`, `scope=employee` | Tool exists. Compute "overdue" yourself. Status values undocumented |
| Training across a course | Same tool, `scope=course` | Needs LMS admin. Got 403 in AL-200. Skip for POC |
| Review due date and status | REST only (`employeeReviews`) | **Deferred**. No tool. Proposal says `v3`, registry says `v1` |
| Review rating label | REST only (`.../employeeReviews/ratings`) | **Deferred**. Same |
| PIP status | `performance.getPipStatus` | **Stub**. No real source found |
| Attendance (optional) | `time-get_time_exceptions`, `time-get_missed_punches` | "To confirm" |
| Manager task | `todos.createTodo` | Real, but a write. Do not test in the spike |
| Notifications | `notifications.send` | **Stub** |

Every "Read worked in Tin?" cell is still "Not tried".

## 5. Words to remember

- **Deferred:** the endpoint exists, but the team chose not to wrap it as a safe, tested agent tool yet (outside the S1 slice, AL-198). Fix: curate it, or make a raw REST call.
- **Stub:** a placeholder name with nothing real behind it. Fix: find where the data lives, then build it.
- **PIP:** performance improvement plan, a formal improvement program for an employee.
- **Curation:** wrapping a raw API endpoint as a tested agent tool.

## 6. What I can test now, and what I can't

**Can test (after I have a test company):** people and managers, journal count and latest date, journal list, overdue training with `scope=employee`.

**Can't test yet:** review status and rating (no tool, unproven rights), PIP status (stub), training by course (needs LMS admin), attendance (to confirm), notifications (stub).

**Don't test:** `todos.createTodo`. The spike is read-only, with no writes against any environment.

**Suggested order:**
1. Confirm the test company.
2. Run one journal read and one training read.
3. Try a raw REST call for reviews (which path exists, what rights, what it returns). This is the biggest unknown, because two of the three named signals are unproven.
4. Record results in the "Read worked in Tin?" column.

Possible helpers in the repo: `mcp-conform-domain-tools` (run a domain's tools live against Tin) and `mcp-determine-user-permissions`. Not run yet.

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
1. What exactly is a "performance concern"? Which signals, thresholds and windows, and who owns the definition?
2. What does "overdue" mean for a review (past due date, and whose step is late: employee, manager or peers)? Is overdue itself a concern, or only when the manager's step is late?
3. What is a low rating? Which rating labels count?

**Evaluation**
4. How do we evaluate an employee's progress, and once we have, how do we decide that it is a performance concern? Is it one signal ("any") or several combined?
5. What does a "good result" look like? Example: one short weekly task per manager, listing the reports who need attention, the evidence (counts, dates, labels), and a suggested next step, so HR sees fewer concerns surfacing for the first time at review time.

**Data and reliability**
6. Can we get reliable PIP status for an employee, or is it only a convention in reviews or journals?
7. Is a journal gap a reliable signal, or does it only measure manager habits?
8. Which review and rating reads exist (`v1` vs `v3`), and what rights does the run identity need?
9. Can overdue training be read per employee without LMS admin rights?

**Output**
10. How do we summarize performance documentation per employee: does a structured digest (counts, dates, labels) meet the need, or does it need a model step in the run?
11. What follow-up tasks should the managers get, and how are they assigned? One task per manager, with all their employees in that one task and a suggested next step for each.
12. How often do tasks go out, and how do we avoid repeat tasks on the next run? Does the Performance product already send overlapping reminders?

## 9. Open items and next steps

- Confirm the test company (asked Jill on Nov 24). Antonio is requesting one.
- Book the Performance expert (Antonio is asking Christine Pellini).
- Try one journal read and one training read.
- Try the raw REST review reads.
- Create or complete the write-up in `docs/AgentBuilder/mvp/spikes/P1-7.md`.
- Name an owner for the concern definition. Acceptance needs a named owner to review it.
- Final deliverables: findings table, concern definition for one customer, proposed POC, go / no-go, and a digest-vs-model-step recommendation.
