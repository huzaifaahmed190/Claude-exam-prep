# The Right Side of the Line: What the Market Is Pricing

Source: connector slug `preface-agent-native` ("Preface: Why now, what's at stake", corpus generation 85), the main body up to the flashcards. Everything below comes from that page. Its figures (market moves, valuations, pay, posting growth) are the page's own, and I have not checked them independently. The page is dated "Last updated: July 2026."

Process notes: the connector has no `begin_session` tool, so I could not call it. It also has no tool for reading the learner's current course. I chose this topic by comparing the connector's outline with the `Source:` lines of the existing files in `lessons/`. None of them covers `preface-agent-native`. This was a read-only run, so I did not change any learner record.

## What it is

The Preface argues that a series of 2026 market events drew a line. On one side are people who use software and sell seats. On the other are people who build, deploy and own AI workers. The page says the book is "the map for the people on the other side of that repricing."

The page walks through the events in order:

- **The SaaSpocalypse (Feb 4, 2026).** Nearly $1 trillion of software and services market value was erased over six sessions. The trigger was Anthropic's release of eleven open-source plugins for Claude Cowork. One legal plugin, covering NDA triage and compliance tracking, wiped $285B in a single session.
- **Citrini (Feb 23).** A 7,000-word hypothetical set in June 2028 went viral, and the Dow fell 800 points. It was a thought experiment, and the market traded on it anyway.
- **The $800B bid, then the $965B round.** The $65B Series H closed May 28 at a $965B post-money valuation. The page says annualized revenue had crossed $47B. It compares Anthropic, at about 1,000 employees, with India's six largest IT services firms. Those firms employ about 1.9 million people.
- **Mythos / Project Glasswing.** A model that autonomously found thousands of zero-day vulnerabilities. The page treats it as one AI worker doing the work of an elite human team.
- **The compute buildout.** Multi-year, multi-gigawatt commitments, which the page reads as industrial-scale manufacturing of "the workforce running on top of" the model.
- **The FDE job title.** AWS committed $1B (June 30) and Microsoft committed $2.5B and 6,000 people (July 2). That is $3.5B behind one role, the **Forward Deployed Engineer**.

The page's vocabulary:

- **Digital FTEs** are "role-based, supervised, spec-driven AI agents performing real work inside real organizations." The thesis calls the same thing **AI Workers**.
- **AI-Native Companies** are those whose workforce is mostly digital.
- **The Agent Factory** is "a spec-driven, human-supervised, agent-tool-powered practice. Not a product you buy. A practice you adopt."

## Why it works that way

The page strips the volatility down to five signals that point to one thesis. It states the thesis as "value is shifting from those who use software to those who own the agents that run on top of it."

| Event | What the page says it proved |
|---|---|
| SaaSpocalypse | Agents can do the professional work that seat-based software charged for |
| Citrini | The market expects the disruption to reach all knowledge work |
| $965B round | The market will pay today for the company manufacturing the agents |
| Mythos | AI workers can do work no human team matches: "not faster, not cheaper, *better*" |
| Compute buildout | The workforce is manufactured at infrastructure scale, not shipped like ordinary software |

Two further arguments follow from the thesis.

1. **Encoded domain expertise is what becomes valuable.** The same shift that makes seats worthless makes know-how valuable. That includes know-how about contracts, audits, supply chains and compliance. The page's early tell is Thomson Reuters paying $650M for Casetext in June 2023. The page says that deal was about "encoded legal expertise", not software.
2. **The jobless boom.** The page cites a Forbes argument that AI infrastructure spending can push GDP up while the human workforce shrinks. In that case, jobs and growth stop being reliable health signals. So "the only safe place to stand is on the side that owns the labor doing the work."

The page adds that the build is no longer the bottleneck. The primary interface for constructing AI workers is now natural language, and domain experts without programming backgrounds are shipping production workers this way.

## What breaks without it

- **Per-seat revenue loses its footing.** The page says "every per-seat contract signed in 2026 has an implied expiration date." If your income or your client value depends on humans navigating legacy software, you are on the disrupted side.
- **Headcount stops being the measure of value.** The page's comparison is Anthropic at roughly 1,000 employees against 1.9 million jobs in the six Indian IT firms. Those jobs sit "on the wrong side, because the software categories those workers build, integrate, and maintain are the categories being replaced."
- **The old signals mislead.** In a jobless boom, employment and growth no longer tell you whether the economy is healthy.
- **Your expertise stays locked up.** Know-how you carry but never encode into a supervised agent cannot do continuous work. Only encoded expertise is what AI workers need to become useful.

The page also flags the limits of its own evidence. Citrini was a thought experiment, not a prediction. The Aggarwal figure below is "His projection, not a measurement."

## Worked example

Take a legal-ops consultant who sells hours reviewing NDAs for clients.

1. **Read the signal.** The page's legal plugin triages NDAs and tracks compliance, and the market erased $285B in one session over it. The work this consultant bills for is the work being repriced.
2. **Find the asset.** The consultant's judgment about what a good NDA review looks like is domain expertise. The page says that is what AI workers need to become useful.
3. **Move to the owning side.** Encode that judgment into a supervised, spec-driven agent. On the page's definition, that is a Digital FTE. Because natural language is now the main way to build, the consultant does not need a programming background to start.
4. **Choose the seat.** The page points to the FDE as the "career" version of this move. It gives these supporting figures:
   - Postings are up 729% in a year, against roughly 50% growth in candidates.
   - The median offer is near $190,000.
   - Sanjeev Aggarwal projects that about 100 FDEs can build a $100M business that used to take 2,000 to 2,500 people.

The consultant has not become a developer. They have moved from selling hours of a task to owning the worker that performs it. That is the line the Preface describes.

The page ends with five doors in: the Thesis, the AI Worker Catalog, the Agentic Coding Crash Course, How to Think in the AI Era, and The Roles This Book Trains.

## Quiz

**1. According to the Preface, what is the single thesis behind the five market signals?**
A. Chatbots will replace search engines
B. Value is shifting from those who use software to those who own the agents that run on top of it
C. Open-source plugins are always more valuable than closed software
D. Compute costs will fall below the cost of human labor

**2. What did the Citrini piece turn out to be, and why does that matter?**
A. A confirmed forecast of mass unemployment
B. A regulatory filing about software loan defaults
C. A hypothetical thought experiment that the market nonetheless treated as a trading signal
D. An Anthropic product announcement

**3. Why does the page cite the 2023 Thomson Reuters purchase of Casetext as "the early tell"?**
A. It showed software companies cannot be acquired
B. It was about encoded legal expertise, which was the pattern the SaaSpocalypse later made visible across the market
C. It proved legal work cannot be automated
D. It was the first FDE hire

**4. What does the page mean by a "jobless boom"?**
A. A recession in which jobs disappear along with output
B. A hiring surge in AI companies only
C. A period in which unemployment benefits expand
D. Economic output rises while employment falls, so jobs and growth stop being reliable health signals

### Answers

1. **B.** The page states this thesis after listing five signals: the SaaSpocalypse, Citrini, the $965B round, Mythos and the compute buildout.
2. **C.** The page says Citrini "was not a prediction. It was a thought experiment dated June 2028." The market treated it as a trading signal anyway, and the Dow fell 800 points.
3. **B.** The page says the deal was about "encoded legal expertise" rather than software. It calls it the proof of concept three years before the SaaSpocalypse.
4. **D.** The page describes the economy expanding "but the paychecks do not follow." That breaks the usual signals of jobs and growth.
