# Why Tech Services can't just keep scripting, explained two ways

> **Scope**: Why the old Tech Services way of automating (a recorded-click script) doesn't cover what the agent builder is for. Based only on the Confluence page "Research Learnings | Conversation with Tech Ops and other Internal Stakeholders" (page 3810066485), mainly the Zach Z interview. There is no code in this explanation; nothing was run.
> **As of**: 2026-12-10, page version v:19.
> **Gap**: The page has no interview with the current Tech Services group. Zach's team grew out of Tech Services, so he describes its history, not its present. Anything marked *inference* is mine, not the page's.
> **Read**: Level 1 for a product owner. Level 2 for a developer building the agent builder.

## Level 1: for a product owner

Picture a **photocopier operator**. Years ago, a few people noticed they spent all day re-typing the same form into a system. So they recorded their clicks and replayed them. A **script** is exactly that: a recording of clicks that repeats one job perfectly.

**What it did.** A few SQL developers in Tech Services built a click-replay script (using a tool called **Selenium**, which drives a web browser like a robot). It did chores such as updating 500 pay rates, adding list values, and setting up general ledger. It later grew into Zach's Process Automation team, which still does this "robot clicks the screen" work.

**Why it isn't enough now.** A replay only works when the job is the *same every time*. The page says the opposite is true today:

- Zach says 99% of his team's work is "Ops needs to do something faster," and each request is different. His example: a client wanted staff in daycare, cafeteria and other groups paid under separate IDs. That took a custom database query plus an API call, not a replay.
- The product is customized for each client, mostly through settings rather than code. The help articles only cover the "happy path." How the settings combine is mostly in people's heads (the page calls it **tribal knowledge**: know-how that nobody wrote down).
- People can't find old fixes. Past solutions sit inside individual Salesforce projects, and one person said a search takes one to two hours.
- Some people simply can't code a script. They are building small Copilot helpers on their own time.

**What's done versus not.** This is research, not a product. We know the pain. We have no interview with today's Tech Services group.

**Cost and risk.** The agent has to handle varied, undocumented cases, so it needs the tribal knowledge captured first. Zach also warned that customer-facing self-service may see low adoption, especially for small clients.

**Next.** Talk to the current Tech Services team directly. The page suggests Zach (he offered to help), Andrew Wall and Brian Bowler.

## Level 2: for a developer

| Question | Section |
|---|---|
| What was the old approach, technically? | [The short version](#the-short-version) |
| Why doesn't that approach extend? | [Why the old way breaks](#why-the-old-way-breaks) |
| What should the agent builder assume? | [What this means for the build](#what-this-means-for-the-build) |
| What are the terms? | [Glossary](#glossary) |

### The short version

The old approach was **RPA** (robotic process automation: software that operates the UI like a person). A Selenium script pulled data from Salesforce, logged into the service bureau, and made mass changes. It works for a fixed, known task. The agent builder targets a stream of different tasks over a heavily configured product, where the missing piece is knowledge, not clicking.

### Why the old way breaks

1. **One script per task.** Each new request means a developer writes a new script. The page shows a custom paycheck-ID request that needed a SQL query and an API call. UI replay couldn't have produced that.
2. **Variation lives in config.** Zach: most customization is config, not code, and the combinations (for example benefits enhanced versus enterprise) are not documented anywhere. A script encodes only what its author already knew.
3. **No retrieval layer.** Fixes are buried in Salesforce project notes. Nobody can search across them.
4. **UI is the wrong interface for the new ask.** Zach said Ops would eagerly accept an **MCP** (Model Context Protocol: a standard way to give an AI agent tools) into the product that lets them update things from Salesforce faster. Boomy, his team's platform, is one-directional, and Escher is the source of truth.
5. *Inference, not on the page:* UI scripts are brittle when the screen changes, and they need a developer for each task.

### What this means for the build

- The agent needs **tools** (API/MCP access to the product), not recorded clicks.
- It needs the **knowledge** (past fixes, config permutations) captured somewhere it can search. Zach's caution: even a strong model with database access struggles to repeat results because of the customization.
- Gate risky changes behind approval. Zach suggested client admin requests approved by Tech Ops.
- Several interviewees prefer agents inside Copilot, with tradeoffs the page doesn't detail.

### Glossary

- **Script / RPA**: a recorded set of clicks replayed by software.
- **Selenium**: a tool that controls a web browser automatically.
- **Tribal knowledge**: know-how held by people, not written down.
- **MCP**: a standard way to give an AI agent access to a system's actions.
- **Boomy / Escher**: Zach's team's platform (one-way, updates Salesforce) and the source-of-truth system. The page flags Boomy's spelling as uncertain.
