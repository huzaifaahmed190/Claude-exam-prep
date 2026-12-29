# The Agent Factory System of Record: the book as a read-only, grounded MCP source

Source: connector slug `ecosystem-system-of-record` ("Agent Factory System of Record", corpus generation 85), section `connect-it-now`. Everything below comes from that page.

Process notes: the connector has no `begin_session` tool, so I could not call it. It also has no tool for reading the learner's current course. I chose this topic by comparing the connector's outline with the `Source:` lines of the existing files in `lessons/`. None of them covers this page. This was a read-only run, so no learner record was changed.

## What it is

The Agent Factory System of Record is the book's content "as a system of record, served over MCP." The book's courses are chunked, embedded and served as a queryable **Content System of Record**. Anything that speaks MCP can connect to it: Claude, ChatGPT, Claude Code, Cowork, or a custom agent on any SDK. The agent then "answers from the book instead of guessing."

Three facts place it in the wider ecosystem:

- It is the same source that Zia Tutor AI and Zia Developer AI read from. The page calls this dogfooding on the book itself.
- In the FDE AF Model it is the first instance of **Layer 1, the SoR kernel**. The same component that serves this book will serve every vertical's corpus, such as accounting standards, clinical protocols and regulations. The page's phrase is "One component, many corpora."
- Its stack is Postgres and pgvector, served over read-only MCP tools. This is the pattern the book teaches for systems of record and RAG, applied to the book itself.

In Beta 1 it serves the book's core content, "About through the Glossary, the ~80% path where most of the value lives."

## Why it works that way

- **Read-only.** The record only serves the book's content. It does not change anything. The page labels it "Read-only. Asks for authorization on connect."
- **Grounded.** The agent cites the exact section instead of improvising from what the model remembers of training.
- **Fails closed.** When the source is unreachable, the agent says it cannot answer. It does not make something up.
- **Stays live.** The record re-reads the book whenever a new version publishes. The book stays the single source of truth, and the record is "just the book, made retrievable."
- **Host-agnostic.** MCP is the interface, so one source serves any host.

## What breaks without it

Without a system of record, the agent falls back on what the model remembers of training. The page's wording is that it improvises. With no source it cannot cite a section. Without fail-closed behaviour, an unreachable source could turn into an invented answer. Without the re-read on publish, the copy would drift from the book. Without the single-source rule, each agent would work from its own copy and the copies could disagree.

## Worked example: connecting it in claude.ai

1. Open **Connectors** in the claude.ai sidebar under Customize.
2. Click **Add custom connector**.
3. Paste the Name (`Agent Factory System of Record`) and the MCP Server URL (`https://sor.panaversity.org/mcp`).
4. Open **Advanced settings** and paste the OAuth Client ID (`zia-tutor-ai`). **Leave Client Secret empty.** The connector has no secret, and typing one in means it will not connect.
5. Click **Add** to save.
6. Find it in the connectors list, click **Connect**, and approve access.
7. Test it with: "Use the Agent Factory System of Record and explain what AI actually is." The answer should come from the book.

## Quiz

**1. What does the Agent Factory System of Record serve?**
A. A writable notebook where learners store their own notes
B. The book's courses, chunked and embedded, over read-only MCP
C. A fine-tuned model of the book
D. A static PDF download

**2. In the FDE AF Model, what is this record?**
A. Layer 1, the SoR kernel, and the first instance of it
B. A plugin used only by Zia Tutor AI
C. A replacement for the book
D. The final layer, which sits on top of all the others

**3. The source is unreachable. What should a connected agent do?**
A. Answer from its training memory
B. Guess the most likely section
C. Fail closed and say it cannot answer
D. Retry with a different model

**4. When connecting in claude.ai, what do you do with the Client Secret field?**
A. Paste the OAuth Client ID there
B. Leave it empty, because the connector has no secret
C. Generate a secret from the Zia dashboard
D. Reuse your claude.ai password

**Answers:** 1-B, 2-A, 3-C, 4-B
