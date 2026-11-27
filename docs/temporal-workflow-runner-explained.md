# The Temporal WorkflowRunner, explained two ways

> **Scope** - the `Temporal/WorkflowRunner` worker in `ai-labs-bets`, how it gets work from the Agent API, and how it reaches Tin. It does not cover Temporal's internals, the Agent Builder authoring path (see `agent-builder-explained.md`) or local setup (see `Tin-set-up.md`), except where they touch the runner.
> **As of** - `main` at commit `4fc7747` (2026-11-25), working tree clean apart from an untracked `docs/AgentBuilder/mvp/spikes/` folder. I read the worker code and the Api's run forwarder. I did not start the stack, run any workflow or run the tests, so behavior below comes from reading the source.
> **Read** - Level 1 is for a product owner: what it is for, where it stands, what it costs. Level 2 is for a developer: how it works and how to change it.

---

## Level 1 - for a product owner

Picture a **long checklist kept in a fireproof binder**. Someone starts working through it: look up the employees, check each one against a rule, ask a manager to approve, then send the reminders. If the lights go out halfway, nothing is lost. When the power returns, the worker opens the binder and carries on at the line where it stopped, without repeating the earlier lines.

**What it does.** The WorkflowRunner is the part of Agent Builder that actually **runs** a saved agent, after the chat assistant has created it. A run reads employee data, tests each person against the agent's rules, optionally waits for a human to approve, then performs the agent's actions (such as creating a task for a manager). A **dry run** does all of that but sends nothing. It saves a record of every run, so the Agent Hub page can show what happened.

**What is done and what is not.**
- Done, for the earlier **Prototype** agent format: the whole run path above, including the approval wait and dry runs. It is a real, generic runner and does not need new code per agent.
- Not done: running agents that the newer **AgentScript** mode creates. The newer mode builds agents in a different format, and I found no code that sends them to this runner. The team's own design docs call that a later build.
- Not confirmed: deployment. The team's docs say only the local setup has been run, and a ticket to deploy the runner to the shared test environment (AL-644) is still To Do.

**What it costs and what it risks.** It needs a Temporal server (Docker locally), the Agent API running alongside it, and the shared test environment (**Tin**) for any real data. It is built on a company library that pins an older Temporal SDK (1.7.0, from 2025), so newer Temporal features are unavailable.

**What happens next.** Deploying it to Tin and connecting AgentScript agents to a runner are the open milestones. A new engineer needs no new access, only a working local stack.

---

## Level 2 - for a developer

### Questions this answers

| Question | Section |
|---|---|
| What does this process do, and what calls it? | [One-paragraph version](#one-paragraph-version) |
| Which processes and servers are involved? | [Component diagram](#component-diagram) |
| What happens when I click "Run now"? | [Control flow](#control-flow) |
| What states does a run go through, and what if something fails? | [Control flow](#control-flow) |
| Where does Tin come in? | [Component diagram](#component-diagram) and [Key types](#key-types) |
| Why does every step call back into the Api? Why no HTTP retries? | [Design decisions](#design-decisions) |
| How is this related to AgentScript and Tin-set-up? | [How it connects to AgentScript](#how-it-connects-to-agentscript) |
| What is installed, and what is missing on purpose? | [Dependencies](#dependencies) |
| How do I run it and add a workflow? | [How to run it, test it, and extend it](#how-to-run-it-test-it-and-extend-it) |

### One-paragraph version

A **Temporal worker** is a long-running .NET process that polls a Temporal server for work, so it needs no inbound connection to do its job. The WorkflowRunner registers one generic workflow, `AgentRunWorkflow`, which **interprets** an agent definition that is passed in as its input. Every call to the outside world, such as reading employees or creating a task, is a Temporal **activity**. Activities do not talk to Tin themselves. They POST to the Agent API's activity proxy, which calls the Tin gateway. The worker also has a small HTTP surface (`POST /runs`) that the Api uses to start runs. It is built on the company's **IH Common** worker library.

### Component diagram

Boxes are processes or services, and arrows mean "calls". Dashed arrows are polling or external systems. The numbers in the boxes are the local ports.

```mermaid
flowchart TD
  Page["Agent Hub page"] -->|"Run now"| Api["Agent API :55274"]
  Api -->|"POST /runs"| Worker["WorkflowRunner :55276"]
  Worker -->|"start workflow"| Temporal[("Temporal server :7233")]
  Temporal -.->|"worker polls task queue"| Worker
  Worker -->|"each activity: POST invoke"| Proxy["Api: PrototypeActivityProxy"]
  Proxy --> Gateway[("Tin gateway")]
  Worker -->|"record_run"| Api
  Temporal --- Pg[("Temporal Postgres")]
  UI["Temporal UI :8233"] -.-> Temporal
```

### Control flow

Boxes in the sequence diagram are processes, and arrows are calls in order. The notes mark failure cases.

```mermaid
sequenceDiagram
  participant P as Page
  participant A as Agent API
  participant W as WorkflowRunner
  participant T as Temporal
  participant G as Tin gateway
  P->>A: Run now
  A->>A: mint runId, pre-run checks, save run as running
  A->>W: POST /runs (definition, runId)
  Note over A,W: Worker unreachable: run saved as failed, executor_unreachable, 503
  W->>T: StartWorkflow(AgentRunWorkflow), id = runId
  W-->>A: 202 accepted
  T->>W: workflow task
  W->>A: activity: load_activities, then each read via invoke
  A->>G: call Tin
  G-->>A: data
  A-->>W: ActivityResult
  Note over W: Optional wait for decide_writes signal, with a durable timer
  W->>A: write activities (skipped on a dry run)
  W->>A: record_run (final record)
  Note over W,A: record_run failing is logged, run outcome unchanged
```

**Run phases.** Boxes in the state diagram are the phases the workflow's progress query reports, and arrows are what moves a run on.

```mermaid
stateDiagram-v2
  [*] --> ReadingPopulation
  ReadingPopulation --> EvaluatingRules: employees read
  EvaluatingRules --> AwaitingApproval: writes need approval
  EvaluatingRules --> Acting: no approval needed
  AwaitingApproval --> Acting: approved
  Acting --> Done
  Done --> [*]
```

**One example, end to end.** The page's "Run now" reaches the Api, which makes the run id, runs `RunPreChecks`, saves the run as `running` and posts to the worker through `TemporalRunForwarder.StartAsync`. The worker's `WorkerEndpoints.StartAgentRunAsync` validates the input and starts `AgentRunWorkflow` with the run id as the workflow id (duplicates are rejected, so one id is one run). `AgentRunWorkflow.RunAsync` binds inputs, calls the `load_activities` activity once, reads the population page by page with `PopulationStep`, evaluates rules per employee with `RuleStep`, optionally waits for approval, then performs actions with `ActionStep`. The last step, `record_run`, saves the finished `AgentRun` in the Api.

**Failure paths.**
- **Worker down:** the Api saves the run as `failed` with `executor_unreachable` and answers 503. There is no fallback that runs the agent inside the Api.
- **Bad input or an unknown activity:** a non-retryable failure, because retrying would fail the same way.
- **A field no activity declares:** the run fails with `field_not_in_manifest` before any read.
- **Too much history:** the run ends `partial` and no writes are sent, because findings from cut-short reads are incomplete.
- **`record_run` fails:** the workflow only logs it. The run's result stays in Temporal, and the Api keeps showing the run as running.
- **Approval times out:** a durable timer expires and writes are refused.

### Key types

| Type | File | Responsible for |
|---|---|---|
| `Program` | `Temporal/WorkflowRunner/Program.cs` | Registers every `[Workflow]` and `[Activity]` in the assembly through IH Common's `AddTemporalWorker`, then starts the HTTP host |
| `WorkerEndpoints` | `.../Hosting/WorkerEndpoints.cs` | The worker's HTTP surface: `/health`, `/hello`, and `/runs` which starts `AgentRunWorkflow` |
| `AgentRunWorkflow` | `.../Workflows/AgentBuilderPrototype/AgentRunWorkflow.cs` | The generic interpreter. Orchestrates the steps, serves the `progress` query and the `decide_writes` signal |
| `PopulationStep`, `RuleStep`, `ActionStep` | `.../AgentBuilderPrototype/Steps/` | The three phases of a run, sharing one `RunContext` |
| `AgentRunActivities` | `.../AgentBuilderPrototype/AgentRunActivities.cs` | The activities: `load_activities`, `local_time`, `record_run`, plus one **dynamic activity** that forwards any other name to the Api |
| `HttpActivityInvoker` | `.../AgentBuilderPrototype/HttpActivityInvoker.cs` | Calls the Api's activity proxy and maps its HTTP answers onto Temporal retry behavior |
| `TemporalRunForwarder` | `Api/AiLabsBetsApi/Features/AgentBuilder/Prototype/Services/TemporalRunForwarder.cs` | The Api half of a run: mints the id, pre-checks, saves `running`, posts to the worker |
| `docker-compose.yml` | `Temporal/docker-compose.yml` | The local Temporal server, its UI and its Postgres, bound to loopback only |

### Design decisions

**1. One generic workflow that interprets a definition, not one workflow per agent.**
- *Decision:* the definition is the workflow's input, so it is recorded in Temporal's history and every replay walks the same definition.
- *Rejected:* generating workflow code for each agent. That would need a build and deploy per agent.
- *Cost:* the interpreter is larger, and any change to the workflow's own code must be made replay-safe, for example behind `Workflow.Patched("record-run")` so runs started before a change still replay.

**2. Activities call back into the Api over HTTP through one dynamic activity.**
- *Decision:* any activity name that no named activity claims goes to `AgentRunActivities.InvokeAsync`, which forwards it to the Api's proxy under that manifest id.
- *Rejected:* a named .NET activity per catalog row. The code comment says the point of the dynamic one is that a new catalog row needs no worker code, while history still shows the real name.
- *Cost:* an extra hop, and the Api must be running for any activity to work.

**3. Temporal owns retries. The HTTP client has none.**
- *Decision:* `HttpActivityInvoker` maps answers onto Temporal behavior. A 200 is a recorded outcome, 400 or 404 is non-retryable, and anything else is retried. Only "not processed" codes (`rate_limited`, `service_unavailable`) retry a write, plus `todos_unreachable`, because Tin de-dupes it by `operationId`.
- *Rejected:* retrying in both layers, which multiplies attempts, or retrying any write that timed out.
- *Cost:* every new write must be classified. A timeout where Tin may have done the work is deliberately not retried.

### Dependencies

| Library | Version | Used for |
|---|---|---|
| `Paylocity.IntegrationHub.Common` | 1.0.114 | Worker hosting, registration, versioning, payload codec |
| `Temporalio` .NET SDK | 1.7.0 (transitive, pinned by IH Common) | Workflows and activities. The newest SDK is far ahead, so check that an API exists in 1.7.0 before using it |
| Temporal server and UI | 1.31.0 and 2.49.1 | Local server in Docker, matching the IH clusters |
| Postgres | 16 | The Temporal server's own database |

**Notable absences:** no fallback that runs agents inside the Api, no local activities (the guide says they are wrong for tool calls and had a codec bug), no direct Tin calls from the worker, and no authentication on the local Temporal port, so it is bound to `127.0.0.1` only. Several newer features are unavailable on 1.7.0, such as plugins and standalone activities.

### How it connects to AgentScript

In `Tin-set-up.md` you start the Agent API in **AgentScript** mode, and the only container you need is the Agent Builder Postgres. That is because AgentScript authoring (draft, compile, save) does not use Temporal. The `TemporalRunForwarder` is registered in the Prototype module, and I found it registered nowhere else. So today the WorkflowRunner runs Prototype agents, while AgentScript agents compile to the 1.0 document format, whose Temporal runtime the team's design docs describe as a later build. If you start the TUI's "Start Agent API/MCP + WorkflowRunner + Temporal" option, you start the Prototype path, which is why it does not suit the AgentScript agent.

### How to run it, test it, and extend it

- **Run it.** `docker compose -f Temporal/docker-compose.yml up -d --wait`, then `dotnet run --project Temporal/WorkflowRunner --launch-profile WorkflowRunner`, then `curl -X POST http://localhost:55276/hello -H "Content-Type: application/json" -d '{"name":"Scott"}'`. The Temporal UI is at http://localhost:8233 and the namespace is `ailabsbets-local`.
- **Test it.** Replay tests use recorded histories (the README names `agent-run-replay-record-run.json`). I did not run them.
- **Extend it.** To add a workflow, add a class marked `[Workflow]` under `Temporal/WorkflowRunner/Workflows/<Name>/`, modeled on `HelloWorld`. `Program.cs` registers every workflow and activity in the assembly, so nothing else needs wiring. Before using a Temporal API you have not seen in the repo, check it exists in 1.7.0 using the grep recipe in `docs/WorkflowRunner/temporal-guide.md`.

### Glossary

- **Temporal** - a server that records every step of a long job so it can resume after a crash.
- **Workflow** - the plan: code that decides the order of steps. It must replay the same way every time.
- **Activity** - one step that touches the outside world, such as an HTTP call. Temporal retries it.
- **Dynamic activity** - one activity handler that accepts any activity name not claimed by a named one.
- **Worker** - the process that polls Temporal and runs workflow and activity code.
- **Task queue** - the named line the worker polls for work.
- **Namespace** - a named partition of the Temporal server. Locally it is `ailabsbets-local`.
- **History** - Temporal's record of everything a workflow has done, used to resume and replay.
- **Replay** - re-running workflow code against its history to rebuild state. It must produce the same decisions.
- **Signal** - a message sent to a running workflow, here `decide_writes`.
- **Query** - a read-only question to a running workflow, here `progress`.
- **Durable timer** - a timer the server holds, so it survives the worker going away.
- **Dry run** - a run that records every action as simulated and sends none.
- **Prototype** - Agent Builder's earlier agent format, which this runner executes.
- **IH Common** - the company library the worker is built on.
- **Tin** - the shared QA environment that the activity proxy calls through the Tin gateway.
