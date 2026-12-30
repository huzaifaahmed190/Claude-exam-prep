# Zia Developer AI: the build partner that decides, then builds

Source: connector slug `ecosystem-zia-developer-ai` ("Zia Developer AI", corpus generation 85, retrieved 2026-12-30). I read the whole page. Everything below comes from it. The page is marked "In development".

Process notes: the connector has no `begin_session` tool, so I could not call it. It also has no tool for reading the learner's current course. I chose this topic by comparing the connector's outline with the `Source:` lines of the existing files in `lessons/`. None of them covers `ecosystem-zia-developer-ai`. This was a read-only run, so no learner record was changed.

## What it is

Zia Developer AI is "a plugin for your coding agent — Claude Code or OpenCode." You describe a business problem in plain language. It does not return a guess. It returns a **decision**: Mode 1 or Mode 2, and which shape, grounded in the book. It then writes the spec and builds a working agent to that spec. You verify and ship.

In the FDE AF Model it is the **reference domain builder**. That is the Layer 2 slot every vertical preloads with its own architectures and compliance rules. The agents it produces therefore respect that profession's constraints by default.

The page lists four properties:

1. **Decides, then builds.** It runs the book's decision gates to pick the shape and cites why. It writes the spec and scaffolds a working, deployable agent, "not a throwaway skeleton."
2. **Never guesses at a gate.** If your requirements don't settle a decision, it asks the single sharpest question and waits.
3. **Lives in the agent you already use.** It installs into Claude Code or OpenCode from a marketplace in one command. The decision knowledge is a portable skill, so it reaches every host, even economy-tier models.
4. **Grounded in the same well.** It reads the same System of Record as Zia Tutor AI.

## Why it works that way

The page gives the design logic in three places:

- **It applies the book's 10-80-10 to building.** Zia Developer AI sets the intent (the architecture decision and the spec), which is the first 10%. Your coding agent executes the build, the 80%. Your judgment closes the loop, the final 10%.
- **It uses spec-driven discipline on the architecture choice itself.** A requirement that is unclear gets a question, not an assumption.
- **It is the mirror of Zia Tutor AI.** Both use the same source but sit in different hosts. "Where the tutor teaches the method, the developer makes it run."

## What breaks without it

The page does not describe a failure case for the whole product. It does state what each safeguard prevents:

- Without the decision gates, you get a guess instead of a decision. The page contrasts "not a guess but a **decision**."
- Without the question-and-wait behaviour, an under-specified requirement gets a silently chosen architecture. The page says it "never guesses at a gate."
- Without grounding in the System of Record, it could invent an architecture. The page says it "fails closed rather than invent an architecture it can't cite."
- Without the Layer 2 preload, agents would not know a profession's constraints. With it, they respect those constraints by default.

## Worked example

This is an illustration of the flow the page describes. The scenario is mine, not from the page.

1. You are in Claude Code with the plugin installed. You type: "Our clinic wants help triaging inbound patient messages."
2. The requirement does not say whether this is a Mode 1 or a Mode 2 problem. The plugin asks one sharp question, for example who consumes the output. It then waits.
3. Once the answer settles the gate, it names the mode and shape, cites the book, and writes the spec. That is the first 10%.
4. Your coding agent builds the agent to the spec. That is the 80%.
5. You review, test and ship. That is the final 10%.

## Quiz

**1. What does Zia Developer AI return when you describe a business problem?**
A. A list of possible frameworks to try
B. A decision (Mode 1 or Mode 2, and which shape), grounded in the book
C. A throwaway skeleton project
D. A summary of the book's chapters

**2. In the 10-80-10 rhythm, which part does Zia Developer AI own?**
A. The final 10%, the judgment
B. The middle 80%, the build
C. The first 10%, the architecture decision and spec
D. All three parts

**3. What does it do when your requirements don't settle a decision?**
A. Picks the most common architecture
B. Fails silently and builds anyway
C. Asks the single sharpest question and waits
D. Asks you to rewrite the whole spec

**4. What is its role in the FDE AF Model?**
A. The Layer 2 reference domain builder that each vertical preloads with its own architectures and compliance rules
B. The System of Record that stores the curriculum
C. The tutor that teaches the method
D. A replacement for Claude Code

### Answers

1. **B.** The page says it hands back "not a guess but a decision."
2. **C.** It sets the intent. The coding agent does the 80% and you do the final 10%.
3. **C.** The page says it "asks the single sharpest question and waits."
4. **A.** The page calls it the reference domain builder, the Layer 2 slot. Zia Tutor AI is the mirror product that teaches the method.
