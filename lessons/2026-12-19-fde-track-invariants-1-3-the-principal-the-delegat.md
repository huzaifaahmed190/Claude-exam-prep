# FDE Track: Invariants 1–3 — The Principal, the Delegate and the Management Layer

*Source: connector slug `thesis` ("Thesis: The Architectural Argument"), section `the-seven-invariants-of-the-agent-factory` (Invariants 1, 2 and 3, plus the "Reference Stack in One Glance" table; corpus generation 85). Everything below comes from that page. Process notes: the connector has no `begin_session` tool, so I could not call it, and it has no tool for reading the learner's current course. I chose this topic by comparing the page's section list with the `Source:` lines of the existing files in `lessons/`. Invariant 7 and the Two Modes are already covered. Invariants 1–3 are not. Read-only run: no learner record was changed.*

## What it is

The page gives seven "rules that don't change" for how an AI-Native Company runs. The named products that realize them today are "one instance, not the definition." This lesson covers the first three, which sit at the top of the chain:

| Invariant | Claim | What the page says ships today |
|---|---|---|
| **1. The human is the principal** | Every legitimate chain of action starts with a human who sets intent, defines the budget, draws the authority envelope and owns the outcome. "No exception. No delegation of this layer." | No product. It is realized as authored specs, approval gates, budget declarations and verification checkpoints. |
| **2. Every human needs a delegate** | A personal agent holds the human's context, represents their judgment, carries their authority envelope and brokers all downstream work. | OpenClaw. Any personal agent that holds identity, context and the envelope and can broker work to a management layer qualifies. |
| **3. The workforce needs a management layer** | The "operating system of the AI-Native Company." It hires Workers, assigns work, enforces budgets, approves risk, governs what each Worker may do, keeps the ledger of who did what at what cost, and retires Workers. | Paperclip. Any control plane that can hire, assign, govern, observe and retire under the envelope, with each verb callable, qualifies. |

The page's analogy: the owner is the executive, the delegate is the chief of staff, the management layer is the operating system the company runs on, and AI Workers are the employees.

## Why it works that way

- **Invariant 1: intent does not generate itself.** "Judgment, values, budget authority, and outcome accountability are non-transferable." A system acting without a human principal "is not autonomous — it is unowned."
- **Invariant 2: one person cannot orchestrate dozens of Workers by hand.** The delegate scales the human's intent. Without it, the human is forced back into manual orchestration, "the failure mode the Agent Factory exists to eliminate."
- **Invariant 3: coordination, accountability and economic discipline are not emergent.** They don't appear from individual agents. A layer has to know who is doing what, what it costs, what is allowed and what happened when it went wrong. The page compares it to an operating system that composes, schedules, accounts for and terminates a fleet of processes. Its test for qualifying is that each verb (hire, assign, govern, observe, retire) is exposed as a callable capability.
- **Products are replaceable, invariants are not.** The reference table's "what can replace it" column lets you swap OpenClaw or Paperclip for equivalents. The Principal row has no product and no replacement, because it is the one layer that cannot be delegated.

## What breaks without it

- **Without Invariant 1:** "Unowned systems produce unaccountable outcomes. Liability evaporates." Alignment becomes impossible because no party's alignment is being preserved. The budget has no owner and the outcome has no judge.
- **Without Invariant 2:** The human becomes the bottleneck. The workforce "sits idle waiting for instructions the human cannot issue fast enough," and scale collapses to human typing speed.
- **Without Invariant 3:** Workers collide, budgets leak and the audit trail fractures. Finance cannot say what the workforce cost, operations cannot say what it produced, and retired Workers keep running because no layer is responsible for stopping them.

## Worked example

Take the page's own trace of a customer writing in Bahasa Indonesia, which no Worker on the roster speaks:

1. **Principal (1):** The owner earlier set the intent, budget and authority envelope. The customer interaction happens inside that envelope, and no human is woken.
2. **Management layer (3):** Paperclip sees the capability gap and, within the envelope, calls its own hiring API. A new Bahasa-speaking Worker is manufactured and deployed. The page ties this to Invariant 6, workforce expansion under policy. The management layer is where that hiring verb lives.
3. **Delegate (2):** The finished reply is handed back through OpenClaw to the customer. OpenClaw is the personal agent that carries the owner's authority and brokers work to the management layer.

Take away any one link and you get the page's failure modes. With no envelope (1) the hire is unowned. With no delegate (2) the human has to route the work. With no management layer (3) nothing hires the Worker, records its cost or retires it later.

## Quiz

**1. Why does the page say a system acting without a human principal is "unowned" rather than "autonomous"?**
- A. Because it has no budget for compute
- B. Because intent, judgment, budget authority and outcome accountability are non-transferable, so nobody is accountable for its outcomes
- C. Because it was built without a delegate
- D. Because autonomy is only allowed in Mode 1

**2. What is the stated failure if a human has no delegate (Invariant 2)?**
- A. The management layer cannot hire Workers
- B. Workers choose the wrong engine
- C. The human is forced back into manual orchestration and becomes a bottleneck, so scale collapses to human typing speed
- D. The system of record becomes inconsistent

**3. Which of these is a duty of the management layer (Invariant 3)?**
- A. Setting the human's intent and budget
- B. Holding the human's personal context and speaking for them
- C. Hiring, assigning, governing, keeping the ledger and retiring Workers
- D. Carrying events between Workers and surviving crashes

**4. In the reference-stack table, which invariant lists no shipped product and no replacement, and why?**
- A. Delegate, because any agent will do
- B. Management layer, because the OS is built in-house
- C. Principal, because the human's intent, budget, envelope and accountability cannot be delegated to a product
- D. Nervous system, because events need no product

## Answers

1. **B.** The page says judgment, values, budget authority and outcome accountability are non-transferable. Without a human principal, "liability evaporates" and the outcome has no judge.
2. **C.** The page says the human "becomes a bottleneck" and the workforce sits idle waiting for instructions the human can't issue fast enough.
3. **C.** The page lists the full lifecycle: hire, assign, enforce budgets, approve risk, govern, keep the ledger, and retire. A is Invariant 1, B is Invariant 2, and D is Invariant 7.
4. **C.** The Principal row shows "—" for both what we ship and what can replace it. The page says "No delegation of this layer."
