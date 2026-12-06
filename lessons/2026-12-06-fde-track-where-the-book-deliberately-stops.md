# FDE Track: Where the Book Deliberately Stops

Source: `roles-this-book-trains`, section `where-the-book-deliberately-stops`. Everything below comes from that page. Process notes: the connector has no `begin_session` tool, so I could not call it, and it has no tool for reading the learner's current course. I chose this topic by comparing the page's section list with the `Source:` lines of the existing files in `lessons/`. This section is not covered by any of them. Read-only run: no learner record was changed.

## 1. What it is

The page draws a boundary around three roles the market names: LLMOps Engineer, Harness Engineer and AI Data Engineer. For each one it says how far the book carries you and where it stops.

- **LLMOps Engineer: "up to the model, not the model itself."** The book trains running agents in production, which it calls the Cloud AI Engineer's job. It also trains fine-tuning hands-on, but "as a last resort, not a default." The hard stop is building the model itself. Pre-training a foundation model from scratch is out of scope. In the page's words, the book "trains fine-tuning and the ops around the model, not the building of foundation models."
- **Harness Engineer: "the runtime you use, not the one you build."** The harness is the agent runtime that "runs the agent loop, manages state, and executes tool calls." The page's examples are OpenAI Agents SDK and Claude's managed agents. The book trains the operator who uses any runtime, "not the engineer who builds one."
- **AI Data Engineer: the agent-facing data layer.** This means Postgres, pgvector and MCP as "the spine an agent reads from." Classic pipeline and warehouse engineering is "adjacent, not central."

## 2. Why it works that way

- **Fine-tuning is a last resort because of lock-in.** The page says a fine-tune "binds your system to one model snapshot and costs the optionality the whole method protects." You reach for it only when "prompting, context, tools, and retrieval genuinely fall short."
- **Pre-training is out of scope because the capability is commoditizing.** That is the page's stated reason for the hard stop.
- **Harness skills are taught for portability.** The page says "your discipline outlives whichever runtime wins," so the book trains fluency and the ability to stay portable across runtimes, not mastery of one.
- **The data work follows from the system-of-record work.** That work touches the agent-facing data layer, so that layer is what the book teaches.

## 3. What breaks without it

- **Without the last-resort rule,** a team fine-tunes by default. The system is then bound to one model snapshot, and it loses the optionality the method is built to protect.
- **Without the "use the runtime, don't build it" boundary,** you could spend effort building a runtime. The page says that is not the job, and that your discipline should outlive whichever runtime wins.
- **Without the data-layer boundary,** you could expect the book to make you a general data engineer. The page says it trains only the agent-facing layer, and that pipeline and warehouse work is adjacent.
- **Without knowing the stops,** you could claim a role the book does not train. Each role in this section has a stated limit.

## 4. Short worked example

This example is built from the page's rules, not from a case on the page.

A team's agent gives weak answers on a domain task. Someone proposes a fine-tune.

1. **Check the cheaper levers first.** The page's order is prompting, context, tools and retrieval. A fine-tune comes only if all of them genuinely fall short.
2. **Count the cost.** If they fine-tune, the system is bound to one model snapshot, and the optionality is gone.
3. **Pick the runtime for portability.** The team runs the agent on a harness such as OpenAI Agents SDK or Claude's managed agents. They use it fluently and keep the work portable. They do not build a runtime.
4. **Keep the data layer agent-facing.** The agent reads from Postgres, pgvector and MCP. Warehouse engineering is not part of this job.
5. **Never pre-train.** Building a foundation model from scratch is the hard stop.

## 5. Quiz

**Q1. What does the page say about fine-tuning?**
A. It is the default first step
B. It is out of scope entirely
C. It is trained hands-on, but as a last resort, not a default
D. It is only taught for Harness Engineers

**Q2. Why does the page say a fine-tune costs you?**
A. It binds your system to one model snapshot and costs optionality
B. It makes the model slower
C. It removes the need for prompting
D. It requires a data warehouse

**Q3. What is the page's "hard stop" for the LLMOps Engineer role?**
A. Running agents in production
B. Fine-tuning a model
C. Using MCP
D. Pre-training a foundation model from scratch

**Q4. Which description of the Harness Engineer role matches the page?**
A. The engineer who builds the agent runtime
B. The operator who uses any runtime fluently and stays portable across them
C. The person who writes governance rules
D. The person who pre-trains models

## Answers

1. **C.** The page says the book trains fine-tuning hands-on "but as a last resort, not a default."
2. **A.** The page says a fine-tune "binds your system to one model snapshot and costs the optionality the whole method protects."
3. **D.** The page says pre-training a foundation model from scratch stays out of scope because that capability is commoditizing. Running agents in production is the Cloud AI Engineer's job, and the book trains it.
4. **B.** The page says the book "trains the operator who uses any runtime, not the engineer who builds one."
