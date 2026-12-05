# FDE Track: The Three Supporting Roles (Evals, Governance, Supervisor)

Source: `roles-this-book-trains`, section `the-supporting-roles`. Everything below comes from that page. Process notes: the connector has no `begin_session` tool, so I could not call it, and it has no tool for reading the learner's current course. I chose this topic by comparing the page's section list with the existing files in `lessons/`: none covers this section. Read-only run: no learner record was changed.

## 1. What it is

The page says "every pipeline needs people who check the work, set the rules, and take responsibility." Three roles do that:

- **Evals Engineer.** The person who "crash-tests AI Workers before they go live." They design tests that ask three things: does the Worker give the right answer, does it fail gracefully on something it has never seen, and does it stay inside the lines it was given?
- **AI Governance Officer.** The person who "decides what the AI is allowed to do." They write company-level rules: what the AI can decide on its own, what must go to a human for approval, and what it must never touch. They also map those rules to the regulations the company must follow.
- **Digital FTE Supervisor.** "The human whose name is on the line." They are the human-in-the-loop: the reviewer who checks the work and the name the audit trail points to when something goes wrong.

## 2. Why it works that way

- **Evals follow the crash-test logic.** The page's analogies are that you would not ship a car without crash-testing it or release a medicine without clinical trials. An AI Worker that makes decisions affecting real people and real money needs the same discipline. The page adds that this is "not an afterthought bolted on at the end. It is built into every chapter. Core curriculum, not an add-on."
- **Governance mirrors employee limits.** A junior accountant can approve expenses up to $500 but needs a manager's signature above that. A bank teller can process a deposit but cannot approve a loan. AI Workers need the same structure.
- **Rules and enforcement are split.** The AI-Native Company Architect builds the system that enforces the rules, and the Governance Officer decides what the rules should say.
- **The book trains the framework, not your jurisdiction.** Examples of regulations the page names are fair lending rules at a bank, patient privacy at a hospital and data residency laws in Europe. Those are inputs you bring.
- **Accountability needs a person.** When an AI Worker processes a claim, drafts a contract or flags a transaction, someone has to be accountable. The Supervisor is not the person who built the Worker. They run it day to day, "the way a shift manager runs a team."

## 3. What breaks without it

- **Without an Evals Engineer,** nobody has tested whether the Worker is right, whether it fails gracefully on unseen input, or whether it stays in bounds before it affects real people and money.
- **Without a Governance Officer,** the AI has no stated limits. Nobody has defined what it decides alone, what needs human approval, or what it must never touch. Regulatory mapping is also missing.
- **Without a Supervisor,** nobody is accountable. There is no human reviewer or approver, and the audit trail points at no one when something goes wrong.
- **If you confuse the roles,** you blur who writes the rules (Governance Officer), who enforces them (Architect) and who runs the Worker daily (Supervisor, not the builder).

## 4. Short worked example

This example is built from the page's analogies, not from a case on the page.

A bank deploys an AI Worker that handles deposits and loan requests.

1. **Governance Officer** writes the limits: the Worker may process a deposit on its own. A loan approval must go to a human. Like the teller, it cannot approve a loan itself. They also map the rules to fair lending requirements, which the bank supplies.
2. **Architect** builds the system that enforces those limits.
3. **Evals Engineer** crash-tests the Worker before launch: right answers? Graceful failure on a request it has never seen? Does it stay inside the lines?
4. **Supervisor** runs the Worker day to day, reviews and approves its output, and is the name the audit trail points to if a decision goes wrong.

## 5. Quiz

**Q1. Which role "decides what the AI is allowed to do"?**
A. Evals Engineer
B. AI Governance Officer
C. Digital FTE Supervisor
D. AI-Native Company Architect

**Q2. Which three questions does the Evals Engineer's testing ask, according to the page?**
A. Is it fast, cheap and popular?
B. Does it give the right answer, fail gracefully on unseen input, and stay inside its given lines?
C. Is it fine-tuned, pre-trained and portable?
D. Is it legal, profitable and documented?

**Q3. Who is the Digital FTE Supervisor?**
A. The person who built the Worker
B. The person who writes company-wide regulations
C. The human-in-the-loop who runs the Worker day to day and whose name the audit trail points to
D. The person who builds the enforcement system

**Q4. What does the page say the book trains for AI governance?**
A. Every jurisdiction's specific regulations
B. Only the enforcement software
C. The governance framework, with your jurisdiction's rules supplied by you
D. Nothing, since governance is out of scope

## Answers

1. **B.** The page says the AI Governance Officer "decides what the AI is allowed to do." The Architect builds the system that enforces the rules.
2. **B.** The page lists the right answer, graceful failure on something never seen, and staying inside the lines.
3. **C.** The page describes the Supervisor as the human-in-the-loop and "not the person who built the Worker."
4. **C.** The page says the book "trains the governance framework. Your jurisdiction's rules are yours to supply."
