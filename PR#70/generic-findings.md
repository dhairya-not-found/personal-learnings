# Briefing: PR #70 and your part, for your meeting with Jill

## What the PR is

PR #70 is documentation only, with no code. It was written by `rlevy-paylocity` and is still open. It's the working plan for the **Agent Builder MVP**.

**The product in one line:** Tech Services staff describe an "agent" in plain English. AI drafts it, the system checks and tests it, and then it runs automatically on Temporal with no AI involved at run time. An agent reads Paylocity data, checks it against rules, and then notifies people or creates Home tasks.

**The deadline:** by **March 31, 2027**, Tech Services must be able to build and publish agents. Customers don't use them by then.

**Which agents come first:** the executive deck lists 7 customer use cases (P1-1 to P1-7). Before the team commits to building any of them, each one gets a **spike**. A spike is a one-week investigation, not a build, that ends with a verdict:

- **Go**: we can build it as described.
- **Go reduced**: we can build a smaller version, and the write-up says what's cut.
- **Not for March**: the data or access isn't there, so it moves to the roadmap.

## Who does what

- **Jill** leads the spikes and reviews your work.
- **You (Dhairya)** and **Manasi**, the two associate engineers, each run spikes.
- **Scott and Isaac** keep building the core runner, which is the biggest schedule risk. Isaac can do short reviews if you have questions about the registry, MCP or Tin.
- **Antonio** (EM) lines up the customers, experts and test companies you'll need.

## Your part: 3 spikes, one after another

| Week | Spike | Jira | Question you're answering |
|---|---|---|---|
| **Nov 23 (this week, prep)** | — | — | Read the tool registry and the spike template |
| **Nov 30** | **P1-7 Performance coach** | [AL-645](https://paylocity.atlassian.net/browse/AL-645) | Can an agent find employees with performance concerns and assign tasks to their managers? |
| **Dec 7** | **P1-2 Apprentice compliance** | [AL-581](https://paylocity.atlassian.net/browse/AL-581) | Where does apprentice data live in Paylocity (program, trade, step, wage progression)? |
| **Dec 14** | **P1-5 Bonus entitlement** | [AL-584](https://paylocity.atlassian.net/browse/AL-584) | Does the data needed to calculate bonuses exist in Paylocity at all? |

Verdicts for all seven spikes are due **Dec 18**.

### What you'll actually do in each spike

**P1-7 Performance coach (first, and the most concrete):**

- Pull journals and training data for a **test company**.
- Draft a clear, rule-based definition of a "performance concern", such as negative journal entries, overdue training, or a PIP.
- Check whether PIP status is real data or still a placeholder (a stub).
- Decide whether the summary needs AI at run time or whether a simple structured digest is enough. This matters because runs aren't supposed to call a model.

**P1-2 Apprentice:**

- On a test company, list the custom fields, skills and lookups.
- Search the registry for "program", "trade" and "step".
- Work out what a "project" means here (a cost center, a job, or something else) so project ratios can be counted.

**P1-5 Bonus:**

- Build a **"needed versus available" table**: each fact the bonus calculation needs (profitability, utilization, milestones, outcomes) against whether Time, Performance or Payroll has it.
- The plan already expects most of this data to sit outside Paylocity, so "Not for March" or "the data comes in as an input" are acceptable answers.

### What every spike must produce

You write it in `docs/AgentBuilder/mvp/spikes/P1-n.md` using the template in `spikes.md`:

1. A verdict (Go, Go reduced, or Not for March)
2. A **data map**: each fact needed, where it lives, and whether the read worked in Tin
3. A draft of the rules
4. The sample or test company you used
5. Platform needs
6. A size (S, M or L) and the top risk

### Ground rules

- **One week maximum** per spike. If you hit the limit, stop and report where you are.
- **Test companies only.** No customer data, no production access, no writes.
- Don't copy sensitive data (SSN, bank details, salary) into your notes.
- A missing permission or API is a **finding, not a blocker**. Write it down, name an owner, and keep going.
- Use `conform` and curated registry tools first. If you have to fall back to raw REST, note it.
- **Ask experts early**, on day one rather than day five.

### After the spikes

The Gantt chart has you and Manasi **building P1-4 and P1-7 from Jan 4 to Feb 5**, if their verdicts are Go. Any spare time goes to core runner tasks.

## Questions to ask Jill

1. **Test company:** which test company should I use for P1-7, and do I have Tin and registry access set up?
2. **Expert:** has Antonio booked a Performance expert for the week of Nov 30?
3. **Check-ins:** how often should we review? Jill is leading their own spike that week too, so the plan says to keep reviews short.
4. **Changing the order:** if sourcing for P1-2 or P1-5 isn't ready in its week, do I swap spikes or wait? (The plan says swap.)
5. **Pay data:** what's the rule for reading pay and compensation data? It's still an open decision (DN-6), and P1-5 touches payroll.
6. **Write-up level:** should I share a rough draft early, or bring a finished write-up?

## One thing to be aware of

The risk register lists an assumption (AS-8) that the two new associate engineers ramp up fast enough to add real capacity before March. You don't need to raise it, but it explains why the plan gives you well-bounded technical tasks while Jill handles the open-ended parts like rules and expert conversations.
