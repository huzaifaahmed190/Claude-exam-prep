# FDE Track: Invariants 4–6 — The Engine, the System of Record and Expansion Under Policy

*Source: connector slug `thesis` ("Thesis: The Architectural Argument"), section `the-seven-invariants-of-the-agent-factory` (Invariants 4, 5 and 6, the Postgres note, the engine comparison and "Picking Your Engine"; corpus generation 85). Everything below comes from that page.*

*Process notes: the connector has no `begin_session` tool, so I could not call it. It also has no tool for reading the learner's current course. I picked this topic by comparing the page's invariants with the existing files in `lessons/`. Invariants 1–3 and 7 and the Two Modes are already covered. Invariants 4–6 are the gap. Read-only run: no learner record was changed.*

*Numbering caveat: the `glossary` page lists a older "Six Invariants" set (Principal, Delegate, Manager, Engine, Meta, Trigger). The `thesis` page uses seven, with System of Record as Invariant 5 and Meta as Invariant 6. This lesson follows the `thesis` numbering.*

## What it is

These three invariants sit in the middle of the seven-invariant chain. They describe what each AI Worker runs on, what it runs against, and how the roster grows.

| Invariant | Claim | What the page says ships today |
|---|---|---|
| **4. Each Worker picks its own engine** | Every AI Worker runs on some execution engine. The choice is made per Worker, not per company, matching reliability, cost and operational burden to the job. | Dapr Agents, Claude Managed Agents, OpenAI Agents SDK, Cursor SDK, OpenClaw-native. |
| **5. Every Worker runs against a system of record** | Engine is what a Worker runs *on*. The system of record is what it runs *against*: an authoritative store of state (customers, orders, contracts, ledger entries, tickets). Workers "do not invent the world from context alone." | The company's existing CRMs, ERPs, ticketing systems, data warehouses and ledgers, reached through MCP servers under policy. |
| **6. The workforce is expandable under policy** | Hiring is a callable capability. An authorized agent can generate a prompt, provision a runtime and register a new Worker with the management layer, inside the authority envelope and without waking a human. | Claude Managed Agents is the hiring substrate. |

The page repeats a point for each: the named products are "one instance, not the definition." Any engine that meets the job's reliability, cost and operational contract satisfies Invariant 4. Any durable, addressable, governed store satisfies Invariant 5. Any managed-agent API that can generate an agent and provision its environment at runtime, bounded by the envelope, satisfies Invariant 6.

## Why it works that way

- **Invariant 4: jobs differ in how bad failure is.** "Mission-critical work needs durable execution that cannot fail silently. Routine work does not." One engine for everyone either over-pays for reliability a job doesn't need or under-pays for reliability it does.
  - The page reduces the choice to two axes: how bad is failure, and who runs the infrastructure.
  - Every engine has a **harness** (the control plane: agent loop, model calls, tool routing, approvals, tracing, recovery) and **compute** (the sandbox where model-directed code runs). Credentials stay in the harness and untrusted, model-generated code stays in the sandbox.
  - Triggers (Inngest, Routines) and sandboxes are orthogonal choices. They can change without rewriting the agent.
- **Invariant 5: a context window is transient and a system of record is permanent.** The page says it "is what separates execution from plausible-sounding fiction." It also makes the workforce legible afterward: every action leaves a trace in a store that outlives the agent's session and can be inspected and replayed.
  - If you have to build the store yourself, the book's default is Postgres, under the rule "consolidate by default, specialize deliberately." JSONB covers documents, `tsvector` with a GIN index covers search, pgvector covers embeddings, and `SELECT … FOR UPDATE SKIP LOCKED` turns a table into a work queue many Workers can pull from.
  - Keeping vectors next to their source rows removes a class of bug: a separate vector store has to be synced with the real data, and that sync is what drifts.
  - The page says Postgres is "this year's choice, not the rule itself." Move off it when a test on your own workload shows it falling short.
- **Invariant 6: a fixed roster can't fit a moving problem.** When a capability gap appears, the workforce has to staff up within the policy the Principal set. The page puts it in four words: "Expansion without policy is runaway. Policy without expansion is a frozen roster."

## What breaks without it

- **Without Invariant 4:** "Uniform engine choice guarantees uniform trade-offs." The company either cannot afford its reliable Workers or cannot trust its cheap ones.
- **Without Invariant 5:** Agents hallucinate facts, double-write transactions and lose work between sessions. Two Workers tell the same customer two different things because their context windows disagreed. Liability is untraceable because the truth lived only in discarded tokens. The company becomes "a generator of confident artifacts with no operational substrate underneath."
- **Without Invariant 6:** The roster is frozen. Every novel problem needs a human, and "scale stops where the org chart stops."

## Worked example

This is the page's own trace, with the engine choice from its table added.

1. A customer writes in Bahasa Indonesia. No Worker on the roster speaks it.
2. The management layer (Paperclip) sees the capability gap. Inside the authority envelope, it calls its own hiring API (**Invariant 6**). A new Bahasa-speaking Worker is manufactured and deployed on Claude Managed Agents, the page's hiring substrate. No human is woken.
3. The new Worker reads the customer's context from the system of record over MCP (**Invariant 5**), composes a reply and writes the interaction log back.
4. The reply goes to the customer through the delegate (OpenClaw). The new Worker stays on the roster, and the interaction is now part of the company's authoritative state.
5. **Invariant 4** is the choice of runtime for that Worker. Using the page's table:

| Job profile | Engine | Why (per the page) |
|---|---|---|
| Can't fail | Dapr Agents wrapping an SDK | Durable execution, auto-recovery, full observability |
| Shouldn't fail, don't want to operate | Claude Managed Agents | Hosted and operated for you |
| Shouldn't fail, want portability | OpenAI Agents SDK | Production-grade, self-hosted, vendor-flexible |
| Nice if it works | OpenClaw-native | Lightweight, fast to deploy, routine tasks |
| Engineering fleet, parallel cloud agents | Cursor SDK | Harness built for parallel coding agents |

The page notes the engines aren't mutually exclusive. A serious Agent Factory may use all of them, with a different engine for each Worker.

## Quiz

**1. What is the difference between an engine (Invariant 4) and a system of record (Invariant 5)?**
- A. The engine is the database. The system of record is the model.
- B. The engine is what a Worker runs *on*. The system of record is what it runs *against*.
- C. The engine is the human principal. The system of record is the delegate.
- D. They are two names for the same layer.

**2. Why does Invariant 4 say the engine is chosen per Worker and not per company?**
- A. Vendors refuse to license one engine to a whole company.
- B. Only one engine can run at a time.
- C. A single engine forces uniform trade-offs. The company over-pays for reliability on routine work or under-pays on mission-critical work.
- D. Engines can't read from a system of record.

**3. According to the page, what is the main failure when Workers have no system of record?**
- A. Workers run too slowly to be useful.
- B. Outputs drift from reality: Workers hallucinate facts, double-write transactions, and two Workers can give the same customer conflicting answers.
- C. The management layer can no longer hire Workers.
- D. The human principal loses the ability to set a budget.

**4. In the page's trace, a customer writes in a language no Worker speaks. What lets the workforce add a Worker without waking a human?**
- A. The customer is asked to wait until a human hires someone.
- B. Invariant 6: hiring is a callable capability, and an authorized agent can generate, provision and register a Worker inside the authority envelope.
- C. The nervous system silently rewrites an existing Worker's prompt.
- D. The system of record creates the Worker automatically.

## Answers

1. **B.** The page: "Engine is what each Worker runs *on*; system of record is what each Worker runs *against*."
2. **C.** "Uniform engine choice guarantees uniform trade-offs. The company either cannot afford its reliable workers or cannot trust its cheap ones."
3. **B.** The page lists hallucinated facts, double-written transactions, lost work between sessions, and two Workers telling the same customer two different things.
4. **B.** The management layer calls its own hiring API within the authority envelope. The page's hiring substrate is Claude Managed Agents. Expansion has to be bounded by policy, since "expansion without policy is runaway."
