# Agent Builder: key concepts

Written for: a new dev who wants a general understanding of Agent Builder. It covers the words **activity**, **step** and **action**, the three formats an agent can be written in (Prototype, AgentDefinition 1.0 and AgentScript), and how a saved agent runs on Temporal.

## The idea in one sentence

An **agent** is a to-do list that a computer follows. Each line on the list is a **step**. Some steps use a ready-made tool called an **activity**.

## A real-life example: making coffee

| Word | Coffee example | In our system |
|---|---|---|
| **Activity** | The coffee machine, the kettle, the fridge. These are tools that already exist, and you didn't build them. | "Get employees", "Get training assignments", "Create a todo". The company already built these, and there are 365. |
| **Step** | One line of your instructions: "boil water", "if there's no milk, skip it", "repeat for each guest". | One line in the agent. It can use a tool, make a decision (`if`), repeat (`for`) or finish (`return`). |
| **Action** | Pressing the button that changes something, like actually pouring the coffee. | Not an official word in our code. People use it for a step that **changes something**, such as creating a todo. Steps that only look at data are "reads". |

- **Activity** is a tool.
- **Step** is an instruction.
- A step can use an activity.
- An **action** is a step that changes something.

## Our example: "remind managers about overdue training"

The agent's list looks like this:

1. **Step 1:** Get the list of managers. *(uses the activity "find people")*
2. **Step 2:** For each manager, do steps 3 to 5.
3. **Step 3:** Get their team's training. *(uses the activity "get training assignments")*
4. **Step 4:** If someone is overdue, go to step 5. Otherwise skip it.
5. **Step 5:** Create a reminder todo. *(uses the activity "create todo", which is the action)*
6. **Step 6:** Finish and report how many reminders were created.

That is 6 steps and 3 activities. Only one of them, "create todo", changes anything.

## Can a step use more than one activity?

No. A step that calls an activity uses exactly one. In the JSON format, a `call` step holds a single `activity` (for example `learning.getTrainingAssignments@1`).

To use several activities, you write several steps:

| Goal | How |
|---|---|
| One after another | Put them in a list of steps, such as `do: [stepA, stepB]`. |
| At the same time | Use a `fork` step, which holds 2 to 10 steps that run together. Each of those steps still calls one activity. |
| Repeated | Use a `for` step with a `call` inside it. The same activity runs once per item, but it's still one activity per step. |

A step like `if`, `for`, `fork` or `try` doesn't call an activity itself. It contains other steps, and those inner steps do the calling.

In the C# (AgentScript) style, each `await Domain.Activity(...)` line becomes its own `call` step. A line like `var (a, b) = await Fork(...)` becomes one `fork` step with two inner `call` steps.

This comes from the authoring guides, where the `Call` shape is `{ call: { activity: '...', with: {...} } }`. I haven't checked how the compiler enforces it.

## Where this is in the code

All paths are under `ai-labs-bets/Api/AiLabsBetsApi/Features/`.

- **Activities** are listed in a file called `mcp-registry.json`. That file is why you saw "365 activities" in the setup. The code that reads it is in `AgentBuilder/AgentDefinition/Catalog/`.
- **Steps** are the agent you write. It's written in C#, in a mode called **AgentScript**, and the server turns each line into steps. That code is in `AgentBuilder/AgentScript/`.
- **Running an activity for real** is handled by `AgentBuilder/Prototype/Services/Activities/`. It sends the request to the Tin gateway.
- **Saved agents** go into your local Postgres database.

## The three formats an agent can be written in

Think of them as three ways to describe the same job to the system. Each is a different way to write the agent down.

| | **Prototype (0.1)** | **AgentDefinition (1.0)** | **AgentScript** |
|---|---|---|---|
| **Picture** | A fill-in-the-blank form | A custom checklist in a strict format (JSON) | You write in a programming language (C#), and a compiler turns it into the checklist |
| **Who writes it** | The AI assistant, filling in fixed boxes | The AI assistant, writing JSON | The AI assistant, writing a C# script |
| **Setting** | `Prototype` (the default) | `AgentDefinition` | `AgentScript` |

**1. Prototype (0.1)** is the first, simplest version. Every agent has the same fixed shape: a **population** (which employees), **rules** (conditions on their data), and **actions** (what to do for each match, such as creating a task). It's quick to learn, but rigid. If your idea doesn't fit "pick people, test a rule, act", it doesn't fit.

**2. AgentDefinition (1.0)** is a more flexible format. An agent is a free-form list of steps, such as "call this activity", "set this value", "repeat for each item" or "run these in parallel". It comes with a validator, test scenarios and an interpreter. It's more powerful than Prototype, but hand-writing JSON is awkward, and the model can make syntax mistakes.

**3. AgentScript** is the same 1.0 checklist with a friendlier way to write it. You write a short C# script. A compiler checks it, gives errors with line numbers, and turns it into the 1.0 document. So it isn't a separate runtime. It's another front door to 1.0.

> ### ==**AgentScript and 1.0 share the same back end. Prototype has its own.**==

### How they fit together

- Only one is active at a time, chosen by the setting `AgentBuilder:Implementation`. They would clash on tool names and URLs.
- All three save to Postgres, kept apart by a column that records which implementation made each agent.
- The Temporal WorkflowRunner currently runs only **Prototype** agents. The TUI's "Start Agent API/MCP + WorkflowRunner + Temporal" option uses that path.
- `Tin-set-up.md` starts the Agent API in **AgentScript** mode, which is what the front-end needs. In that mode you can author, check and save agents, but I found no runner for them yet.
- There are three because the team built them in order: Prototype first, then 1.0, then AgentScript on top of 1.0. The AgentScript docs say the live comparison of AgentScript and JSON hasn't been run yet, so no winner has been chosen.

I haven't confirmed how 1.0's JSON runs end to end. That part comes from the team's docs, not from running it.

## How a saved agent runs: the Temporal WorkflowRunner (HLD view)

Written for: a new-grad developer, in plain terms and in high-level design (HLD) style. This is based on reading the code at `main`, commit `4fc7747`. I did not run it.

### The problem (requirements)

- **Functional:** run a saved agent: read employees, test rules, optionally wait for approval, then act.
- **Non-functional:** a run can take minutes and call many outside systems, so it must survive crashes, avoid double-sending, and leave a record.

A normal web request can't do this. If the server restarts mid-run, the work is lost or repeated.

### The solution in one idea

Use **Temporal**, a durable workflow engine. It remembers every step, so after a crash it resumes where it stopped.

### Components

```
Page ──▶ Agent API ──▶ WorkflowRunner (worker) ──▶ Temporal server
              ▲              │   ▲                       │
              │              │   └── polls for work ◀────┘
              └── activity proxy ◀──┘ (every step calls back)
                      │
                      ▼
                  Tin gateway (real data)
```

| Component | Job |
|---|---|
| **Agent API** | Front door: checks who you are, mints a run id, starts the run, saves the final record |
| **WorkflowRunner** | The worker: runs the workflow code and its steps |
| **Temporal server** | The brain: stores history, schedules work, holds timers |
| **Temporal Postgres** | Temporal's own database for that history |
| **Activity proxy (in the Api)** | The only path to real data. It calls the Tin gateway |

### Data flow (one run)

1. "Run now" reaches the Api. It creates a **runId**, checks permissions, and saves the run as `running`.
2. The Api posts the agent definition to the worker's `POST /runs`.
3. The worker asks Temporal to start the workflow, using the runId as the workflow id, and answers 202 right away.
4. Temporal hands work to the worker through a task queue.
5. The workflow goes through phases: **read employees, evaluate rules, wait for approval (optional), act**.
6. Each outside call is an **activity**. It goes worker, Api proxy, Tin gateway, and back.
7. The last step, `record_run`, saves the finished record in the Api so the page can show it.

### Core concepts (the minimum vocabulary)

- **Workflow:** the plan. Its code must replay the same way every time, so it can't use the clock or randomness directly.
- **Activity:** one step that touches the outside world. Temporal retries it. (This is a different use of the word from the Agent Builder "activity" above, though the two are connected: each catalog activity runs as a Temporal activity.)
- **History:** the log of everything done. Replaying it rebuilds the state after a crash.
- **Signal / query:** send a message to a running workflow (`decide_writes`) or read its state (`progress`).
- **Durable timer:** a timer the server holds, so the approval timeout survives a worker crash.

### Three design decisions, as trade-offs

| Decision | Why | Cost |
|---|---|---|
| **One generic workflow that interprets a definition** (not code per agent) | No build or deploy for each agent. The definition is recorded in history, so replays use the same one | A bigger interpreter. Any change to the workflow code must stay replay-safe |
| **Every step calls back into the Api through one dynamic activity** | A new catalog entry needs no worker code, and history still shows its real name | An extra network hop, and the Api must be running |
| **Temporal owns retries. The HTTP client has none** | Two retry layers would multiply attempts | Every new write needs a clear rule for when a retry is safe |

### Failure handling

| Failure | What happens |
|---|---|
| Worker is down | The run is saved as `failed` (`executor_unreachable`), and the Api returns 503. No fallback runs inside the Api |
| Bad input | Non-retryable, because it would fail the same way again |
| Tin returns "rate limited" | The step is retried safely |
| A write times out, and Tin may have done it | Retried only when Tin de-dupes by `operationId`, to avoid a double write |
| `record_run` fails | Logged only. The run's result stays in Temporal |
| Too much history | The run ends `partial` and sends no writes |
| Nobody approves in time | The timer fires and writes are refused |

### Scaling and limits

- **Stateless workers:** workers hold no state, because Temporal holds it. You can run more copies, and any copy can continue any run.
- **Idempotency:** one runId is one run, because reused ids are rejected.
- **Local security:** Temporal's local port has no authentication, so it's bound to loopback (`127.0.0.1`) only.
- **Old SDK:** the pinned Temporal SDK is old (1.7.0), so some newer features can't be used.
- **Scaling is untested:** I haven't read or tested how many runs it can handle. The scaling points above come from the design, not from measurements.

### Where it connects to the rest

- **AgentScript:** the runner executes only Prototype-format agents today. AgentScript agents have no runner yet, as far as I found.
- **Tin:** Tin is reached only through the Api's proxy, never straight from the worker.
- **A one-page picture** of this flow is in `temporal-runner-one-page.md`.

## Why this matters for the setup

When the agent builder showed only 3 activities, it had only 3 tools to choose from. Loading `mcp-registry.json` gave it all 365 (see problem 2 in Tin-set-up.md).
