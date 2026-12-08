# Tin API requests for agent activity spikes

`.http` requests against the Tin QA gateway, one per endpoint, for spikes that need to know
whether a Paylocity API can back an agent activity. Run them from Rider's HTTP client, from
VS Code with the httpyac extension (see "Using VS Code") or from httpyac's command line (see
"Using the httpyac command line") to see a real response, instead of trusting an OAS file or a
proposal page.

New to this? Open `../activity-endpoints-walkthrough.html` in a browser for a guided tour of the
requests, logins, endpoint sources and the `find-activity-endpoints` skill.

| Folder | Story | What it explores |
|---|---|---|
| `performance-coach/` | AL-645 | Reviews, ratings, journals, training and supervisors for the Performance Management Coach agent |
| `scheduled-not-cleared/` | AL-552 | Positions and their required skills, shifts, employee skills and training for the Scheduled-But-Not-Cleared agent |

## Setup (once)

1. Get a filled-in `http-client.private.env.json` from Scott and put it in this folder. It's
   gitignored, so it never reaches git; the committed `.example` copy shows which keys it holds:
   - `apiKey`: the gateway key sent as `X-Pcty-Api-Key`. Without it Tin returns 403. This is all the
     impersonation logins need.
   - `idpClientId`, `idpClientSecret`: the Tin IdP client (the same values as `Mcp:Idp:ClientId` and
     `Mcp:Idp:ClientSecret` in the AiLabsBetsApi user secrets). Password logins only.
   - `password_<alias>`: one per password user in `users.json`. Each user's `description` says where
     its password came from, if you ever need to look one up.
2. When a user is added to `users.json`, add its `password_<alias>` to your private file.
3. Pick the `tin` environment once (Rider's HTTP client environment selector, or httpyac's).

## Running a request

1. Log in: run the `auth/login-<alias>.http` file for the user you want. It makes that user the
   one every request sends: it stores the token and sets `companyId`, `employeeId` and `personId`
   from the token's claims (`tinUser` holds the username). The token lasts an hour; log in again
   when requests start returning 401.
2. Run any request. Each one checks the status code. The header comment says which story question
   it serves, the registry operation it calls, the user it was checked as, and the other query
   parameters the API accepts.

**Large responses** (for example `training-due-company.http` as an admin, thousands of rows) aren't
shown in Rider's response window: Rider saves them to a file and shows only a link. Click the link to
open the JSON in an editor tab. Every response is saved under `.idea/httpRequests/` as request history,
which isn't committed, so the employee data in it stays on your machine.

**Switching users** is running a different login file; nothing else changes.
Requests that use `{{employeeId}}` or `{{personId}}` then point at the new user's own employee. The
values are global variables, so they last until the IDE (or VS Code window) restarts; log in again
after a restart.

There's one login file per user in `users.json`; each user's `description` says what it's for and
where it came from. There are two kinds:

- **Impersonation (`"kind": "impersonate"`): use these first.** The login is a GET to the Core HR
  Test Bench's `ServerToken` route, which returns a token for any employee at any company, with
  **no password**. Requests get that employee's rights. It works only in QA, and only for reads:
  you may use it for GET requests only. It's an internal, undocumented Test Bench route, so it can
  break without notice; that's why the password users stay as a fallback. The token's standard
  claims belong to the Test Bench user (`lluthor`, company 1); the login reads the employee's ids from
  the `*_imp` claims. Checked 2026-12-04: every request in this folder got the same status impersonating
  NexusAdmin01's employee as logging in with its password.
- **Password**: the classic Tin login, with the user's password from your private file.

| Login files (`auth/login-<alias>.http`) | Who |
|---|---|
| `impNexusAdmin`, `impSkillsAdmin` | NexusAdmin01's and CoAdmin96880007's employees (B6001), by impersonation |
| `pmCompanyAdmin`, `pmCompanyAdmin2`, `pmReviewer`, `pmSupervisorReviewer`, `pmSupervisor`, `pmEmployee`, `pmEmployee2` | The Performance Management team's test employees in B6001, one per role, by impersonation |

To impersonate someone new, add a `users.json` entry with `"kind": "impersonate"`, `companyId`,
`employeeId` (the numeric employee id, the token's `pcty_id`) and a description of the role, then run
the generator. Pick an employee who has the role the agent activity would run as.

Password users (all 16 logged in on 2026-12-04):

| Company | Login files (`auth/login-<alias>.http`) |
|---|---|
| B6001 | `nexusAdmin` (default, most reads), `recognitionAdmin` (HR-admin-gated reads), `skillsAdmin` (company-wide skills), `b6001Admin`, `b6001Employee` (no admin rights) |
| CS6000 company set (requests go to B6001) | `cs6000Admin`, `cs6000CsAdmin` |
| 33010 (a supervisor hierarchy) | `c33010Employee`, `c33010Supervisor`, `c33010BigBoss` |
| 6700 | `c6700Employee` |
| 100471 | `timeoffEmployee`, `timeoffApprover` |
| N9831 | `n9831Admin` (the Skills team's Cypress user) |
| CS9831 company set | `cs9831Admin` (set `requestCompanyId` in `users.json` before using it) |
| 1 | `ckent` |

Most requests' fixed ids in `http-client.env.json` (positionKey, scheduleId, courseId and so on)
come from B6001, so they only make sense for B6001 users.

To add a user, add it to `users.json`, add `password_<alias>` to your private file (and an empty one
to the `.example` file), and run the generator. For a company-set login (username `CSxxxx|...`), also
set `requestCompanyId` to a company in the set: the token names the set, which the APIs don't accept
as a company.

To check many requests at once from a terminal, run `node tools/http-requests/check.mjs` from the
repo root, optionally followed by `--user <alias>` and a folder name or file-name prefixes. It reads
the same files, logs in the same way, sends each GET once and prints the status code and the
response's field names, never values.

## Using VS Code

VS Code needs the **httpyac** extension (`anweber.vscode-httpyac`), which reads JetBrains-format
`.http` files, `http-client.env.json` and `http-client.private.env.json`, and runs the
`> {% ... %}` response scripts these files use. The more common **REST Client** extension won't work:
it ignores the env files and the scripts, so logging in wouldn't set the token.

1. Pick the environment: open the httpyac view in the activity bar (the left sidebar), find `tin`
   in its environments list, and click the checkmark next to it. Without it, `{{testBenchUrl}}` and
   `{{gatewayUrl}}` don't resolve.
2. Open a `.http` file. There's no green arrow in the gutter as in Rider. Instead, httpyac puts a
   grey `send` link just above the request line, and a send button in the editor's top-right
   toolbar (Ctrl+Alt+R sends the request under the cursor). If neither shows, check that the status
   bar's language mode says `HTTP`, not `Plain Text`.
3. Follow "Running a request": send a login file first, then any request.

Tried in VS Code with httpyac on 2026-12-04: the login files and requests work there too.

## Using the httpyac command line

The same files run from a terminal with httpyac's CLI, with no IDE. Run it from this folder, so it
finds the env files:

```bash
cd docs/Activities/http
npx -y httpyac@6 send auth/login-pmSupervisor.http performance-coach/direct-reports.http --env tin --all -o short
```

- **Put the login file first, in the same command.** The login's token and ids are global variables
  that last only for one httpyac run, so a request sent by a separate command has no token.
- `--env tin` picks the environment; `--all` sends every request in the files.
- `-o` chooses what's printed: `short` gives the status and test results, `body` the JSON,
  `response` the headers and body. Bodies are employee data; don't paste them anywhere (see "Rules").
- A quoted glob runs a whole folder, for example `"performance-coach/*.http"` in place of the
  request file. Keep it to one folder at a time.
- `npx` downloads httpyac on first use; `npm i -g httpyac` installs it so you can type `httpyac send`.

Tried 2026-12-04: the command above returned 200 for both requests.

## Rules

- **Read-only.** Both spikes forbid writes against any environment. The generator refuses any
  operation that isn't a read.
- **No customer or employee data in the repo.** Don't paste response bodies into docs, Jira or
  Confluence. Rider keeps responses under `.idea/httpRequests/`, which isn't committed. Record
  status codes and field names only.
- Keep the load light: single requests, no loops over employees.

## Adding a request

The `.http` files are generated. Don't edit them by hand, because the next run overwrites them.

1. Add an entry to `requests.json`:
   ```json
   {
     "folder": "performance-coach",
     "file": "supervisors",
     "story": "AL-645",
     "purpose": "Manager population: who supervises whom",
     "operationId": "GET /coreHR/v1/peopleAssociations/companies/{companyId}/employeeSupervisors",
     "query": { "Limit": 25, "Offset": 0 },
     "notes": ["NexusAdmin01 gets 200."]
   }
   ```
   - `operationId` is the key of the endpoint in the compiled API registry,
     `Api/AiLabsBetsApi/Features/McpPoc/Registry/DeployArtifact/mcp-registry.json` (`"METHOD /path"`).
     That registry is built from the gateway's OAS repo, `apip-krakend-provisioning`, and holds every
     operation (about 4,000) of the roughly 100 APIs listed in `Mcp:AllowedApis` in
     `Api/AiLabsBetsApi/appsettings.json`, not just the ones with MCP tools.
   - For an API outside that list, add `"source": "krakend"` and use the key `krakend.mjs` prints
     (`"METHOD /gatewayRoute"`). It reads the gateway's provisioning repo directly (about 380 APIs).
   - `path` values default to `{{name}}` env variables (`{{companyId}}`, `{{employeeId}}`); set
     `"path": { "positionKey": "123" }` to give a literal.
   - `query` holds the parameters to send. The generator lists the others as comments.
   - `expectStatus` (default 200) is the status the test checks for.
2. Run `node tools/http-requests/generate.mjs` from the repo root. It checks every entry against
   the registry (operation exists, is a read, query names are declared) and skips bad entries with
   a reason.

### Finding an endpoint

Two search scripts, run from the repo root. Each regex must match; `--reads` keeps GETs only.

- **The MCP registry** (about 100 APIs, with permission-probe results and the curated MCP tool that
  already uses an endpoint):
  `node tools/http-requests/search.mjs <regex> [--domain <domain>] [--reads]`
- **Every API behind the gateway** (about 380), from the gateway's provisioning repo. It also shows
  whether the dev API key is allowed (`devKeyOk`), the backend URL and the owning team:
  `node tools/http-requests/krakend.mjs <regex> [--api <name>] [--reads]`.
  It needs a local clone of `Paylocity/apip-krakend-provisioning` (default
  `C:\Paylocity\apip-krakend-provisioning`, or set `KRAKEND_REPO`); run `git fetch` in it now and then.

The Core HR Test Bench (https://tinappsb.qa.paylocity.com/CoreHRTestBench/api-test/) is another way
to try coreHR endpoints from their swagger definitions in the browser.
