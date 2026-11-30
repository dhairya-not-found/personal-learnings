# Agent Builder, AgentScript and the Agent API, explained two ways

**Confluence page:** [Agent Builder Architecture Guide: Agent API, AgentScript and the Temporal Runner](https://paylocity.atlassian.net/wiki/spaces/AL/pages/edit-v2/4258529598?draftShareId=18c1edb1-aff2-4836-a21f-248a235ca7fa)

> **Scope** - the `ai-labs-bets` backend only: the **Agent API** (the chat server), **Agent Builder** (the feature that lets a chat assistant create agents) and **AgentScript** (one of three ways Agent Builder writes an agent). It does not cover the front-end (`webplatform.ui`, branch `poc/ai-labs-bets-ui`), the Temporal WorkflowRunner, or the MCP tool catalog beyond how it is loaded.
> **As of** - `main` at commit `4fc7747` (2026-11-25), working tree clean apart from an untracked `docs/AgentBuilder/mvp/spikes/` folder. I read the code and its docs. I ran no tests and made no model calls, so every claim about behavior comes from reading the source, not from running it.
> **Read** - Level 1 is for a product owner: what it is for, where it stands, what it costs. Level 2 is for a developer: how it works and how to change it.

---

## Level 1 - for a product owner

Picture a **recipe card**. An HR admin tells a chat assistant, "every Monday, find managers who haven't logged a one-on-one." The assistant writes that request down as a short, strict recipe, checks it for mistakes the way a spell-checker would, and saves it as a draft. Nobody has to write the recipe by hand, and the recipe can be read, tested and approved before anything real happens.

**What it does.** Three pieces work together:
- The **Agent API** is the chat server. It takes the admin's message, sends it to an AI model on Amazon's Bedrock service, and streams the answer back to the page.
- **Agent Builder** gives that chat assistant extra tools for creating, editing, testing and saving agents. It also serves the Agent Builder web page (list of agents, versions, checkpoints).
- **AgentScript** is the way the assistant writes the recipe: as a small C# program, checked against the real list of Paylocity actions it is allowed to call. Builder has two older ways of writing the same recipe (a plain prototype and a JSON format). Only one is switched on at a time, and the AI Labs team chose AgentScript for the Agent Builder agent.

**What is done and what is not.**
- Done, per the repo's own docs: the AgentScript compiler, the checking and saving of drafts, the chat tools, and the web page's server side. The docs date the build to 2026-10-27.
- Not done, per those docs: the **live comparison** of AgentScript against the JSON format (it was still to run), and the **durable runtime** that would run saved agents on a schedule. I found no evidence in the code that either exists yet.
- Honest limit: I did not run any of it, so "done" means "the code is there and documented", not "verified working".

**What it costs and risks.**
- Every chat turn is a billed Bedrock call on the AI-Labs-dev AWS account. A local daily cap (default $50) stops the server from spending past it.
- It needs a shared QA environment (**Tin**) for its login token and for any real-data tool call, plus a local Postgres database to store drafts.
- It depends on AWS sign-in staying valid, and on the team handing over the gateway key and test-user settings.

**What happens next.** The two missing pieces above are the next milestones: the live AgentScript-versus-JSON test, and running saved agents durably. Both depend on the team, not on new access.

---

## Level 2 - for a developer

### Questions this answers

| Question | Section |
|---|---|
| What is the difference between the Agent API and Agent Builder? | [One-paragraph version](#one-paragraph-version) |
| Which parts call which? | [Component diagram](#component-diagram) |
| What happens when I ask the assistant to build an agent? | [Control flow](#control-flow) |
| Why did the page return 401 caller_unknown? | [Control flow](#control-flow) and [Design decisions](#design-decisions) |
| Which file do I open for X? | [Key types](#key-types) |
| Why is AgentScript compiled to a JSON document instead of run as C#? | [Design decisions](#design-decisions) |
| Why can't I run Prototype and AgentScript together? | [Design decisions](#design-decisions) |
| What does it depend on, and what is deliberately missing? | [Dependencies](#dependencies) |
| How do I run it, test it, add a tool? | [How to run it, test it, and extend it](#how-to-run-it-test-it-and-extend-it) |

### One-paragraph version

The **Agent API** is an ASP.NET minimal-API server that streams chat turns to the browser over server-sent events, using the AG-UI event format, with Amazon Bedrock as the model. Its chat assistant can be given extra tools through the `IAgentToolSource` interface. **Agent Builder** is a vertical that plugs authoring tools into that interface and also maps a small REST surface under `/workflow/v1` for the web page. `AgentBuilder:Implementation` picks one of three Builder implementations at startup: `Prototype` (the default), `AgentDefinition` (JSON) or `AgentScript`. In AgentScript mode the model submits a C# script through a draft tool, the **compiler** checks it with Roslyn and lowers it to an **Agent Definition 1.0 document**, and everything after that (validation, scenarios, interpreter, storage) is 1.0's code.

### Component diagram

Boxes are code components, and arrows mean "calls" or "registers into". Dashed arrows are external systems.

```mermaid
flowchart TD
  Browser["Browser: Agent Builder page"] -->|"chat turn, SSE"| AgentApi["AgentApiModule: interactions route"]
  Browser -->|"REST /workflow/v1"| Ui["UiModule: Agent Builder REST"]
  AgentApi --> Runner["BedrockAgentRunner"]
  Runner --> Chat["IChatClient pipeline: tool loop, spend gate, caching"]
  Chat -.-> Bedrock[("Amazon Bedrock")]
  Runner --> Sources["IAgentToolSource list"]
  Sources --> BuilderSrc["AgentApiBuilderToolSource"]
  BuilderSrc --> Tools["Script tools: draft, edit, get, describe"]
  Tools --> Authoring["AgentAuthoringService"]
  Authoring --> Compiler["ScriptCompiler: Roslyn, stages 1 to 7"]
  Compiler --> Doc["Agent Definition 1.0 document"]
  Authoring --> Validate["1.0 validator and scenarios"]
  Authoring --> Store[("Postgres: agent store")]
  Ui --> Store
  Switch["AgentBuilderModule: picks implementation"] -.registers.-> BuilderSrc
  Switch -.registers.-> Ui
  Runner -.-> Tin[("Tin QA gateway: real data tools")]
```

### Control flow

Boxes in the sequence diagram are components, and arrows are calls in order. The note marks the failure case.

```mermaid
sequenceDiagram
  participant B as Browser
  participant A as AgentApiModule
  participant R as BedrockAgentRunner
  participant M as Bedrock model
  participant T as draft_agent_script tool
  participant C as ScriptCompiler
  participant S as Postgres store
  B->>A: POST interactions, user text
  A->>R: RunAsync(sessionId, text)
  R->>M: messages plus tool list (builder tools included)
  M-->>R: tool call: draft_agent_script(source)
  R->>T: InvokeAsync(arguments)
  T->>C: authoring.DraftAsync, then Compile(source, catalog)
  C-->>T: CompiledScript (document and diagnostics)
  T->>S: save draft, even with errors
  T-->>R: ok, or errors with line, hint and ready edits
  R->>M: tool result
  Note over M,T: On errors the model calls edit_agent_script and the loop repeats
  M-->>R: final text
  R-->>B: AG-UI events over SSE
```

**One example, end to end.** The admin types a request. `AgentApiModule` maps the route (both the `/dataScience/...` and the `/workflow/v1/...` path) and calls `BedrockAgentRunner.RunAsync`. The runner sends the history plus every tool from every `IAgentToolSource`. The model calls `draft_agent_script` with a whole script. `DraftAgentScriptTool.InvokeAsync` rejects an empty `source`, then calls `IAgentAuthoringService.DraftAsync`. That runs `ScriptCompiler.Compile`: size and time limits, stub generation for the activity catalog, up to two automatic repair passes (`MaxFixPasses = 2`), then the subset check, declaration reader, lowering to a 1.0 document, and the 1.0 loader. The result goes back to the model as diagnostics with line numbers and fixes.

**Failure paths.**
- **A bad script** is not an exception. The draft is saved anyway so it can be edited, and the reply lists each error. The compiler never throws for a script. An internal bug is reported as `AS9001`, a timeout as `AS3002`, and only a caller's cancellation escapes.
- **Unknown caller** is the 401 you hit. `HttpAgentBuilderCallerAccessor` reads the company and employee from the bearer token if one is present. With no token it uses `LocalCaller`, but only when the environment is Development. A Tin token that the local identity service cannot resolve yields no caller, and the stores fail closed with `caller_unknown`.
- **Spend cap** reached: `BedrockSpendGate` throws `SpendCapExceededException` before the Bedrock call is dispatched.
- **Expired AWS sign-in:** at startup `AddAgentApi` runs `aws sso login` if `AWS_PROFILE` is set and invalid. Otherwise the Bedrock call fails mid-turn and the session is torn down.

### Key types

| Type | File | Responsible for |
|---|---|---|
| `AgentBuilderModule` | `Features/AgentBuilder/AgentBuilderModule.cs` | Reads `AgentBuilder:Implementation` and registers and maps exactly one implementation |
| `AgentScriptModule` | `Features/AgentBuilder/AgentScript/AgentScriptModule.cs` | Wires the AgentScript implementation: shared 1.0 services, compiler, script front end, script tools |
| `ScriptCompiler` | `.../AgentScript/Compiler/ScriptCompiler.cs` | Runs the stages over one script and one catalog snapshot, with limits and repair passes |
| `ScriptWarmUpService` | `.../AgentScript/Composition/ScriptWarmUpService.cs` | Builds the catalog's stubs and compiles one tiny script at startup so the first draft is not slow |
| `DraftAgentScriptTool` | `.../AgentScript/Tools/DraftAgentScriptTool.cs` | The model's entry point: submit a whole script, get it compiled, checked and saved |
| `AgentApiModule` | `Features/AgentApi/AgentApiModule.cs` | Builds the chat pipeline and maps the chat routes |
| `BedrockAgentRunner` | `Features/AgentApi/Services/BedrockAgentRunner.cs` | The agent loop: system prompt, tools, AG-UI events, write-confirm and interrupt resume |
| `BedrockSpendGate` | `Features/AgentApi/Services/BedrockSpendGate.cs` | Local daily and monthly spend caps, reserve then reconcile |
| `AgentApiBuilderToolSource` | `.../AgentDefinition/ToolHosts/AgentApi/AgentApiBuilderToolSource.cs` | The seam that gives Builder tools to the Agent API assistant |
| `HttpAgentBuilderCallerAccessor` | `.../Persistence/Caller/HttpAgentBuilderCallerAccessor.cs` | Works out who the caller is, from token or `LocalCaller` |
| `UiModule` | `.../UI/UiModule.cs` | The REST surface the web page uses under `/workflow/v1` |

### Design decisions

**1. AgentScript is a front end to 1.0's runtime, not a second runtime.**
- *Decision:* a script is type-checked by Roslyn and lowered to an Agent Definition 1.0 document. Nothing the model writes is ever compiled to an assembly or run as C#.
- *Rejected:* the original plan, with AgentScript's own compiled form and a .NET-valued runtime. The repo parks it in `docs/AgentBuilder/AgentScript/deferred-own-compiled-form.md`.
- *Cost:* the language is a limited subset of C#, anything C# can do that 1.0 cannot is a compile error, and growing the language means extending 1.0's core, which both front ends then inherit.

**2. One Builder implementation at a time, picked by configuration at startup.**
- *Decision:* `AgentBuilder:Implementation` selects `Prototype`, `AgentDefinition` or `AgentScript`.
- *Rejected:* running them side by side. They would register the same tool names, the same `agent-edit` interrupt kind and the same REST prefix.
- *Cost:* switching needs a restart, and you cannot compare two implementations in one process. It also means a server started without the setting is in Prototype mode, which is why a TUI-started API did not suit the Agent Builder agent.

**3. Fail closed on identity, with a Development-only local caller.**
- *Decision:* storage requires a known company and employee. A request with no token gets the configured `LocalCaller` only in Development, and nothing elsewhere.
- *Rejected:* trusting whatever token arrives, or a default caller in every environment.
- *Cost:* locally, a browser that sends a Tin token (which the local identity service cannot map to a caller) gets `401 caller_unknown`. The fix is to make the dev proxy drop the token so `LocalCaller` applies.

### Dependencies

| Library | Version | Used for |
|---|---|---|
| `Microsoft.CodeAnalysis.CSharp` (Roslyn) | 5.0.0 | Parsing and type-checking AgentScript |
| `Microsoft.Agents.AI` | 1.19.0 | `ChatClientAgent`, the agent wrapper around the chat client |
| `Microsoft.Extensions.AI` | 10.9.0 | `IChatClient` and the middleware pipeline |
| `AWSSDK.BedrockRuntime` and `AWSSDK.Extensions.Bedrock.MEAI` | 4.0.101.4 and 4.0.101.8 | Calling Bedrock through `IChatClient` |
| `AWSSDK.SSO`, `SSOOIDC`, `SecurityToken` | 4.0.10x | Local AWS SSO sign-in |
| `Npgsql` | 9.0.4 | Postgres storage |

**Notable absences:** no scripting engine (`CSharpScript`) and no dynamic assembly loading. Executing author-written code was ruled out on purpose (decision 1). No separate AgentScript runtime either. I found no DI container library beyond the built-in ASP.NET one.

### How to run it, test it, and extend it

- **Run it.** Start Postgres, set the user-secrets, then start with `AgentBuilder__Implementation=AgentScript` and the registry path, as in the setup guide at `C:\Paylocity\personal-learnings\Tin-set-up.md`. The server is ready in about 20 seconds, and a `404` at the root means it is up.
- **Test it.** The unit tests live in `Api/AiLabsBetsApi.UnitTests`. I did not run them. The AgentScript docs also describe a scenario-based live test, `docs/AgentBuilder/AgentScript/authoring-runbook.md`.
- **Extend it.** The concrete next edit for a new authoring tool: copy the shape of `DraftAgentScriptTool` (a name, a description, an input schema and `InvokeAsync`), then register it where the other script tools are registered in `AgentScript/Tools/ScriptToolsModule.cs`. To change what scripts may call, look under `AgentScript/Compiler/Allowlist`.

### Glossary

- **Agent API** - the chat server that streams model answers to the browser.
- **Agent Builder** - the feature that lets the chat assistant create, edit, test and save agents.
- **AgentScript** - Builder's way of writing an agent as a subset of C#.
- **Agent Definition 1.0** - the JSON document format that an agent compiles to, and the runtime that runs it.
- **Front end (of the compiler)** - the part that reads an authoring format and produces the 1.0 document. There are two: JSON and AgentScript.
- **Activity** - one action an agent may call, such as listing employees. The set comes from the MCP registry file.
- **Stub** - a generated C# signature for an activity, so Roslyn can type-check calls to it.
- **Allowlist** - the set of .NET members a script may use. Everything else is a compile error.
- **Lowering** - turning the checked C# into the 1.0 document.
- **Draft** - a saved, not yet published version of an agent. A draft with errors is still saved.
- **AG-UI** - the event format the chat server streams to the page.
- **SSE** - server-sent events, a one-way stream from the server to the browser.
- **Spend gate** - the local limit on daily and monthly Bedrock spend.
- **LocalCaller** - the company and employee used for requests with no token, in Development only.
- **Tin** - the shared QA environment used for sign-in tokens and real-data tools.
- **Tool loop** - the cycle where the model asks for a tool, gets the result, and continues.
