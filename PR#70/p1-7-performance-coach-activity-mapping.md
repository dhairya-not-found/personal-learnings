# P1-7 Performance coach: activity list mapped to APIs, rights and the run identity

Written 2026-12-09 for Dhairya's own notes. It answers the four questions Scott asked about Christine's activity list (`agent activity.txt`), for the 20 activities, using the AL-645 spike, the MCP registry, `security-and-access.md` and Confluence.

**Scott's four questions**

1. Which API and endpoint(s) serve the data for each item?
2. What token type and security resource or scope does each endpoint need?
3. What security principal and token type will run the workflow?
4. Can the workflow runner call each endpoint? If not, what has to change?

---

## 1. The answers that apply to every row

### Question 2: token type and security resource or scope

- **Scope names are not documented anywhere I could reach.** The registry holds no scope data, and a Confluence search found nothing. Only the API owners can name them: Performance Management, Learning, Core HR (PeopleAssociation) and Communication (ToDos).
- **What we do know is the rights we saw.** Every test used a user login (an impersonation token or a password token), never a client credential.
- **The pattern:** a report's own manager, or an admin, can read that report's reviews, training and journal notes. A colleague or another manager gets 0 rows, 401 or 403.

### Question 3: who runs the workflow

| | Principal and token | Status |
|---|---|---|
| **Today** | One shared **service account**, with a password-grant token (`PasswordGrantTokenProvider`, the `Mcp:Idp:*` settings) | In use |
| **Draft target** | An **on-behalf-of agent token** with the user's rights, scoped down to the declared tools for scheduled runs | Draft TRD, not built |
| **Scott's expectation** | A **client credential** (an application, not a user). It has no employee id | Not tried |

Open decisions: SEC-1, SEC-5, Q-13 and Q-58.

### Question 4: what can block the runner

- **Rights as the runner:** nothing was tried as a client credential. The AL-200 service account got a 403 reading other employees' training assignments (it is not an LMS administrator). It could read `supervisors` per the repo's AL-200 note, though a Postman service client was refused for it in this spike (unresolved).
- **No employee id in a client credential token:** every endpoint below puts the employee id in the path or body, so the agent has to supply it.
- **Gateway:** it is a per-API client allowlist, so the agent's client must be on each API's list.

---

## 2. Activities we touched (6)

### 1. Get Performance Review List: **USED** (overdue and low-rated review)

| Question | Answer |
|---|---|
| Endpoint | `POST /performanceManagement/v1/companies/{companyId}/reviewSearch/reviews` (PerformanceManagementApi). Body: company id and employee id |
| Rights seen | The report's own manager or an admin. A colleague gets an empty answer |
| Can the runner call it? | **Not yet.** It is a POST, so the registry does not flag it as a read |
| What has to change | A read flag in the registry, a curated tool, and the Performance API owner's agreement |
| Mismatch with the activity | Checked 2026-12-09: employee id, cycle name, form name, status and text filters work. No date-range filter found, and no rating filter in the request, so the agent filters those on the returned rows |

### 2. Get Journal Activity: **USED, optional** (journal gap, cut from the first version)

| Question | Answer |
|---|---|
| Endpoint | `GET /performanceManagement/v1/journalV2/journals/companies/{companyId}/employees/{employeeId}/snippets` (PerformanceManagementJournalApi) |
| Rights seen | The report's own manager or an admin. A colleague sees nothing |
| Can the runner call it? | A curated tool exists (`get_journals`). Rights as the runner are untried |
| What has to change | Nothing for the read. The rows have no template type, so a template filter (untried) or a detail read is needed |

### 4. Get Disciplinary Journal Activity: **USED, optional** (PIP, cut from the first version)

| Question | Answer |
|---|---|
| Endpoints | No single read. Two reads: `GET /performanceManagement/journalV2/v1/companies/{companyId}/templates` (template type 3 is disciplinary), and `GET .../journalV2/journals/companies/{companyId}/employees/{employeeId}/filters` (folders with a template id and a count) |
| Rights seen | The template list worked for every login. The folders need the report's own manager or an admin |
| Can the runner call it? | No curated tool for either read. Rights as the runner are untried |
| What has to change | Curated tools for both reads. No real PIP entry was seen, so the match is unproven (Q-53) |

### 5. Get List of Assigned Trainings: **USED** (overdue training)

| Question | Answer |
|---|---|
| Endpoint | `GET /learningManagementApi/v1/companies/{companyId}/employees/{employeeId}/assignments` (LearningManagementApi) |
| Rights seen | The report's own manager or an admin. Another manager gets a 403 |
| Can the runner call it? | **Probably not today.** The AL-200 service account got a 403 reading other employees' training assignments (not an LMS administrator) |
| What has to change | Give the run identity the right to read a report's training. Also: no "required" flag (API-40) and no completed date, so the output does not match the activity |

### 9. Get Employee List: **USED** (find the managers and their reports)

| Question | Answer |
|---|---|
| Endpoints | `GET /coreHR/v1/peopleAssociations/companies/{companyId}/employeeSupervisors` and `.../employee` (direction down) (PeopleAssociationApi) |
| Rights seen | Worked for all five test logins. A Postman service client was refused (403) for the managers list, but the AL-200 note says the service account could read it (unresolved) |
| Can the runner call it? | A curated tool exists (`find_people`). The manager's id must be passed as a parameter |
| What has to change | Nothing for the read. A client credential has no employee id, so the agent supplies it |

### 10. Create Task on Home: **read touched, write not tried**

| Question | Answer |
|---|---|
| Endpoint | Read: `GET /communication/v1/companies/{companyId}/employees/{employeeId}/todos` (CommunicationToDosApi), count only. Write: not called |
| Rights seen | The count needs no special right. The write's rights are unknown |
| Can the runner call it? | The write path is unproven, and it is the one write the agent needs |
| What has to change | A curated tool for the count. Prove the create call and its rights |

---

## 3. Activities we did not touch (14)

### Related, but not used (4)

| # | Activity | Why it is not used |
|---|---|---|
| 3 | Create Journal | A write. The agent never changes records |
| 6 | Get List of Company Trainings | Not in the data map. Read once on 2026-12-09: `POST /learningManagementApi/v2/relationships/{companyId}/trainings` gave 200 for an admin, a manager and a plain employee, with title, created and updated dates. No curated tool. Not tried as the runner |
| 7 | Assign a Training | A write. It is open question Q-57, and a curated tool exists in the repo |
| 8 | Get Attendance Point Balance | Open question Q-57. Never looked at |

### Not related to the performance coach (10)

These belong to other agents (Health Care Credential to Work and Prevailing Wage).

| # | Activity |
|---|---|
| 11 | Get List of Employee Skills |
| 12 | Launch a Workflow |
| 13 | Send Text Message |
| 14 | Send Email Message |
| 15 | Generate a Scheduled Report |
| 16 | Export Performance Reviews |
| 17 | Generate a Report on Demand |
| 18 | Get List of Employee Jobs |
| 19 | Get Employee Base Rates |
| 20 | Ability to Parse a document |

---

## 4. One-line summary

Of the 6 activities we touched, none has been proven for the runner. Only the employee list (9) has a curated tool and works for every test login. The review search (1) needs a read flag, training (5) probably needs a rights change, and the PIP reads (4) and the Home task write (10) need tools or proof.

## 5. Sources

- `docs/AgentBuilder/mvp/spikes/P1-7.md`, the data map.
- `docs/AgentBuilder/mvp/security-and-access.md`, section 2 (identity).
- `Api/AiLabsBetsApi/Features/McpPoc/Registry/DeployArtifact/mcp-registry.json`, the operations and their read flags.
