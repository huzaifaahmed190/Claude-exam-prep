# Zia Tutor AI: a personal learning agent built from three records

Source: connector slug `ecosystem-zia-tutor-ai` ("Zia Tutor AI", corpus generation 85, Beta 1), sections `personal-ai-begins-with-a-purpose`, `one-system-two-roles`, `one-connector-one-skill-three-records` and `why-it-matters`, plus the setup panel. Everything below comes from that page.

Process notes: the connector has no `begin_session` tool, so I could not call it. It also has no tool for reading the learner's current course. I chose this topic by comparing the connector's outline of `the-ecosystem` with the `Source:` lines of the existing files in `lessons/`. No existing lesson covers this page. This was a read-only run, so no learner record was changed.

## What it is

Zia Tutor AI is "a personal learning agent, built as a digital twin of Zia Khan, that teaches the Agent Factory, remembers your progress, and continues where you stopped." Four things set it apart from an ordinary chatbot:

- The governed knowledge of the Agent Factory System of Record.
- Zia Khan's teaching identity, method and personality.
- Your persistent learning record: what you studied, what you understood, and what to learn next.
- Your profile: your goals, background and how you like to learn. You can see and change it at any time.

It lives inside the agent you already use (claude.ai, ChatGPT or Claude Code). The page puts it this way: "Your AI agent is the runtime." There is no separate tutoring app.

Its purpose is narrow. It helps you gain the expertise to build AI Workers and Digital FTEs, and to become a Forward Deployed Engineer. That makes it a **vertical personal AI agent for education**. It does not try to manage your whole life.

## Why it works that way

- **Two roles in one system.** For the learner, it is a personal learning agent that guides your individual progress. For the Agent Factory, it is the **reference expert twin**. In the FDE AF Model it occupies the **Layer 2** reference-expert position.
- **A twin of a person's expertise.** The page contrasts this with engineering, where a digital twin represents a physical asset. Here it represents a person's teaching identity, method and judgment. Every vertical can eventually build its own twin: accounting, healthcare, legal, engineering or sales.
- **Three governed records behind one connector and one skill:**
  - **Knowledge Record**: the Agent Factory System of Record, holding the book's governed concepts, methods, terminology and learning material.
  - **Learner Record**: your goal, what you do and how you learn, the material you completed, the understanding you demonstrated, and your next step.
  - **Identity Record**: how Zia teaches, meaning his voice, principles, explanations, standards and instructional method.
- **Purpose-built focus.** Because it guides one journey, it can place your question within that journey instead of answering it in isolation.

## What breaks without it

The page contrasts it with "most AI tutors," which answer only the question in front of them. Without the three records:

- Without the Knowledge Record, lessons are not grounded in the governed knowledge base.
- Without the Learner Record, it cannot greet you by name, remember where you stopped, continue across sessions and weeks, check whether you understood the previous concept, or identify what to study next.
- Without the Identity Record, you do not get a tutor that is "recognizable," meaning one that teaches the way Zia does.

The page says the three together are "more capable than a chatbot with a system prompt." They produce a tutor that is "grounded, recognizable, and continuous."

The setup panel also warns about two ways it fails in practice. If you pick Haiku, "the smaller model skips the checks and starts improvising," because Zia must check the book and your learner record on every reply. The page says to pick Sonnet or Opus. If you do not set both tool-permission groups to **Always allow**, Claude stops to ask permission on almost every reply.

## Worked example: starting a lesson in claude.ai

1. **Add the connector.** Open Connectors under Customize, click **Add**, then **Add custom connector**. Use the Name `Zia Tutor AI` and the MCP server URL `https://zia-tutor-ai.panaversity.org/mcp`.
2. Leave **Sign in now** and **Use Claude's published identity** as they are, and click **Add**. There is no client ID to enter.
3. Sign in with your Panaversity account and approve. This account is what gives you your own learner record.
4. In the connector's settings, set **Tool permissions** to **Always allow** for both groups.
5. **Add the skill.** Under Skills, click **Add**, then **Upload skill**, and upload `zia-tutor-ai.zip` without unzipping it.
6. **Start learning.** Open a new chat, pick **Sonnet** or **Opus**, and type `/zia-tutor-ai`. Zia says hello by name and picks up where you stopped. He only comes when you call him, so your other chats stay normal.

The page notes that on Claude's free plan you can add one custom connector. If you already have one, Zia takes its place.

## Quiz

**1. What does the page mean by "Your AI agent is the runtime"?**
A. Zia Tutor AI is a separate app you install next to your AI agent
B. Zia Tutor AI runs inside the agent you already use, such as claude.ai, ChatGPT or Claude Code
C. Zia Tutor AI runs only on the Panaversity website
D. Your AI agent must be retrained to teach

**2. Which of these is the Knowledge Record?**
A. Your goal, completed material and next learning step
B. Zia's voice, principles and instructional method
C. The Agent Factory System of Record, with the book's governed concepts and terminology
D. Your profile settings

**3. In the FDE AF Model, where does Zia Tutor AI sit, and what role does it play?**
A. Layer 2, the reference expert twin
B. Layer 1, the SoR kernel
C. The final layer on top of all the others
D. A replacement for the book

**4. You start a lesson with Haiku selected. What does the page say will happen?**
A. Nothing different, because all models behave the same
B. The smaller model skips the checks of the book and your learner record and starts improvising
C. Zia refuses to start
D. Your learner record is deleted

**Answers:** 1-B, 2-C, 3-A, 4-B
