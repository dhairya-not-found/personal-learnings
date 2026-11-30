# Tin Set-up: run the Agent Builder agent on your laptop

Written for: you, and any new dev who has to run the Agent API locally and use it from the Agent Builder web page.

Use **Git Bash** for every command, starting from `C:\Paylocity`.
Needs: Docker Desktop, .NET SDK, Node 18+, AWS CLI, and clones of `ai-labs-bets` (main) and `webplatform.ui` (branch `poc/ai-labs-bets-ui`).

---

## 1. The short version

- **Goal:** run the **Agent API** on your laptop in **AgentScript** mode and use it from the **Agent Builder** page.
- **Front-end:** it is not on main. It lives in `webplatform.ui` on the branch `poc/ai-labs-bets-ui`.
- **Backend:** it is on main in `ai-labs-bets`.
- **Tin** is a shared QA (test) copy of the Paylocity app. You do **not** install it or set it up. The backend only borrows a login token and (sometimes) a data gateway from it.
- **No code changes** are needed in either repo. Everything is local settings, secrets or git-ignored files.

---

## 2. What is Tin, and why you don't "set up" Tin

**What it is:** Tin is one of our shared pre-production environments (like Bronze). It already runs somewhere else. You can open it in a browser at https://tin.go.qa.paylocity.com/.

**Why you don't need it for this work:**
- The Agent Builder page talks **only to your local API**, through the dev server's proxy.
- The activity catalog (the list of tools) comes from a **file in the repo**.
- Test scenarios use **fake data**, and agents are saved in **your local Postgres**.
- Building, testing and publishing an agent never goes to Tin.

**Why it still shows up in the setup:** Tin is used in the background for two things.
1. The API gets its login token from Tin QA's sign-in service (`tinprovider.qa`), using the test user you save in user-secrets.
2. If the AI model calls a real data tool during chat, that call goes to the Tin QA gateway (`tingw.qa`).

**Why being able to open the Tin website is not the test:** signing in to the website proves you have a Tin login. It does not prove your laptop setup works. The real checks are in each step below.

---

## 3. What happened, step by step (the problems and fixes)

| # | Problem | Cause | Fix |
|---|---------|-------|-----|
| 1 | No database | The local Postgres had never been started | Started it from the repo's `localhost-docker-postgres` compose stack on port 5432. That creates the Agent Builder tables. A WorkEngine migration error (exit 139) appeared, and it is fine, because Agent Builder doesn't use that database |
| 2 | Only 3 activities loaded, not 365 | The local tool list file `Registry/.artifacts/mcp-registry.json` was never built, and building it needs a clone we don't have | Pointed the API at the prebuilt copy checked into the repo, using `Mcp__Registry__ArtifactPath` |
| 3 | The CLI couldn't log in | The user-secret `Mcp:Idp:TokenUrl` was missing | Set it to the documented non-secret value |
| 4 | Requests without a token had no caller | `LocalCaller` wasn't set | Set it to your own company and employee ID (the `pcty_co` and `pcty_id` values in your token) |
| 5 | Page error "no local Agent Builder API answered" (first cause) | The dev server's proxy file `proxy.conf.tin.override.js` didn't exist, so requests never reached the API | Copied it from its template |
| 6 | The same page error (second cause) | The browser sends its Tin login token. The local API can't tell who a Tin token belongs to and answers `401 caller_unknown` | Changed the proxy file to **drop the token** for Agent Builder routes, so the API uses `LocalCaller` |

**Other lessons from the path to get here:**
- The TUI's "Start ..." options start the API in **Prototype** mode. The Agent Builder agent needs **AgentScript** mode, so start the API with the command in step 6 instead.
- A 404 at http://localhost:55274 is normal. The API has no home page. It means the server is running.

---

## 4. Setup steps

### Step 0: Get these from the team first
- The gateway key (`Mcp:Gateway:ApiKey`)
- `Mcp:Idp:ClientId` and `Mcp:Idp:ClientSecret`
- A Tin test user (`<company>|<username>` and its password)
- The daily spend cap you're allowed to use (ask Jill or Scott)

**Why:** the API can't log in or reach the gateway without them. Never paste these into chat, git or a file.

### Step 1: AWS login (once per session)
```
aws sso login --profile ai-labs-dev
AWS_PROFILE=ai-labs-dev aws configure export-credentials --format process > /dev/null && echo "SSO ok"
```
**Why:** the agent's AI model runs on AWS Bedrock. Without this login you get "SSO Token has expired".
**Done when:** it prints `SSO ok`.

### Step 2: Postgres (once per machine)
**Open Docker Desktop first** and wait until the engine is running. Then follow the commands below, one at a time.

Go to the folder:
```
cd ai-labs-bets/localhost-docker-postgres
```
Create your `.env` file:
```
cp .env.example .env
```
Open `.env` and set `POSTGRES_PASSWORD`.

Start Postgres:
```
POSTGRES_PORT=5432 docker compose --env-file .env up --wait --build
```
Check it is running:
```
docker ps
```
**Why:** Agent Builder saves agents in a local database.
**Done when:** `docker ps` shows `ailabsbetsapi-postgres (healthy)`. A WorkEngine migration error is fine.
**Why not the TUI's Temporal Postgres?** That is a different database for a different tool.

### Step 3: User-secrets (once per machine, from the `ai-labs-bets` folder)
```
P=Api/AiLabsBetsApi
dotnet user-secrets set "Mcp:Idp:TokenUrl" "https://tinprovider.qa.paylocity.com/token" --project $P
dotnet user-secrets set "Mcp:Idp:Username" "<company>|<username>" --project $P
dotnet user-secrets set "Mcp:Idp:Password" "<password>" --project $P
dotnet user-secrets set "Mcp:Idp:ClientId" "<from the team>" --project $P
dotnet user-secrets set "Mcp:Idp:ClientSecret" "<from the team>" --project $P
dotnet user-secrets set "Mcp:Gateway:ApiKey" "<from the team>" --project $P
```
**Why user-secrets:** they are stored on your machine, outside the repo, so they can't be committed by accident.
**Done when:** this prints all the names with hidden values:
```
dotnet user-secrets list --project $P | sed 's/ = .*/ = <hidden>/'
```
Check that all six names are there. A missing one gives "Missing required configuration: Mcp:Idp:...".

### Step 4: Build (with the API stopped)
Run these from the `ai-labs-bets` folder, one at a time.

**4a. Check the API is not running:**
```
netstat -ano | grep :55274
```
It must print **nothing**. If it prints a line, the API is still running. Stop it first (Ctrl+C in its window), then run the check again.

**4b. Build:**
```
dotnet build Api/AiLabsBetsApi.AgentApi.Cli
```
**Done when:** the build ends with `Build succeeded`.

**Why stop it first:** a running API locks the files, and the build fails.

### Step 5: Set LocalCaller to yourself (once per machine)
Run these from the `ai-labs-bets` folder, one at a time.

**5a. Get your company ID and employee ID from a token:**
```
dotnet run --project Api/AiLabsBetsApi.AgentApi.Cli --no-build -- --print-token | tail -1 | node -e 'let s="";process.stdin.on("data",d=>s+=d).on("end",()=>{const c=JSON.parse(Buffer.from(s.trim().split(".")[1],"base64url"));console.log(c.pcty_co,c.pcty_id)})'
```
It prints two values. The first is `pcty_co` (company ID) and the second is `pcty_id` (employee ID). Note both down.

**5b. Save the company ID.** Replace `<pcty_co>` with the first value:
```
dotnet user-secrets set "AgentBuilder:Persistence:LocalCaller:CompanyId" "<pcty_co>" --project Api/AiLabsBetsApi
```

**5c. Save the employee ID.** Replace `<pcty_id>` with the second value:
```
dotnet user-secrets set "AgentBuilder:Persistence:LocalCaller:EmployeeId" "<pcty_id>" --project Api/AiLabsBetsApi
```

**Why:** the local API can't read a Tin token, so it needs to know who "you" are. It uses this value for requests that arrive without a token (see problem 6).
**Done when:** 5a prints two values. If it prints a token or an error instead, your machine can't reach Tin's sign-in service, so check step 3.

### Step 6: Start the API (keep this terminal open)
Run this from the `ai-labs-bets` folder.

**6a. Start the API.** Copy the whole block below and paste it as one command:
```
AgentBuilder__Implementation=AgentScript \
AgentApi__SpendGate__DailyCapUsd=200 \
AgentApi__MaxToolCallIterations=80 \
Mcp__Registry__ArtifactPath=Features/McpPoc/Registry/DeployArtifact/mcp-registry.json \
dotnet run --project Api/AiLabsBetsApi --launch-profile Kestrel --no-build
```

**6b. Wait about 20 seconds** and watch the log. Do not close this terminal. The API stops if you do.

**6c. (Optional) Check it is up.** Open a **second** terminal and run:
```
curl -s -o /dev/null -w "%{http_code}" http://localhost:55274/
```
It prints `404`. That is normal. It means the server is running.

**What each line of 6a does:**
- `AgentBuilder__Implementation=AgentScript`: the mode the front-end needs. **Why not Prototype:** it is the TUI default and doesn't work with the Agent Builder agent.
- `DailyCapUsd=200`: the most the server may spend on AI calls per day. This is a safety limit, not a charge. The default is $50. Use the value your team lead gives you.
- `MaxToolCallIterations=80`: lets one long turn make many tool calls.
- `Mcp__Registry__ArtifactPath=...`: loads the prebuilt tool list. **Why:** without it you get 3 activities instead of 365 (problem 2).

**Done when:** the log shows `AgentScript warm-up finished ... 365 methods ... 0 errors`. It may not print "listening", so wait about 20 seconds.

### Step 7: UI proxy file (once per machine)
In `webplatform.ui/apps/host/`, copy `proxy.conf.tin.override.example.js` to `proxy.conf.tin.override.js`. Then edit it so it **drops the token for `workflow/v1` routes** instead of forwarding it.
**Why:** the template forwards the Tin token. The local API can't tell who that is and answers `401 caller_unknown`. This file is git-ignored, so it won't be committed.
**Why not edit the template:** it lives in the `webplatform.ui` repo. Changing it means a code change there, which hasn't been done.

### Step 8: Start the UI and turn on live mode
1. Check out the `poc/ai-labs-bets-ui` branch of `webplatform.ui`.
2. Start the dev server (keep this terminal open):
   ```
   cd /c/Paylocity/webplatform.ui && npm run start:domains:offline --- --d=datascience
   ```
3. Open http://localhost:4200 and run this in the browser console:
   ```
   localStorage.setItem("pctyAgentBuilderLive", "true")
   ```
4. Reload the page.

**Why live mode:** it tells the page to use your local API instead of its built-in demo data.
**Restart the dev server** whenever the proxy file changes.

### Step 9: Ask the agent
Ask a few test questions. **Each turn is a real, billed AI call** on the AI-Labs-dev AWS account. It is OK to use the agent even though it is billed. You can check spend with "Check real Bedrock spend" in the TUI (Agent API tools menu).

---

## 5. What costs money and when

- **What it pays for:** AWS Bedrock, the AI model the agent runs on. It's billed by how much text goes in and out.
- **When it's spent:** only when the agent runs a turn, meaning a question or a command. A turn with many tool calls costs more.
- **When it's free:** starting the server, opening pages, the 404 page, printing a token and checking spend.
- **Whose money:** the AI-Labs team AWS account, not yours.

---

## 6. Stop everything
1. Press **Ctrl+C** in the API window and in the dev server window.
2. Postgres can keep running. To stop it: `docker compose stop` in `ai-labs-bets/localhost-docker-postgres`.
3. Check that everything is off:
   ```
   docker ps
   tasklist | grep -i -E "dotnet|AiLabsBets"
   ```

---

## 7. Quick fixes

| You see | Check |
|---------|-------|
| "no local Agent Builder API answered" | Is the API running? Does the proxy file exist? Was the dev server restarted after the file changed? |
| `401 caller_unknown` | A token is reaching the local API (step 7), or LocalCaller isn't set (step 5) |
| Only 3 activities in the warm-up line | `Mcp__Registry__ArtifactPath` is missing from the start command (step 6) |
| "Missing required configuration: Mcp:Idp:..." | User-secrets are incomplete (step 3) |
| "SSO Token has expired" | Run the AWS login again (step 1) |
| 403 or auth error on a data question | Gateway key or Idp values are wrong or missing (step 3) |
| Build fails with a file lock | The API is still running. Stop it first (step 4) |

---

## 8. Open items
- Confirm the daily spend cap with Jill or Scott before using $200.
- The proxy template in `webplatform.ui` tells devs to forward the token, which produces the 401. Fixing it means changing a file in that repo.

---

## 9. Learnings / Explanation: high-level design

This section explains the big picture of the setup above, for a new dev. No commands here.

### The picture

```
 ┌──────────┐   1. open page     ┌──────────────────────────┐
 │  User    │ ─────────────────► │  Front-end (Agent Builder)│
 │ (browser)│                    │  repo: webplatform.ui     │
 └──────────┘                    │  dev server @ :4200       │
                                 └────────────┬─────────────┘
                                              │ 2. /workflow/v1 calls
                                              ▼
                                 ┌──────────────────────────┐
                                 │ Dev-server proxy         │  (our "API gateway")
                                 │ proxy.conf.tin.override.js│  drops the Tin token
                                 └────────────┬─────────────┘
                                              │ 3. forwards (no token)
                                              ▼
                                 ┌──────────────────────────┐
                                 │ Agent API (the server)   │
                                 │ ASP.NET Core / .NET      │
                                 │ Kestrel @ :55274         │
                                 │ repo: ai-labs-bets       │
                                 │ mode: AgentScript        │
                                 └──┬─────────┬──────────┬──┘
              4. save/load agents   │         │          │ 6. only if a chat turn
                                    ▼         │ 5. run   │    calls a real data tool
                       ┌────────────────┐     │ the model│
                       │ PostgreSQL     │     ▼          ▼
                       │ Docker @ :5432 │  ┌──────────┐ ┌─────────────────────┐
                       │ (local)        │  │AWS Bedrock│ │Tin QA gateway       │
                       └────────────────┘  │(AI model) │ │tingw.qa             │
                                           └──────────┘ └─────────────────────┘
                                              ▲
                          Login token ────────┘ from Tin QA sign-in (tinprovider.qa)
                          Tool list: mcp-registry.json (a file in the repo, 365 activities)
```

### The pieces

| Layer | What it is | Technology | Where it runs |
|---|---|---|---|
| **User** | A developer using the Agent Builder page | Browser | Your laptop |
| **Front-end** | The Agent Builder web page. It is on branch `poc/ai-labs-bets-ui`, not main. | `webplatform.ui` repo, Node 18+ dev server (`npm run start:domains:offline`) | `localhost:4200` |
| **"API gateway"** | The dev server's proxy. It is not a real gateway. It forwards API calls to the local server and removes the Tin token, so the API doesn't reject it with `401 caller_unknown`. | A JS proxy config file, `proxy.conf.tin.override.js` | Inside the dev server |
| **Server** | The Agent API. It runs the agent, saves agents and calls the AI model. | **ASP.NET Core on .NET**, hosted by **Kestrel**, started with `dotnet run` | `localhost:55274` |
| **Database** | Stores the agents you build. | **PostgreSQL** in **Docker** (`docker compose`) | `localhost:5432` |
| **AI model** | Does the thinking. This is the only part that costs money, billed per turn. | **AWS Bedrock** (via the `ai-labs-dev` SSO login) | AWS cloud |
| **Auth** | Gives the server a login token. The test user's credentials sit in user-secrets. | Tin QA sign-in service (`tinprovider.qa`) | Shared QA |
| **Data tools** | Real data calls, used only if the model needs them. | Tin QA gateway (`tingw.qa`) | Shared QA |
| **Tool list** | The catalog of 365 activities the agent can use. | A JSON file, `mcp-registry.json`, in the repo | On disk |
| **Secrets** | Passwords and keys, kept out of git. | `dotnet user-secrets` | Your machine |

### Typical request flow

1. You open `localhost:4200`. Live mode (`pctyAgentBuilderLive`) makes the page call your local API instead of demo data.
2. The page sends a request. The proxy removes the Tin token and passes it on.
3. The Agent API gets a request with no token. It uses `LocalCaller` (your company ID and employee ID) as the caller.
4. The API loads or saves your agent in local Postgres.
5. When you ask the agent something, the API sends it to AWS Bedrock. This is the billed part.
6. If the model needs real data, the API calls the Tin QA gateway, using the login token from `tinprovider.qa`.

### Where Tin fits

Tin is a shared QA copy of the Paylocity app, and you don't install it. We only borrow two things from it: the login token and, sometimes, the data gateway. Everything else runs on your laptop, except Bedrock, which is on AWS.
