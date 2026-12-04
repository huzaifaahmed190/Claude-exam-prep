# FDE Track: The Connector and Plugin Engineer

Source: `roles-this-book-trains`, section `the-connector-and-plugin-engineer`. Everything below comes from that page. Process notes: the connector has no `begin_session` tool, so I could not call it, and it has no tool for reading the learner's current course. I chose this topic by comparing the page's section list with the existing files in `lessons/`: none covers this section. Read-only run: no learner record was changed.

## 1. What it is

The Connector and Plugin Engineer "extends the agent hosts other people already run in." The page says the market names this job five ways at once: MCP engineer, integrations engineer, connector developer, plugin developer, agent-tooling engineer. The page's view is that it is "one job at two addresses":

- **Connector-native app (the chat app, claude.ai, for end users).** You ship a remote MCP server, tools, stored state, a real sign-in and a fail-closed session gate. A stranger adds it with one pasted URL, and "from then on the model itself is your customer."
- **Plugin (the coding agent, such as Claude Code or OpenCode, for builders).** You ship skills, subagents, hooks and MCP servers behind one install.

Under both sits the same artifact, an MCP server.

## 2. Why it works that way

- **Same move, two hosts.** The page's through-line, taken from the thesis, is: "you ship a unit a host loads, and you own the extension while the host owns the loop."
- **One shared artifact.** Because an MCP server sits under both, the book teaches the two back to back.
- **Hooks make rules reliable.** In a plugin, "a deterministic hook is the line between advice the model may skip and a rule that runs every time."
- **Scope is deliberate.** The book trains both paths end to end, each to a deployed artifact. Issuing identity (your own sign-in server and identity for agents) belongs to the AI Identity course. Building the runtime itself is out of scope.

## 3. What breaks without it

- **Without a fail-closed session gate and real sign-in,** a connector-native app has no safe way to let a stranger add it from one URL. The page lists both as part of what you ship.
- **Without a hook,** a rule in a plugin is only advice the model may skip, not something that runs every time.
- **Without the shared MCP server idea,** the two paths look like two unrelated jobs, and the market's five names look like five different roles. The page says it is one job.
- **If you try to own the loop,** you are building a Worker or the runtime, which the page says is a different thing and out of scope here.

## 4. Short worked example

This example is built from the page's description, not from a case on the page.

1. Start with one MCP server that exposes some tools.
2. **Chat-app address.** Host it remotely and add stored state, a real sign-in and a fail-closed session gate. An end user pastes one URL into claude.ai. The model now calls your tools, so the model is your customer.
3. **Coding-agent address.** Package the same server with a skill, a subagent and a hook behind one install. The hook enforces a rule on every run. Builders install the plugin in Claude Code or OpenCode.
4. In both cases the host owns the loop and you own the extension.

## 5. Quiz

**Q1. According to the page, the five market titles (MCP engineer, integrations engineer, and so on) describe:**
A. Five unrelated jobs
B. One job at two addresses
C. A single job with no connection to MCP
D. Roles the book refuses to train

**Q2. What does the page say a stranger needs in order to add a connector-native app?**
A. A signed contract
B. A source-code checkout
C. One pasted URL
D. A coding-agent plugin

**Q3. Why does the page say a deterministic hook matters in a plugin?**
A. It makes the model faster
B. It is the line between advice the model may skip and a rule that runs every time
C. It replaces the MCP server
D. It issues identity for agents

**Q4. Which statement matches the page's through-line?**
A. You own the loop and the host owns the extension
B. You build the runtime and the host supplies tools
C. You ship a unit a host loads, and you own the extension while the host owns the loop
D. The host and you share ownership of the sign-in server

## Answers

1. **B.** The page calls it "one job at two addresses."
2. **C.** The page says a stranger "adds [it] with one pasted URL."
3. **B.** "A deterministic hook is the line between advice the model may skip and a rule that runs every time."
4. **C.** That is the page's through-line, taken from the thesis.
