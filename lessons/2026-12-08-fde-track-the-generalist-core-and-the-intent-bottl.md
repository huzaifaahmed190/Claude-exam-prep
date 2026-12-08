# FDE Track: The Generalist Core and the Intent Bottleneck

Source: `roles-this-book-trains`, section `the-generalist-core` (the "Outcome Architect" paragraphs and the intent-bottleneck figure). Everything below comes from that page. Process notes: the connector has no `begin_session` tool, so I could not call it, and it has no tool for reading the learner's current course. I chose this topic by comparing the page's section list with the `Source:` lines of the existing files in `lessons/`. Neither "The generalist core" nor "The baseline everyone starts from" is covered by any of them. Read-only run: no learner record was changed.

## What it is

The page describes a **core pipeline** of four roles that carry work from intent to production:

**Outcome Architect (what) → Digital FTE Builder (build) → AI-Native Company Architect (system) → Cloud AI Engineer (run)**

- Run inside your own company, it is four roles.
- Run inside a client's company, carried end to end by one embedded, vendor-neutral engineer, it is the **Forward Deployed Engineer**.
- Everything else on the map "supports, extends, or bounds this line."

The page's one-line summary of each role:

- **Outcome Architect** owns the intent, not the execution. It decides what a Worker should achieve, writes the spec, sets what "correct" means, and prioritizes which Workers get built.
- **Digital FTE Builder** builds the unit product end to end. The market calls this the "AI Engineer".
- **AI-Native Company Architect** designs the whole enterprise: the Two-Layer Model, the management layer, the workforce, the nervous system, and the system of record.
- **Cloud AI Engineer** runs the Workers and the company in production. The page names Azure Container Apps to ship, Inngest for durable execution, and Dapr and Kubernetes to scale.

This lesson focuses on the first seat, because the page gives it the most explanation.

## Why it works that way

The page says agent-era work splits three ways: **intent, execution, and verification**. The Worker owns execution. The Outcome Architect owns intent.

The page's reason for isolating intent:

- For most of software's history, the slow part was building. Coding agents broke that, and one engineer now ships several times more than before.
- That speed exposed a new slow part. If one engineer can build five things at once, someone still has to decide which five are worth building. That person also has to write each one down clearly enough for an agent to execute it.
- That deciding is "intent," and it "did not get any faster."

The page gives one number. Companies used to run roughly one product manager for every eight engineers. As each engineer's output multiplied, that one person now effectively has to feed the work of twenty (the page attributes this to its footnote 9, which I have not checked). Building scaled and deciding did not, so deciding became **the bottleneck**, the point everything else waits on.

The page's reading is that the market concludes it is short on product managers. The book reads it differently: this is the moment the role that owns intent becomes the most important seat in the company.

## What breaks without it

If nobody owns intent:

- The faster builders get, the more the line waits on unclear or undecided work. The gap between execution output and intent capacity widens. The page's figure shows execution rising steeply from 2024 to 2026 while intent capacity stays nearly flat.
- Workers get built without a spec that defines "correct," so there is nothing to hold them to.
- Nobody prioritizes which Workers get built at all.

The page's framing is that the bigger the AI workforce grows, the more it depends on a human who can say, precisely, what it should build.

## Worked example

This example is mine, built only from the page's numbers and role definitions. It is not from the page.

A company has 8 engineers and 1 product manager (the old 1:8 ratio). Each engineer's agent-assisted output multiplies, until that one person effectively has to feed the work of 20 engineers (the page's figure).

1. **The symptom:** engineers are idle, waiting on direction. A shortage of engineers is not the cause.
2. **The market's reading:** "we need more product managers."
3. **The book's reading:** the missing function is owning intent. Someone has to decide which Workers matter, write specs an agent can execute, and define what "correct" means.
4. **The fix:** give that function an owner. That owner is the Outcome Architect, who keeps an internal Worker roadmap and the specs behind it.
5. **Downstream:** the Builder turns those specs into a Digital FTE, the Company Architect fits it into the system, and the Cloud AI Engineer runs it in production.

A scope note from the page: where the Strategist track owns client-facing discovery and ROI, the Outcome Architect owns the *internal* Worker roadmap and specs.

## Quiz

**1. What is the order of the generalist core pipeline?**
A. Cloud AI Engineer → Builder → Company Architect → Outcome Architect
B. Outcome Architect → Digital FTE Builder → AI-Native Company Architect → Cloud AI Engineer
C. Digital FTE Builder → Outcome Architect → Cloud AI Engineer → AI-Native Company Architect
D. AI-Native Company Architect → Outcome Architect → Builder → Cloud AI Engineer

**2. According to the page, what does the Outcome Architect own?**
A. Execution
B. Intent
C. Production operations
D. Client-facing ROI discovery

**3. Why did "deciding what to build" become the bottleneck?**
A. Coding agents made deciding slower
B. Building scaled with agentic coding, while the work of deciding did not get faster
C. There are too few engineers
D. Specs are no longer needed

**4. What is the same pipeline called when one embedded, vendor-neutral engineer runs it inside a client's company?**
A. Outcome Architect
B. Cloud AI Engineer
C. Forward Deployed Engineer
D. Digital FTE Builder

## Answers

1. **B**: the page gives "Outcome Architect (what) → Digital FTE Builder (build) → AI-Native Company Architect (system) → Cloud AI Engineer (run)."
2. **B**: the Worker owns execution, and the Outcome Architect owns intent. The Strategist track owns client-facing discovery and ROI.
3. **B**: the page says "the building scaled. The deciding did not."
4. **C**: "Run inside a client's, carried end to end by one embedded, vendor-neutral engineer, it is the Forward Deployed Engineer."
