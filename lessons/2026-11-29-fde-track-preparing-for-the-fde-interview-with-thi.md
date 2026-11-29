# FDE Track: Preparing for the FDE Interview with This Book (Appendix C)

Source: `roles-this-book-trains`, section `appendix-c-preparing-for-the-fde-with-this-book`. Everything below comes from that page. Process notes: I could not call `begin_session` (the connector exposes no such tool), and the connector has no tool for reading the learner's current course. I chose this topic by comparing the page's section list with the `Source:` lines of the existing files in `lessons/`: no existing lesson covers Appendix C. Read-only run: no learner record was changed.

## 1. What it is

Appendix C is a mapping table. It takes each round of the FDE interview and names the part of the book that trains it. The page's opening claim: "The interview was not designed around this book, but it might as well have been."

| Interview round | What it tests | Where the book trains it |
| --- | --- | --- |
| Decomposition case study | Scoping before solving, spec discipline out loud | Spec-Driven Development, How to Think in the AI Era |
| Practical coding | Real engineering with an agent, verified | Python in the AI Era, Code You Never Write, the Seven Principles of Problem Solving |
| AI-specific depth | RAG, agents, evals, "how do you know it works?" | Give Your AI Searchable Context, Build AI Agents, Eval-Driven Development |
| System design | Enterprise deployment under constraints | The Thesis invariants, Choosing Agentic Architectures, Deploy the Agent Harness |
| Client simulation | Trust, pushback, business language | Human-Agent Teams, the Strategist track |
| The live build | Directing an agent under observation | Claude Code and OpenCode, Agentic Engineering Fundamentals |
| The portfolio behind it all | Shipped, demonstrable outcomes | Every capstone: a deployed Worker, a plugin, a connector-native app, a governed slice |

## 2. Why it works that way

The page tells you to read the table bottom-up. Doing so shows that the interview's hardest rounds (decomposition, the live build, the eval question) "are not extra material bolted onto the curriculum. They are the curriculum, examined."

The page's reasoning for the decomposition round: writing intent that a Worker can be held to, and scoping a vague enterprise problem out loud, "are the same skill at two different volumes." A candidate who has manufactured a Worker under spec discipline has already rehearsed the round "dozens of times."

## 3. What breaks without it

The page does not spell out a failure case, so this is only my inference from its framing. If you treat interview prep as a separate track from the coursework, you risk rehearsing the wrong things. You would also have no shipped capstones to point to in the last row, the portfolio. The page's own claim is that preparation is the curriculum done for real, not a cram layer on top.

## 4. Worked example

Take the decomposition round. The page's earlier example (Appendix B) is "a major city wants to cut emergency response times" with call data, traffic data and ambulance GPS.

1. The table says this round tests "scoping before solving, spec discipline out loud."
2. The training material it names is Spec-Driven Development and How to Think in the AI Era.
3. So the preparation is not memorizing case answers. It is writing a spec for a Worker (the outcome, the constraints, what the checker will accept), then saying the same reasoning aloud against a vague problem.

The page's point is that step 3 is one skill practiced at two volumes: written for a Worker, spoken for an interviewer.

## 5. Quiz

**Q1. According to Appendix C, which book material trains the "AI-specific depth" round?**
A. Human-Agent Teams and the Strategist track
B. Give Your AI Searchable Context, Build AI Agents, Eval-Driven Development
C. Claude Code and OpenCode
D. Python in the AI Era

**Q2. What does the page say the decomposition round and writing intent for a Worker have in common?**
A. They are the same skill at two different volumes
B. They both require a take-home project
C. They are both tested only in the client simulation
D. They both rely on vendor tooling

**Q3. What does the page say you notice when you read the table bottom-up?**
A. The portfolio row matters least
B. The interview rounds are unrelated to the book
C. The hardest rounds are the curriculum, examined, not extra material bolted on
D. Only the coding round maps to the book

**Q4. Which round does the page map to "Human-Agent Teams, the Strategist track"?**
A. System design
B. Practical coding
C. The live build
D. Client simulation

## Answers

1. **B**: the table's "AI-specific depth" row.
2. **A**: the page's wording for scoping out loud versus writing intent for a Worker.
3. **C**: the page says the hardest rounds "are the curriculum, examined."
4. **D**: the client simulation tests trust, pushback and business language.
