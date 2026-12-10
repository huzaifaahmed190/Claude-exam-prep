# FDE Track: Build, Design, Run: The Three Seats After Intent

Source: `roles-this-book-trains`, section `the-generalist-core` (the Digital FTE Builder, AI-Native Company Architect and Cloud AI Engineer paragraphs). Everything below comes from that page. Process notes: the connector has no `begin_session` tool, so I could not call it, and it has no tool for reading the learner's current course. I chose this topic by comparing the page's section list with the existing files in `lessons/`. The 2026-12-08 lesson covered only the first seat (Outcome Architect) and gave one-line summaries of these three, so this lesson goes deeper on them. The page gives no figures for these roles, so there is nothing here that I could not trace to its text. Read-only run: no learner record was changed.

## What it is

The page describes a core pipeline: **Outcome Architect (what) → Digital FTE Builder (build) → AI-Native Company Architect (system) → Cloud AI Engineer (run)**. Run inside your own company, it is four roles. Run inside a client's company by one embedded, vendor-neutral engineer, it is the Forward Deployed Engineer. This lesson covers the three seats after intent.

**Digital FTE Builder: the unit product, built end to end.**
- The market calls this role the "AI Engineer": someone who builds applications out of AI components and drives AI coding agents.
- The book uses a sharper name because the thing built is sharper. The **Digital FTE** is "the unit the whole company is assembled from."
- The page calls it "the book's primary graduate."
- It trains the full spine: spec-driven development, SKILL.md authoring, agent architecture, tool and MCP interfaces, evaluation, and human oversight.
- It includes "enough deployment to ship", with the depth left to the Cloud AI Engineer.
- The page's verdict is "Trains it, end to end."

**AI-Native Company Architect: designs the company, not the single Worker.**
- The scope is the whole enterprise: the Two-Layer Model, the management layer, the workforce, the nervous system that carries events between them, and the system of record everything runs against.
- The page says the Agent Factory is the process this architect practices. The AI-Native Company is the product they ship.
- The verdict is "Trained in full, and certified by the Architect track." The credential is the five-quarter Certified Agentic AI Architect program.

**Cloud AI Engineer: the one who runs the Worker and the company in production.**
- The page says building a Digital FTE is "one half of the work. Running it reliably is the other."
- Where the Architect designs the enterprise, this role operates it. It deploys and scales the Workers, the management layer and the nervous system on real cloud infrastructure.
- The tools the page names are Azure Container Apps to ship, Inngest for durable execution, and Dapr and Kubernetes to scale.
- The verdict is "Trains the production path. Deeper scale and platform operations belong to the cloud track."

## Why it works that way

The page splits the roles by the **unit of work** each one is responsible for:

| Seat | Responsible for | Question it answers |
|---|---|---|
| Digital FTE Builder | one Worker | how do I build it? |
| AI-Native Company Architect | the whole enterprise | how does it all fit together? |
| Cloud AI Engineer | production operation | how does it keep running reliably? |

Each seat takes what the previous one hands over. The Outcome Architect hands over intent, and the Builder turns it into a Worker. The Architect places many Workers inside a company design. The Cloud AI Engineer makes that design run in production.

The page also gives each role an honest scope line, because "the verdicts matter more than the names." The Builder is trained end to end. The Architect is trained in full and certified separately. The Cloud AI Engineer gets only the production path from this book, with deeper work left to the cloud track. This is also why the Builder gets "enough deployment to ship": the depth belongs to the Cloud AI Engineer.

For an FDE, the pipeline is carried by one person. Inside a client, one embedded engineer runs all four seats.

## What breaks without it

Based on the page's own framing:

- **Without the Builder seat,** the Outcome Architect's spec has no Worker to execute it. The page says the Digital FTE is the unit the whole company is assembled from.
- **Without the Architect seat,** you have single Workers but no Two-Layer Model, management layer, nervous system or system of record to run them against. You have Workers, not a company.
- **Without the Cloud AI Engineer seat,** you have what the page calls a "prototype." Running it is "where the system stops being a prototype and becomes a company an organization can depend on."
- **Without clear scope lines,** a learner could assume that finishing the book makes them a platform-operations expert. The page says deeper scale belongs to the cloud track.

## Worked example

A learner is asked to take a client's approved spec for a "support-triage Worker" to production. They sort the work by seat:

1. **Builder work.** Write the SKILL.md, design the agent, connect its tools through MCP, and set up evaluation and human oversight. This ends with a working Worker that is ready to ship.
2. **Architect work.** Decide where this Worker sits among the client's other Workers, which management layer supervises it, how events reach it over the nervous system, and which system of record it reads.
3. **Cloud AI Engineer work.** Ship it (the page names Azure Container Apps), make execution durable (Inngest), and scale it (Dapr and Kubernetes).

Because the learner is embedded at a client, vendor-neutral, and doing all three, the market's name for them is Forward Deployed Engineer. The page says that if the client later hires them directly, the same skills make them that company's AI-Native Company Architect. The book trains the skills and the market picks the name.

If the client later asks for platform-scale operations, the page's honest answer is that deeper scale work belongs to the cloud track.

## Quiz

**1. What does the page say the market calls the Digital FTE Builder, and why does the book use its own name?**
A. "Cloud Engineer", because the role mainly runs infrastructure.
B. "AI Engineer", a catch-all for building applications from AI components; the book's name is sharper because the thing you build, the Digital FTE, is sharper.
C. "Prompt Engineer", because the role mostly writes prompts.
D. "Product Manager", because the role owns intent.

**2. Which role does the page say designs the whole enterprise (Two-Layer Model, management layer, workforce, nervous system, system of record)?**
A. Digital FTE Builder
B. Cloud AI Engineer
C. AI-Native Company Architect
D. Outcome Architect

**3. Which set of tools does the page name for the Cloud AI Engineer?**
A. Azure Container Apps to ship, Inngest for durable execution, Dapr and Kubernetes to scale
B. Docker Compose to ship, Celery for durable execution, Terraform to scale
C. Heroku to ship, Cron for durable execution, Nomad to scale
D. Azure Functions to ship, Kafka for durable execution, Swarm to scale

**4. According to the page, how far does this book take you toward the Cloud AI Engineer role?**
A. All the way: it trains deep platform operations at scale.
B. Not at all: the role is outside the book.
C. It trains the production path, and deeper scale and platform operations belong to the cloud track.
D. It trains the role only through the Architect certification.

## Answers

1. **B.** The page says the market calls it the "AI Engineer", and the book's name is sharper because the thing you build, the Digital FTE, is sharper.
2. **C.** The page says the AI-Native Company Architect designs "the company, not the single Worker."
3. **A.** The page names Azure Container Apps to ship, Inngest for durable execution, and Dapr and Kubernetes to scale.
4. **C.** The page says it "trains the production path," with deeper scale and platform operations belonging to the cloud track.
