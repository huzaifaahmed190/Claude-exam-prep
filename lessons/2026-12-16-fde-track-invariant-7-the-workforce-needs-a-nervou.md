# FDE Track: Invariant 7, the Workforce Needs a Nervous System

Source: connector slug `thesis`, section `the-seven-invariants-of-the-agent-factory` (Invariant 7 and the reference-stack table). Everything below comes from that page.

Process note: no `begin_session` tool was available on the connector, so I could not call it. The connector has no learner-record lookup either, so I did not confirm the learner's current course through it. I chose this topic because the `lessons/` files only mention the nervous system in passing, and none of them teaches Invariant 7.

## 1. What it is

The thesis defines seven invariants. An invariant is "a structural requirement that stays true across every version of the system", whichever product realizes it. Invariant 7 says the workforce runs on a **nervous system**, covering events, durability, and flow under the authority envelope.

Work arrives on its own and moves between Workers without a human routing it. A schedule comes due, a webhook fires, a customer walks in, or one Worker finishes and hands off to the next. All of it travels on a single event substrate. The page says that substrate does four jobs:

- **External triggers wake the workforce.** These are schedules, webhooks, and inbound API calls.
- **Internal events coordinate it.** This is Worker-to-Worker handoff.
- **Durability preserves it.** The substrate survives crashes mid-flow.
- **Flow control protects it.** It shapes traffic so one customer's spike does not starve the rest.

All of this happens inside the authority envelope the human principal (Invariant 1) set.

**Current realization.** The page names Inngest as the nervous system it ships. Inngest carries triggers, handoffs, durable execution (step memoization, retry, replay), and flow control (concurrency caps, throttling, batching). Claude Code Routines is the specialist trigger for coding-agent automation, and it fronts the same substrate when the event is code-shaped. The invariant itself is product-neutral: "any substrate that carries external and internal events under the authority envelope, with durability and flow control native to the layer, satisfies the invariant."

## 2. Why it works that way

The page gives three reasons, each one a sentence:

- "A company that only moves when a human prompts it is not a company; it is an assistant."
- A workforce whose Workers can't hand off without a human in the path "is not a workforce; it is a roster."
- A workforce whose multi-step runs lose work to a single crash "is not production; it is a demo."

The page backs the third point with a reliability number. A six-step Worker at 95% per-step reliability completes only **74%** of runs without durable execution. With step memoization and selective retry it completes about **99.7%**. Without durability, reliability compounds against you, and the page says the difference is between a workforce that ships and one that "drops one run in four on the floor."

## 3. What breaks without it

The page lists four failure modes, one for each job above. It sums them up as "four failure modes, one missing substrate."

| Missing piece | What breaks |
|---|---|
| External triggers | The system runs at human-typing speed. The economics collapse into those of a copilot. |
| Internal events | Workers can't coordinate without a human routing each handoff. |
| Durability | Reliability compounds against you, and crashes lose work. |
| Flow control | One customer's traffic drowns everyone else's. |

## 4. Worked example

Every step below comes from the page. The retrieved text does not walk this one example in these words, so I assembled it from the page's own definitions and numbers.

A six-step Worker runs a customer workflow, and each step is 95% reliable.

1. **Trigger.** A webhook fires. The nervous system wakes the Worker inside the authority envelope, and no human prompts it.
2. **Without durability.** All six steps must succeed in one pass. The completion rate is 0.95^6, which is about 74%. A crash at step 5 throws away steps 1 to 4, and about one run in four is lost.
3. **With durability.** Each completed step is memoized, and only a failed step is retried. The page puts completion at about 99.7%.
4. **Handoff.** When the Worker finishes, it emits an internal event. The next Worker picks it up, again with no human routing.
5. **Flow control.** If one customer sends a burst of requests, concurrency caps and throttling keep the rest of the queue moving.

The page also cites a production voice. Erik Munson, a founding engineer at Day AI, calls his company's Inngest layer "the nervous system" of the product.

## 5. Why this matters for an FDE

The page makes the architecture's seams explicit. The nervous system sits beside the delegate, the management layer, the engine, the system of record, and the hiring meta-layer. The table "What Is Stable vs. What Will Change" lists "events, durability, and flow under envelope" as stable. It lists "routines, schedulers, webhook frameworks, durable-execution platforms" as what will change. An FDE should therefore design to the invariant and treat the product as swappable.

## Quiz

**1. According to the page, which four capabilities make up the nervous system?**
- A. Hiring, assigning, governing, retiring
- B. External triggers, internal events, durability, flow control
- C. Intent, execution, verification, outcome
- D. Specs, skills, feedback loops, MCP

**2. A six-step Worker at 95% per-step reliability, with no durable execution, completes about what share of runs?**
- A. 99.7%
- B. 95%
- C. 74%
- D. 50%

**3. Without flow control, what does the page say happens?**
- A. Workers cannot hand off to each other
- B. A crash loses all work in progress
- C. The system waits for a human to type each prompt
- D. One customer's traffic drowns the rest

**4. A team swaps Inngest for a different event platform that carries external and internal events under the envelope, with native durability and flow control. What does the page say about the invariant?**
- A. It is violated, because Inngest is the only valid substrate
- B. It is still satisfied, because the invariant is the requirement, not the product
- C. It is satisfied only if the new platform is open source
- D. It is satisfied only if Claude Code Routines also fronts it

## Answers

1. **B.** The four jobs are external triggers, internal events, durability, and flow control.
2. **C.** About 74%, against about 99.7% with step memoization and selective retry.
3. **D.** The page says that without flow control "one customer's traffic drowns the rest." Option A is the missing-internal-events failure, B is the missing-durability failure, and C is the missing-external-triggers failure.
4. **B.** The page says any substrate meeting the requirement satisfies the invariant. The named products are "this year's best fit" and can be replaced.
