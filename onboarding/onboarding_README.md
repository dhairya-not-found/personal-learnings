# AI Labs Onboarding

## 0. Start here

- [Facility information](https://paylocity1.sharepoint.com/sites/Facilities2?TeamsCID=acc3e8df-d70c-4ecf-83fd-43c3504133cb) - click on the Rochester office.
- Get your laptop set up; contact EUC if there are any issues.
- Get your badge from EUC.

### Installation protocol

Whenever you install anything:

1. Look for it on either Company Portal or MyApps, whichever has it first.
2. If not present, ask Antonio, then get it from Google.
3. When in doubt, ask anyone on the team without hesitation.

## 1. How to make access requests

1. Go to [MyApps](https://myapps.microsoft.com/).
2. Search "identity" and click on **identity@PCTY**.
3. The UI will look like this:

   ![UI will look like this]({FA1D4F59-AF11-4125-A35A-1521955BC645}.png)

4. Click **Manage User Access** > select your name > enter the name of the request you want to make > **Submit**.

### Requests to make

Make these requests in **identity@PCTY**. They take a day or two to approve.

- [Claude](https://sailpointiq.paylocity.com/identityiq/identityRequest/identityRequest.jsf#/request/0000057622)
- [GitHub](https://sailpointiq.paylocity.com/identityiq/identityRequest/identityRequest.jsf#/request/0000057817)
- [AWS](https://sailpointiq.paylocity.com/identityiq/identityRequest/identityRequest.jsf#/request/0000057822) (2 requests: `awsgf-ai-labs-dev-poweruser` and `awsgf-ai-labs-dev-readonly`)
- [Docker](https://sailpointiq.paylocity.com/identityiq/identityRequest/identityRequest.jsf#/request/0000057842)
- [PluralSight](https://sailpointiq.paylocity.com/identityiq/identityRequest/identityRequest.jsf#/request/0000057859)
- [Developers - Developers DL](https://sailpointiq.paylocity.com/identityiq/identityRequest/identityRequest.jsf#/request/0000057877) - covers some future PCTY company meetings.
- [TeamCity](https://sailpointiq.paylocity.com/identityiq/identityRequest/identityRequest.jsf#/request/0000057951)

## 2. Accounts and access

### 2.1 Slack

- Get Slack from the **Company Portal**.
- Make sure you have access to at least these channels:

  ![Slack channels](slack-channel.png)

### 2.2 GitHub

- Recommended: create a new GitHub account with your Paylocity email (search on Google). You can add your Paylocity email to a personal account, but your personal repos will then face restrictions.
- Then follow [Requesting Access to Paylocity GitHub Organization and Teams](https://paylocity.atlassian.net/wiki/spaces/GIT/pages/57836685/1.+Requesting+Access+to+Paylocity+GitHub+Organization+and+Teams).
- Optional: install GitHub CLI. It needs a Personal Access Token (PAT), which you should have created via the link above.
- Request to join the [AI Labs team on GitHub](https://github.com/orgs/Paylocity/teams/ai-labs).

### 2.3 JIRA

- Open the [AI Labs JIRA board](https://paylocity.atlassian.net/jira/software/c/projects/AL/boards/7896?assignee=unassigned&visitedUserSeg=true).

### 2.4 TeamCity / Jenkins

- Get access through **Microsoft Windows Domain** at [TeamCity](https://ci.paylocity.com/login.html).

### 2.5 Monitoring

- Open [Datadog](https://app.datadoghq.com/apm/home?env=%2A&page=1&view=services).

## 3. Tools to install

### 3.1 IDE

- I personally use VS Code. Get the latest version from MyApps or Company Portal.
- Claude: I have the desktop Claude app installed, but I primarily use the Claude extension in VS Code.
- Rider is another IDE option; I have not installed it yet.

### 3.2 Docker

1. Open Company Portal (search in Windows) > search "Docker" > install the latest version.
2. Follow [Docker for Local Testing](https://paylocity.atlassian.net/wiki/spaces/DE/pages/117833989/Docker+for+Local+Testing).

## 4. Repos to clone

- [AI Labs multi-country payroll engine design](https://github.com/Paylocity/ai-labs-multicountry-payroll-engine-design)
- [AI Labs](https://github.com/Paylocity/ai-labs)
- [AI Labs bets](https://github.com/Paylocity/ai-labs-bets)
- [Web platform UI](https://github.com/Paylocity/webplatform.ui)

> **Note:** Clone, build, and run tests for the `ai-labs-bets` and `webplatform.ui` repositories.

## 5. Working expectations (ai-labs-bets repo only!)

### Rules to know early

- Write summaries and links, never copies. JIRA and Confluence contain customer and employee names, and git history is permanent. Write your conclusion and link the ticket key instead of pasting its contents.
- The source wins. If a document disagrees with the code or Confluence, the document is wrong.
- Every document has frontmatter saying who wrote it, when, and which commit it was checked against.
- Boundary rule: if a document has to change in the same PR as the code, it belongs in that code's repository, not here.
- To add a finding, run `/research <page, ticket, or question>`, review the file it writes, and commit it yourself.

### Suggested first week

1. Read `overview.md`. It is written for non-engineers and is the gentlest introduction.
2. Read one example agent: `birthday-reminders.agent.yaml`, then its C# version, `birthday-reminders.cs`.
3. Run the tests: `dotnet build AiLabsBets.slnx`, then `dotnet test AiLabsBets.slnx`. Then read a couple of tests under `Common/.../UnitTests/AgentBuilder/`. Tests are the quickest way to see how each piece behaves.
4. Run the API and build an agent in chat by following `authoring-runbook.md`. You will need VPN, `aws sso login --profile ai-labs-dev`, and the user-secrets listed in the AgentApi runbook.
5. Keep `vocabulary.md` open as your reference for the language.

### Team habits

- Read `docs/code-standards.md` before writing code.
- Never open a PR until you have personally reviewed the change.